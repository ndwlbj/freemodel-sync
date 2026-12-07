# Free-model snapshot 2026-12-07

Automated daily health check by [freemodel-sync](https://github.com/ndwlbj/freemodel-sync) 0.4.0, generated 2026-12-07T09:49:07Z. Results are informational only: one tiny request per model from GitHub Actions, so availability and latency can differ for you.

## Providers

| Provider | Status | Free models | Probes sent | Notes |
|---|---|---|---|---|
| openrouter | ok | 11 | 11 | daily free limit 50; 0 used / 50 left before this run, about 39 left after it (data may lag) |
| groq | ok | 4 | 4 | - |

**15** free models, **11** ok, 4 failed, 0 not probed (probe cap 15 per provider).

## Models

| Provider | Model | Status | TTFT ms | Total ms | Context | Tools | Expires |
|---|---|---|---|---|---|---|---|
| openrouter | `liquid/lfm-3-1.7b:free` | ok | 146 | 214 | 262144 | yes | - |
| openrouter | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | ok | 147 | 505 | 256000 | yes | - |
| groq | `openai/gpt-oss-20b` | ok | 155 | 244 | 131072 | no | - |
| groq | `openai/gpt-oss-120b` | ok | 158 | 184 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3.5-lightning:free` | ok | 194 | 307 | 1000000 | yes | - |
| groq | `allam-2-7b` | ok | 260 | 270 | 4096 | no | - |
| groq | `qwen/qwen3.8-27b` | ok | 374 | 382 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3.5-super-vl:free` | ok | 381 | 500 | 1000000 | yes | - |
| openrouter | `~recursive/flint-latest:free` | ok | 403 | 912 | 262144 | yes | - |
| openrouter | `recursive/flint-v1.1:free` | ok | 423 | 935 | 262144 | yes | - |
| openrouter | `nvidia/nemotron-3-ultra-550b-a55b:free` | ok | 865 | 1637 | 1000000 | yes | - |
| openrouter | `google/gemma-4-26b-a4b-it:free` | 429 | - | 74 | 262144 | yes | - |
| openrouter | `google/gemma-4-31b-it:free` | 429 | - | 152 | 262144 | yes | - |
| openrouter | `particle-ai/particle-1:free` | 429 | - | 8094 | 1048576 | yes | - |
| openrouter | `scaledown/toolcall:free` | 400 | - | 37 | 1000000 | yes | - |

## Changes

Compared with 2026-12-06:

- Added: none
- Removed: `openrouter|baidu/ernie-5.5-flash-preview:free`
- Status changed: `openrouter|particle-ai/particle-1:free` ok -> 429

### Expiring within 14 days

None announced.

Expiry dates come from OpenRouter's `expiration_date` field. Groq publishes no expiry dates, so Groq models never appear here.
