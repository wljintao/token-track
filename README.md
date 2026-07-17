# Token Pressure · Token Gateway Benchmark

> 中文文档见 [README_CN.md](README_CN.md)

Benchmark any **OpenAI-compatible** token gateway and obtain **TPM, RPM, concurrency, latency distribution, cache hit rate, and error rate**. Just set `BASE_URL` / `API_KEY` / `MODEL_ID` and run.

## Features

- Closed-loop load test that holds a fixed in-flight concurrency and sweeps multiple levels, plotting throughput-vs-concurrency and latency-vs-concurrency curves.
- **Realistic business profile**: long input (a stable prefix that hits the prompt cache + a per-request unique non-cached tail) + short output. Reaches/saturates the gateway TPM quota at ≤500 concurrency (daily peak), so conclusions are meaningful for real capacity planning.
- **Cache-aware**: parses `usage.prompt_tokens_details.cached_tokens` and distinguishes **TPM(total) / TPM(non-cached input) / cache hit rate**; non-cached input TPM is closer to real billing and real pressure.
- **Steady-state window statistics**: numerator and denominator are strictly aligned to the steady-state window (fixed = `TEST_DURATION_SEC`), trimming the tail in-flight transient so TPM is not depressed by trailing requests.
- Auto-detects the throughput knee and rate-limit saturation; advises whether you've hit the ceiling.
- Uses the gateway's `usage` field for tokens; falls back to `tiktoken` when unavailable.
- Emits a timestamped Markdown report into `report/`.

## Quick Start

```bash
pip install -r requirements.txt
jupyter notebook python/token_pressure_test.ipynb
```

Open `python/token_pressure_test.ipynb`, edit the config cell:

```python
BASE_URL = "https://api.openai.com/v1"   # up to /v1 is enough
API_KEY  = "sk-xxx"
MODEL_ID = "gpt-4o-mini"
```

Run all cells top to bottom. After the sweep finishes, the summary table, charts, and a report file `report/token_pressure_summary_MMDDHHMM.md` are generated.

> Tip: put the key in a root-level `.env` (`GATEWAY_API_KEY=sk-xxx`, git-ignored); the notebook auto-loads it, so you don't hardcode secrets.

## Project Structure

```
token-pressure/
├── python/
│   └── token_pressure_test.ipynb   # main notebook
├── report/                         # generated Markdown reports
├── requirements.txt
├── README.md
└── README_CN.md
```

## How It Works

**Closed-loop load testing** + **realistic business profile**:

- Closed-loop: maintain a fixed number of in-flight requests (when one finishes, another starts immediately), so realized concurrency stays at the configured level; sweep concurrency levels to plot throughput-vs-concurrency and latency-vs-concurrency curves and locate the throughput knee and saturation point.
- Realistic profile: prompts are constructed programmatically per the business profile — **long input (stable cached prefix + non-cached tail) + short output**. Reaches/saturates the gateway TPM quota at ≤500 concurrency (daily peak), so conclusions are meaningful for real capacity planning.
- Cache-aware: parses `usage.prompt_tokens_details.cached_tokens` and distinguishes **TPM(total) / TPM(non-cached input) / cache hit rate**; non-cached input TPM is closer to real billing and real pressure.

> The old version used extreme concurrency (8000) + short output to spike the peak, putting all leverage on concurrency and detaching from daily load. It is deprecated.

## Statistics: How TPM Is Computed

TPM = aggregate throughput = **tokens completed within the steady-state window / steady-state window length × 60**.

- **Steady-state window**: `[wall_start, wall_start + TEST_DURATION_SEC]`. The denominator is fixed to the configured steady-state duration — **not** `max(t_end) - min(t_start)`, so trailing in-flight requests cannot stretch the window and depress TPM.
- **Numerator**: only requests that complete within the window (`t_end <= stop_at`) are counted; tail in-flight requests that finish past `stop_at` are trimmed. Latency / error rate / measured concurrency likewise use this steady-state subset, keeping all metrics consistent with TPM.

Multiple TPM views (distinguishing cache hits):

