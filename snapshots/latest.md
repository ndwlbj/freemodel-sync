# Free-model snapshot 2026-12-04

Automated daily health check by [freemodel-sync](https://github.com/ndwlbj/freemodel-sync) 0.4.0, generated 2026-12-04T01:59:07Z. Results are informational only: one tiny request per model from GitHub Actions, so availability and latency can differ for you.

## Providers

| Provider | Status | Free models | Probes sent | Notes |
|---|---|---|---|---|
| openrouter | ok | 12 | 12 | daily free limit 50; 0 used / 50 left before this run, about 38 left after it (data may lag) |
| groq | ok | 4 | 4 | - |

**16** free models, **13** ok, 3 failed, 0 not probed (probe cap 15 per provider).

## Models

| Provider | Model | Status | TTFT ms | Total ms | Context | Tools | Expires |
|---|---|---|---|---|---|---|---|
| groq | `openai/gpt-oss-20b` | ok | 140 | 266 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3.5-lightning:free` | ok | 146 | 226 | 1000000 | yes | - |
| openrouter | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | ok | 152 | 299 | 256000 | yes | - |
| groq | `allam-2-7b` | ok | 239 | 437 | 4096 | no | - |
| groq | `openai/gpt-oss-120b` | ok | 253 | 278 | 131072 | no | - |
| groq | `qwen/qwen3.8-27b` | ok | 265 | 265 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3.5-super-vl:free` | ok | 302 | 434 | 1000000 | yes | - |
| openrouter | `nvidia/nemotron-3-ultra-550b-a55b:free` | ok | 567 | 644 | 1000000 | yes | - |
| openrouter | `~recursive/flint-latest:free` | ok | 629 | 1275 | 262144 | yes | - |
| openrouter | `liquid/lfm-3-1.7b:free` | ok | 681 | 752 | 262144 | yes | - |
| openrouter | `recursive/flint-v1.1:free` | ok | 696 | 1366 | 262144 | yes | - |
| openrouter | `baidu/ernie-5.5-flash-preview:free` | ok | 1059 | 1103 | 1024000 | yes | - |
| openrouter | `particle-ai/particle-1:free` | ok | 1965 | 1986 | 1048576 | yes | - |
| openrouter | `google/gemma-4-26b-a4b-it:free` | 429 | - | 66 | 262144 | yes | - |
| openrouter | `google/gemma-4-31b-it:free` | 429 | - | 81 | 262144 | yes | - |
| openrouter | `scaledown/toolcall:free` | 400 | - | 108 | 1000000 | yes | - |

## Changes

Compared with 2026-12-02:

- Added: `openrouter|particle-ai/particle-1:free`, `openrouter|recursive/flint-v1.1:free`, `openrouter|~recursive/flint-latest:free`
- Removed: `openrouter|recursive/flint-v1.0:free`
- Status changed: none

### Expiring within 14 days

None announced.

Expiry dates come from OpenRouter's `expiration_date` field. Groq publishes no expiry dates, so Groq models never appear here.
