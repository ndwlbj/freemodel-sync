# Free-model snapshot 2026-12-02

Automated daily health check by [freemodel-sync](https://github.com/ndwlbj/freemodel-sync) 0.4.0, generated 2026-12-02T22:42:47Z. Results are informational only: one tiny request per model from GitHub Actions, so availability and latency can differ for you.

## Providers

| Provider | Status | Free models | Probes sent | Notes |
|---|---|---|---|---|
| openrouter | ok | 10 | 10 | daily free limit 50; 0 used / 50 left before this run, about 40 left after it (data may lag) |
| groq | ok | 4 | 4 | - |

**14** free models, **11** ok, 3 failed, 0 not probed (probe cap 15 per provider).

## Models

| Provider | Model | Status | TTFT ms | Total ms | Context | Tools | Expires |
|---|---|---|---|---|---|---|---|
| openrouter | `nvidia/nemotron-3.5-lightning:free` | ok | 120 | 196 | 1000000 | yes | - |
| groq | `openai/gpt-oss-20b` | ok | 124 | 138 | 131072 | no | - |
| openrouter | `liquid/lfm-3-1.7b:free` | ok | 124 | 176 | 262144 | yes | - |
| openrouter | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | ok | 125 | 276 | 256000 | yes | - |
| groq | `qwen/qwen3.8-27b` | ok | 144 | 151 | 131072 | no | - |
| groq | `allam-2-7b` | ok | 235 | 246 | 4096 | no | - |
| openrouter | `nvidia/nemotron-3.5-super-vl:free` | ok | 255 | 451 | 1000000 | yes | - |
| groq | `openai/gpt-oss-120b` | ok | 274 | 300 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3-ultra-550b-a55b:free` | ok | 404 | 461 | 1000000 | yes | - |
| openrouter | `recursive/flint-v1.0:free` | ok | 417 | 869 | 262144 | yes | - |
| openrouter | `baidu/ernie-5.5-flash-preview:free` | ok | 683 | 757 | 1024000 | yes | - |
| openrouter | `google/gemma-4-26b-a4b-it:free` | 429 | - | 65 | 262144 | yes | - |
| openrouter | `google/gemma-4-31b-it:free` | 429 | - | 82 | 262144 | yes | - |
| openrouter | `scaledown/toolcall:free` | 400 | - | 25 | 1000000 | yes | - |

## Changes

Compared with 2026-12-01:

- Added: none
- Removed: `openrouter|particle-ai/particle-1:free`
- Status changed: `openrouter|baidu/ernie-5.5-flash-preview:free` 429 -> ok, `openrouter|nvidia/nemotron-3-ultra-550b-a55b:free` error -> ok

### Expiring within 14 days

None announced.

Expiry dates come from OpenRouter's `expiration_date` field. Groq publishes no expiry dates, so Groq models never appear here.