| View | Numerator | Meaning |
| --- | --- | --- |
| TPM (total) | `total_tokens` | All tokens, including cached input |
| TPM (non-cached input) | `prompt_tokens - cached_tokens` | Non-cached input prompt tokens; closest to real billing/pressure |
| TPM (completion) | `completion_tokens` | Output tokens |
| TPM (prompt) | `prompt_tokens` | All input tokens |

Cache hit rate = `cached_tokens / prompt_tokens × 100`. Token counts come from the gateway `usage` when available; otherwise `tiktoken` estimates them (no cache view in that case, all counted as non-cached).

> Note: `usage` returns token counts only — no latency. Per-request latency is measured by the code via `time.perf_counter()`. TPM is a throughput metric, so the denominator must be wall-clock time (the steady-state window), not the sum of per-request latencies — concurrent requests overlap, and summing them would shrink TPM by roughly the concurrency factor.

## Metrics

| Metric | Meaning |
| --- | --- |
| RPM | Completed requests per minute (within the steady-state window) |
| TPM (total/non-cached input/completion/prompt) | Tokens per minute (see "Statistics"); from gateway `usage`; estimated via `tiktoken` if absent |
| Cache hit rate | `cached_tokens / prompt_tokens` (share of prompt cache hits) |
| tokens/s | Aggregate token throughput per second |
| Concurrency | In-flight requests (configured + measured steady-state average) |
| P50/P95/P99 | Latency percentiles of successful requests (steady-state subset) |
| Error rate | Share of non-200 responses (incl. 429, timeouts) in the steady-state subset |

## Configuration

| Parameter | Default | Description |
| --- | --- | --- |
| `BASE_URL` / `API_KEY` / `MODEL_ID` | - | Gateway and model |
| `CONCURRENCY_LEVELS` | `[50, 100, 200, 350, 500]` | Concurrency sweep levels (daily peak, ≤500) |
| `TEST_DURATION_SEC` | `120` | Steady-state duration per level (s); this is the TPM denominator window |
| `COOLDOWN_SEC` | `8` | Cooldown between levels (s) |
| `REQUEST_TIMEOUT_SEC` | `300` | Per-request timeout (s) |
| `ERROR_BACKOFF_SEC` | `0.3` | Brief backoff after non-200 (avoids 429 hot-loop) |
| `INPUT_PROMPT_TOKENS` | `2000` | Non-cached input prompt tokens per request (profile: ~2K) |
| `PREFIX_CACHE_TOKENS` | `20000` | Stable prefix tokens (constant across requests -> cached; profile: ~20K) |
| `MAX_TOKENS` | `200` | Per-request generation cap (profile: ~100 output, with headroom) |
| `TEMPERATURE` | `0.0` | Sampling temperature |
| `EXTRA_HEADERS` | `{}` | Extra auth/custom headers |

> Prompts are constructed programmatically by `build_prompt_messages(seq)`: a stable prefix (cached) + a per-request unique tail (non-cached) + a fixed instruction. The tail diverges from the cache starting at its first character, ensuring the non-cached input truly falls in the tail.

## Tuning Guide

- **TPM peak is aggregate throughput** ≈ `concurrency × per-request tokens × rate × 60`. With short real output (small `MAX_TOKENS`), per-request latency is low, so more requests finish per unit time — even 500 concurrency can reach millions of TPM.
- If a level's **error rate > 5%**: you've hit the rate-limit/TPM quota — that concurrency is the saturation knee. Keep production concurrency below it with 20%~30% headroom.
- If all levels have error rate < 5% and TPM scales linearly with concurrency: daily-peak concurrency (500) is not yet saturated and the gateway has ample headroom; no need (and no reason) to push extreme concurrency.
- **A larger stable prefix** (`PREFIX_CACHE_TOKENS`) amplifies the cached-input contribution to TPM(total); watch the TPM(non-cached input) view for a billing-accurate picture.
- If the local machine becomes the bottleneck (throughput plateaus while local CPU ~100%), use multiple processes or a dedicated load generator.

## Output

`report/token_pressure_summary_MMDDHHMM.md` — contains config, the summary table, and the conclusion (peak TPM/RPM, latency, measured concurrency, saturation verdict, throttle knee, cache hit rate).

## Requirements

See `requirements.txt`: `httpx`, `pandas`, `matplotlib`, `tiktoken`, `jupyter`, `python-dotenv`.
