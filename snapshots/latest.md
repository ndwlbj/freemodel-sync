# Free-model snapshot 2026-11-30

Automated daily health check by [freemodel-sync](https://github.com/ndwlbj/freemodel-sync) 0.4.0, generated 2026-11-30T09:50:44Z. Results are informational only: one tiny request per model from GitHub Actions, so availability and latency can differ for you.

## Providers

| Provider | Status | Free models | Probes sent | Notes |
|---|---|---|---|---|
| openrouter | ok | 10 | 10 | daily free limit 50; 0 used / 50 left before this run, about 40 left after it (data may lag) |
| groq | ok | 4 | 4 | - |

**14** free models, **12** ok, 2 failed, 0 not probed (probe cap 15 per provider).

## Models

| Provider | Model | Status | TTFT ms | Total ms | Context | Tools | Expires |
|---|---|---|---|---|---|---|---|
| groq | `openai/gpt-oss-120b` | ok | 119 | 151 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | ok | 123 | 250 | 256000 | yes | - |
| openrouter | `nvidia/nemotron-3.5-lightning:free` | ok | 145 | 313 | 1000000 | yes | - |
| groq | `openai/gpt-oss-20b` | ok | 209 | 224 | 131072 | no | - |
| groq | `allam-2-7b` | ok | 226 | 236 | 4096 | no | - |
| openrouter | `liquid/lfm-3-1.7b:free` | ok | 242 | 294 | 262144 | yes | - |
| openrouter | `particle-ai/particle-1:free` | ok | 253 | 268 | 1048576 | yes | - |
| openrouter | `nvidia/nemotron-3.5-super-vl:free` | ok | 310 | 424 | 1000000 | yes | - |
| openrouter | `nvidia/nemotron-3-ultra-550b-a55b:free` | ok | 467 | 1142 | 1000000 | yes | - |
| groq | `qwen/qwen3.8-27b` | ok | 1026 | 1034 | 131072 | no | - |
| openrouter | `baidu/ernie-5.5-flash-preview:free` | ok | 1160 | 1273 | 1024000 | yes | - |
| openrouter | `recursive/flint-v1.0:free` | ok | 2567 | 2999 | 262144 | yes | - |
| openrouter | `google/gemma-4-26b-a4b-it:free` | 429 | - | 88 | 262144 | yes | - |
| openrouter | `google/gemma-4-31b-it:free` | 429 | - | 101 | 262144 | yes | - |

## Changes

Compared with 2026-11-29:

- Added: none
- Removed: none
- Status changed: none

### Expiring within 14 days

None announced.

Expiry dates come from OpenRouter's `expiration_date` field. Groq publishes no expiry dates, so Groq models never appear here.
