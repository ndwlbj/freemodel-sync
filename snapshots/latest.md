# Free-model snapshot 2026-11-29

Automated daily health check by [freemodel-sync](https://github.com/ndwlbj/freemodel-sync) 0.4.0, generated 2026-11-29T08:44:21Z. Results are informational only: one tiny request per model from GitHub Actions, so availability and latency can differ for you.

## Providers

| Provider | Status | Free models | Probes sent | Notes |
|---|---|---|---|---|
| openrouter | ok | 10 | 10 | daily free limit 50; 0 used / 50 left before this run, about 40 left after it (data may lag) |
| groq | ok | 4 | 4 | - |

**14** free models, **12** ok, 2 failed, 0 not probed (probe cap 15 per provider).

## Models

| Provider | Model | Status | TTFT ms | Total ms | Context | Tools | Expires |
|---|---|---|---|---|---|---|---|
| groq | `openai/gpt-oss-20b` | ok | 86 | 98 | 131072 | no | - |
| groq | `qwen/qwen3.8-27b` | ok | 88 | 96 | 131072 | no | - |
| groq | `openai/gpt-oss-120b` | ok | 153 | 179 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3.5-lightning:free` | ok | 172 | 255 | 1000000 | yes | - |
| openrouter | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | ok | 173 | 296 | 256000 | yes | - |
| openrouter | `particle-ai/particle-1:free` | ok | 190 | 236 | 1048576 | yes | - |
| openrouter | `nvidia/nemotron-3.5-super-vl:free` | ok | 229 | 314 | 1000000 | yes | - |
| groq | `allam-2-7b` | ok | 248 | 258 | 4096 | no | - |
| openrouter | `nvidia/nemotron-3-ultra-550b-a55b:free` | ok | 376 | 492 | 1000000 | yes | - |
| openrouter | `liquid/lfm-3-1.7b:free` | ok | 1037 | 1092 | 262144 | yes | - |
| openrouter | `baidu/ernie-5.5-flash-preview:free` | ok | 1302 | 1366 | 1024000 | yes | - |
| openrouter | `recursive/flint-v1.0:free` | ok | 1378 | 2095 | 262144 | yes | - |
| openrouter | `google/gemma-4-26b-a4b-it:free` | 429 | - | 80 | 262144 | yes | - |
| openrouter | `google/gemma-4-31b-it:free` | 429 | - | 61 | 262144 | yes | - |

## Changes

Compared with 2026-11-28:

- Added: none
- Removed: none
- Status changed: none

### Expiring within 14 days

None announced.

Expiry dates come from OpenRouter's `expiration_date` field. Groq publishes no expiry dates, so Groq models never appear here.
