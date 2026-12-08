# Free-model snapshot 2026-12-08

Automated daily health check by [freemodel-sync](https://github.com/ndwlbj/freemodel-sync) 0.4.0, generated 2026-12-08T11:51:45Z. Results are informational only: one tiny request per model from GitHub Actions, so availability and latency can differ for you.

## Providers

| Provider | Status | Free models | Probes sent | Notes |
|---|---|---|---|---|
| openrouter | ok | 11 | 11 | daily free limit 50; 0 used / 50 left before this run, about 39 left after it (data may lag) |
| groq | ok | 4 | 4 | - |

**15** free models, **11** ok, 4 failed, 0 not probed (probe cap 15 per provider).

## Models

| Provider | Model | Status | TTFT ms | Total ms | Context | Tools | Expires |
|---|---|---|---|---|---|---|---|
| groq | `openai/gpt-oss-20b` | ok | 133 | 146 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | ok | 138 | 301 | 256000 | yes | - |
| groq | `qwen/qwen3.8-27b` | ok | 142 | 150 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3.5-lightning:free` | ok | 148 | 235 | 1000000 | yes | - |
| groq | `allam-2-7b` | ok | 245 | 254 | 4096 | no | - |
| groq | `openai/gpt-oss-120b` | ok | 277 | 302 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3.5-super-vl:free` | ok | 340 | 455 | 1000000 | yes | - |
| openrouter | `~recursive/flint-latest:free` | ok | 353 | 842 | 262144 | yes | - |
| openrouter | `nvidia/nemotron-3-ultra-550b-a55b:free` | ok | 446 | 538 | 1000000 | yes | - |
| openrouter | `recursive/flint-v1.1:free` | ok | 1790 | 2232 | 262144 | yes | - |
| openrouter | `particle-ai/particle-1:free` | ok | 6933 | 6947 | 1048576 | yes | - |
| openrouter | `google/gemma-4-26b-a4b-it:free` | 429 | - | 91 | 262144 | yes | - |
| openrouter | `google/gemma-4-31b-it:free` | 429 | - | 76 | 262144 | yes | - |
| openrouter | `liquid/lfm-3-1.7b:free` | 429 | - | 43 | 262144 | yes | - |
| openrouter | `scaledown/toolcall:free` | 400 | - | 38 | 1000000 | yes | - |

## Changes

Compared with 2026-12-07:

- Added: none
- Removed: none
- Status changed: `openrouter|liquid/lfm-3-1.7b:free` ok -> 429, `openrouter|particle-ai/particle-1:free` 429 -> ok

### Expiring within 14 days

None announced.

Expiry dates come from OpenRouter's `expiration_date` field. Groq publishes no expiry dates, so Groq models never appear here.
