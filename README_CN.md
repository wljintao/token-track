# Token Pressure · Token 网关性能压测

> English: [README.md](README.md)

针对任意 **OpenAI 兼容** 的 Token 网关进行压力测试，获取 **TPM、RPM、并发数、延迟分布、缓存命中率、错误率**。只需设定 `BASE_URL` / `API_KEY` / `MODEL_ID` 即可运行。

## 功能特性

- 闭环负载测试：维持固定在途并发数，按多档并发扫描，绘制吞吐-并发、延迟-并发曲线。
- **真实业务画像**：长输入（稳定前缀命中 prompt cache + 每请求唯一非缓存尾段）+ 短输出，在 ≤500 并发（日常峰值）下即可探到/打满网关 TPM 配额，结论贴近线上容量规划。
- **缓存感知**：解析 `usage.prompt_tokens_details.cached_tokens`，区分 **TPM(总) / TPM(非缓存输入) / 缓存命中率**，非缓存输入 TPM 更贴近真实计费与真实压力口径。
- **稳态窗口统计**：分子分母严格对齐稳态窗口（固定 = `TEST_DURATION_SEC`），裁掉收尾在途瞬态，TPM 不被尾部拖尾压低。
- 自动定位吞吐拐点与限流饱和点，并判断是否已触顶。
- 以网关 `usage` 字段计 token；未返回时用 `tiktoken` 估算。
- 自动生成带时间戳的 Markdown 报告到 `report/`。

## 快速开始

```bash
pip install -r requirements.txt
jupyter notebook python/token_pressure_test.ipynb
```

打开 `python/token_pressure_test.ipynb`，在配置 cell 修改三项：

```python
BASE_URL = "https://api.openai.com/v1"   # 到 /v1 即可
API_KEY  = "sk-xxx"
MODEL_ID = "gpt-4o-mini"
```

自上而下执行所有 cell。sweep 跑完后，自动生成汇总表、图表与报告文件 `report/token_pressure_summary_MMDDHHMM.md`。

> 建议把密钥写到项目根 `.env`（`GATEWAY_API_KEY=sk-xxx`，已被 git 忽略），notebook 会自动加载，避免明文写入。

## 项目结构

```
token-pressure/
├── python/
│   └── token_pressure_test.ipynb   # 主笔记本
├── report/                         # 生成的 Markdown 报告
├── requirements.txt
├── README.md
└── README_CN.md
```

## 测试方法

采用 **闭环负载测试 (closed-loop)** + **真实业务画像**：

- 闭环负载：维持固定「在途请求数」，某请求完成即立刻发起新请求，使实测并发稳定等于配置值；随后逐档扫描并发，绘制吞吐-并发与延迟-并发曲线，定位吞吐拐点与承载上限。
- 真实画像：按业务画像程序化构造提示词——**长输入（稳定前缀命中缓存 + 非缓存尾段）+ 短输出**，在 ≤500 并发（日常峰值）下即可探到/打满网关 TPM 配额，结论对真实容量规划有指导意义。
- 缓存感知：解析 `usage.prompt_tokens_details.cached_tokens`，区分 **TPM(总) / TPM(非缓存输入) / 缓存命中率**，非缓存输入 TPM 更贴近真实计费与真实压力口径。

> 旧版本用「极高并发(8000) + 短输出」冲峰值，杠杆全压在并发数上、脱离日常负载，已废弃。

## 统计口径（TPM 怎么算）

TPM = 聚合吞吐 = **稳态窗口内完成的 token 数 / 稳态窗口时长 × 60**。

- **稳态窗口**：`[wall_start, wall_start + TEST_DURATION_SEC]`，分母固定为配置的稳态时长，**不**用 `max(t_end) - min(t_start)`，避免尾部在途请求把窗口拖长、压低 TPM。
- **分子**：只统计「在窗口内完成」的请求（`t_end <= stop_at`），裁掉越过 `stop_at` 才完成的收尾在途请求；延迟 / 错误率 / 实测并发同理基于该稳态子集，与 TPM 口径一致。

多口径 TPM（区分缓存命中）：

