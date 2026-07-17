# Token Pressure · Token Gateway Benchmark

> 中文文档见 [README_CN.md](README_CN.md)

Benchmark any **OpenAI-compatible** token gateway and obtain **TPM, RPM, concurrency, latency distribution, and error rate**. Just set `BASE_URL` / `API_KEY` / `MODEL_ID` and run.

## Features

- Closed-loop load test that holds a fixed in-flight concurrency and sweeps multiple levels.
- Measures aggregate **TPM / RPM**, per-request **tokens/s**, **P50/P95/P99** latency, and **error rate**.
- Auto-detects the throughput knee and rate-limit saturation; advises whether you've hit the ceiling.
- Token-aware: uses the gateway's `usage` field; falls back to `tiktoken` when unavailable.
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

Closed-loop load testing: maintain a fixed number of in-flight requests (when one finishes, another starts immediately), so realized concurrency stays at the configured level. It sweeps several concurrency levels and plots throughput-vs-concurrency and latency-vs-concurrency curves to locate the throughput knee and the rate-limit saturation point.

## Metrics

| Metric | Meaning |
| --- | --- |
| RPM | Completed requests per minute |
| TPM (total/completion/prompt) | Tokens per minute, from gateway `usage`; estimated via `tiktoken` if absent |
| tokens/s | Aggregate token throughput per second |
| Concurrency | In-flight requests (configured + measured average) |
| P50/P95/P99 | Latency percentiles of successful requests |
| Error rate | Share of non-200 responses (incl. 429, timeouts) |

## Configuration

| Parameter | Default | Description |
| --- | --- | --- |
| `BASE_URL` / `API_KEY` / `MODEL_ID` | — | Gateway and model |
| `CONCURRENCY_LEVELS` | `[100, 500, 1500, 4000, 8000]` | Concurrency sweep levels (targets 10M+ TPM) |
| `TEST_DURATION_SEC` | `120` | Steady-state duration per level (s) |
| `COOLDOWN_SEC` | `8` | Cooldown between levels (s) |
| `REQUEST_TIMEOUT_SEC` | `300` | Per-request timeout (s) |
| `ERROR_BACKOFF_SEC` | `0.3` | Brief backoff after non-200 (avoids 429 hot-loop) |
| `MAX_TOKENS` | `2048` | Per-request generation cap (amortizes overhead, token-dense load) |
| `TEMPERATURE` | `0.0` | Sampling temperature |
| `PROMPT_MESSAGES` | long article | Load prompt (large output stresses TPM) |
| `EXTRA_HEADERS` | `{}` | Extra auth/custom headers |

## Tuning Guide

- **TPM peak is aggregate throughput** ≈ `concurrency × per-request token rate × 60`. The main lever is **concurrency**, not `MAX_TOKENS`.
- To push a higher TPM ceiling, raise `CONCURRENCY_LEVELS` first (e.g., add `16000`).
- `MAX_TOKENS` amortizes fixed overhead so per-request token rate approaches the streaming ceiling; beyond ~1024–2048 returns diminish. Larger `MAX_TOKENS` → higher latency → raise `TEST_DURATION_SEC` (keep ≥ 3× expected latency).
- **RPM preset**: to test request-rate ceiling, switch to the commented preset (`MAX_TOKENS=16` + a one-line prompt).
- If the local machine becomes the bottleneck (throughput plateaus while local CPU ~100%), use multiple processes or a dedicated load generator.

## Output

`report/token_pressure_summary_MMDDHHMM.md` — contains config, the summary table, and the conclusion (peak TPM/RPM, latency, measured concurrency, saturation verdict, throttle knee).

## Requirements

See `requirements.txt`: `httpx`, `pandas`, `matplotlib`, `tiktoken`, `jupyter`.
