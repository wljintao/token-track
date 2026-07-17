# Token Pressure · Token 网关性能压测

> English: [README.md](README.md)

针对任意 **OpenAI 兼容** 的 Token 网关进行压力测试，获取 **TPM、RPM、并发数、延迟分布、错误率**。只需设定 `BASE_URL` / `API_KEY` / `MODEL_ID` 即可运行。

## 功能特性

- 闭环负载测试：维持固定在途并发数，按多档并发扫描。
- 测量聚合 **TPM / RPM**、单请求 **tokens/s**、**P50/P95/P99** 延迟、**错误率**。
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

闭环负载测试（closed-loop）：维持固定「在途请求数」，某个请求完成即立刻发起新请求，使实测并发稳定等于配置值。按多个并发档位扫描，绘制吞吐—并发、延迟—并发曲线，定位吞吐拐点与限流饱和点。

## 指标说明

| 指标 | 含义 |
| --- | --- |
| RPM | 每分钟完成请求数 |
| TPM（总/补全/提示） | 每分钟 Token 数，基于网关 `usage`；未返回时用 `tiktoken` 估算 |
| tokens/s | 每秒聚合 token 吞吐 |
| 并发数 | 在途请求数（配置值 + 实测均值） |
| P50/P95/P99 | 成功请求延迟分位 |
| 错误率 | 非 200 响应占比（含 429、超时） |

## 配置参数

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `BASE_URL` / `API_KEY` / `MODEL_ID` | — | 网关与模型 |
| `CONCURRENCY_LEVELS` | `[100, 500, 1500, 4000, 8000]` | 并发扫描档位（面向千万级 TPM） |
| `TEST_DURATION_SEC` | `120` | 每档稳态时长（秒） |
| `COOLDOWN_SEC` | `8` | 档位间冷却（秒） |
| `REQUEST_TIMEOUT_SEC` | `300` | 单请求超时（秒） |
| `ERROR_BACKOFF_SEC` | `0.3` | 非 200 后短暂退避，避免 429 空转 |
| `MAX_TOKENS` | `2048` | 单请求生成上限（摊薄开销、使负载 token 密集） |
| `TEMPERATURE` | `0.0` | 采样温度 |
| `PROMPT_MESSAGES` | 长文章 | 负载提示词（大输出压测 TPM） |
| `EXTRA_HEADERS` | `{}` | 额外鉴权/自定义请求头 |

## 调参提示

- **TPM 峰值是聚合吞吐** ≈ `并发数 × 单请求出 token 速率 × 60`。主杠杆是**并发数**，不是 `MAX_TOKENS`。
- 想测更高 TPM 峰值，优先加大 `CONCURRENCY_LEVELS`（如追加 `16000`）。
- `MAX_TOKENS` 摊薄固定开销使单请求出 token 速率逼近流式上限，但超过 ~1024–2048 后收益递减；`MAX_TOKENS` 越大→延迟越高→需同步调大 `TEST_DURATION_SEC`（建议 ≥ 3× 延迟）。
- **RPM 预设**：专测请求速率上限时，切换到注释里的预设（`MAX_TOKENS=16` + 一句话 prompt）。
- 若本机 CPU/网络先成为瓶颈（吞吐平台且本机 CPU≈100%），改用多进程或专用压测机。

## 输出

`report/token_pressure_summary_MMDDHHMM.md` —— 含配置、汇总表、结论（峰值 TPM/RPM、延迟、实测并发、触顶判定、限流拐点）。

## 依赖

见 `requirements.txt`：`httpx`、`pandas`、`matplotlib`、`tiktoken`、`jupyter`。
