# Free-model snapshot 2026-12-05

Automated daily health check by [freemodel-sync](https://github.com/ndwlbj/freemodel-sync) 0.4.0, generated 2026-12-05T09:01:03Z. Results are informational only: one tiny request per model from GitHub Actions, so availability and latency can differ for you.

## Providers

| Provider | Status | Free models | Probes sent | Notes |
|---|---|---|---|---|
| openrouter | ok | 12 | 12 | daily free limit 50; 0 used / 50 left before this run, about 38 left after it (data may lag) |
| groq | ok | 4 | 4 | - |

**16** free models, **12** ok, 4 failed, 0 not probed (probe cap 15 per provider).

## Models

| Provider | Model | Status | TTFT ms | Total ms | Context | Tools | Expires |
|---|---|---|---|---|---|---|---|
| openrouter | `nvidia/nemotron-3.5-lightning:free` | ok | 116 | 174 | 1000000 | yes | - |
| groq | `openai/gpt-oss-20b` | ok | 130 | 144 | 131072 | no | - |
| groq | `allam-2-7b` | ok | 237 | 247 | 4096 | no | - |
| groq | `openai/gpt-oss-120b` | ok | 284 | 310 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3.5-super-vl:free` | ok | 289 | 402 | 1000000 | yes | - |
| openrouter | `~recursive/flint-latest:free` | ok | 336 | 788 | 262144 | yes | - |
| groq | `qwen/qwen3.8-27b` | ok | 399 | 406 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3-ultra-550b-a55b:free` | ok | 961 | 2491 | 1000000 | yes | - |
| openrouter | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | ok | 1722 | 1868 | 256000 | yes | - |
| openrouter | `recursive/flint-v1.1:free` | ok | 3304 | 3799 | 262144 | yes | - |
| openrouter | `particle-ai/particle-1:free` | ok | 8106 | 9271 | 1048576 | yes | - |
| openrouter | `baidu/ernie-5.5-flash-preview:free` | ok | 15899 | 15974 | 1024000 | yes | - |
| openrouter | `google/gemma-4-26b-a4b-it:free` | 429 | - | 64 | 262144 | yes | - |
| openrouter | `google/gemma-4-31b-it:free` | 429 | - | 74 | 262144 | yes | - |
| openrouter | `liquid/lfm-3-1.7b:free` | 429 | - | 50 | 262144 | yes | - |
| openrouter | `scaledown/toolcall:free` | 400 | - | 29 | 1000000 | yes | - |

## Changes

Compared with 2026-12-04:

- Added: none
- Removed: none
- Status changed: `openrouter|liquid/lfm-3-1.7b:free` ok -> 429

### Expiring within 14 days

None announced.

Expiry dates come from OpenRouter's `expiration_date` field. Groq publishes no expiry dates, so Groq models never appear here.