| 口径 | 分子 | 含义 |
| --- | --- | --- |
| TPM(总) | `total_tokens` | 含缓存输入的全部 token |
| TPM(非缓存输入) | `prompt_tokens - cached_tokens` | 非缓存输入 prompt token，贴近真实计费/压力 |
| TPM(补全) | `completion_tokens` | 输出 token |
| TPM(提示) | `prompt_tokens` | 全部输入 token |

缓存命中率 = `cached_tokens / prompt_tokens × 100`。token 数优先取网关 `usage`，未返回时用 `tiktoken` 估算（此时无缓存口径，全计为非缓存）。

> 注：`usage` 仅返回 token 数、不含耗时；每请求延迟由代码用 `time.perf_counter()` 自测。TPM 是吞吐量口径，分母必须是墙钟时间（稳态窗口），不能用「每请求耗时之和」——并发请求重叠执行，相加会让 TPM 缩水约「并发数」倍。

## 指标说明

| 指标 | 含义 |
| --- | --- |
| RPM | 稳态窗口内每分钟完成请求数 |
| TPM（总/非缓存输入/补全/提示） | 每分钟 Token 数（见「统计口径」），基于网关 `usage`；未返回时用 `tiktoken` 估算 |
| 缓存命中率 | `cached_tokens / prompt_tokens`（命中 prompt cache 占比） |
| tokens/s | 每秒聚合 token 吞吐 |
| 并发数 | 在途请求数（配置值 + 稳态实测均值） |
| P50/P95/P99 | 成功请求延迟分位（稳态子集） |
| 错误率 | 稳态子集非 200 响应占比（含 429、超时） |

## 配置参数

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `BASE_URL` / `API_KEY` / `MODEL_ID` | - | 网关与模型 |
| `CONCURRENCY_LEVELS` | `[50, 100, 200, 350, 500]` | 并发扫描档位（面向日常峰值，≤500） |
| `TEST_DURATION_SEC` | `120` | 每档稳态时长（秒），即 TPM 分母窗口 |
| `COOLDOWN_SEC` | `8` | 档位间冷却（秒） |
| `REQUEST_TIMEOUT_SEC` | `300` | 单请求超时（秒） |
| `ERROR_BACKOFF_SEC` | `0.3` | 非 200 后短暂退避，避免 429 空转 |
| `INPUT_PROMPT_TOKENS` | `2000` | 每请求非缓存输入 prompt token（画像：约 2K） |
| `PREFIX_CACHE_TOKENS` | `20000` | 稳定前缀 token（跨请求不变 -> 命中缓存，画像：约 20K） |
| `MAX_TOKENS` | `200` | 单请求输出上限（画像：输出约 100，留余量） |
| `TEMPERATURE` | `0.0` | 采样温度 |
| `EXTRA_HEADERS` | `{}` | 额外鉴权/自定义请求头 |

> 提示词由 `build_prompt_messages(seq)` 程序化构造：稳定前缀（命中缓存）+ 每请求唯一尾段（非缓存）+ 固定指令；尾段从第一个字符起与缓存分叉，保证非缓存输入真实落在尾段。

## 调参提示

- **TPM 峰值是聚合吞吐** ≈ `并发数 × 单请求 token 量 × 速率 × 60`。真实输出短（`MAX_TOKENS` 小）-> 单请求延迟低 -> 同样时长内完成请求数多，500 并发也能压到数百万级 TPM。
- 若某档**错误率 >5%**：说明触及限流/TPM 配额，该并发即承载拐点，建议生产并发不超过该值并留 20%~30% 余量。
- 各档错误率均 <5% 且 TPM 随并发线性上涨：说明日常峰值并发(500)尚未饱和，网关承载充裕；无需、也不应继续冲极端并发。
- **稳定前缀越大**（`PREFIX_CACHE_TOKENS`），越能放大「缓存输入」对 TPM(总) 的贡献；关注 `TPM(非缓存输入)` 口径更贴近真实计费。
- 若本机 CPU/网络先成为瓶颈（吞吐平台且本机 CPU≈100%），改用多进程或专用压测机。

## 输出

`report/token_pressure_summary_MMDDHHMM.md` —— 含配置、汇总表、结论（峰值 TPM/RPM、延迟、实测并发、触顶判定、限流拐点、缓存命中率）。

## 依赖

见 `requirements.txt`：`httpx`、`pandas`、`matplotlib`、`tiktoken`、`jupyter`、`python-dotenv`。
