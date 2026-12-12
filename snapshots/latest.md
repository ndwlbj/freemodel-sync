# Free-model snapshot 2026-12-12

Automated daily health check by [freemodel-sync](https://github.com/ndwlbj/freemodel-sync) 0.4.0, generated 2026-12-12T15:35:08Z. Results are informational only: one tiny request per model from GitHub Actions, so availability and latency can differ for you.

## Providers

| Provider | Status | Free models | Probes sent | Notes |
|---|---|---|---|---|
| openrouter | ok | 11 | 11 | daily free limit 50; 0 used / 50 left before this run, about 39 left after it (data may lag) |
| groq | ok | 4 | 4 | - |

**15** free models, **12** ok, 3 failed, 0 not probed (probe cap 15 per provider).

## Models

| Provider | Model | Status | TTFT ms | Total ms | Context | Tools | Expires |
|---|---|---|---|---|---|---|---|
| groq | `qwen/qwen3.8-27b` | ok | 51 | 58 | 131072 | no | - |
| openrouter | `liquid/lfm-3-1.7b:free` | ok | 106 | 161 | 262144 | yes | - |
| groq | `openai/gpt-oss-20b` | ok | 119 | 132 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3.5-lightning:free` | ok | 130 | 402 | 1000000 | yes | - |
| groq | `allam-2-7b` | ok | 232 | 242 | 4096 | no | - |
| openrouter | `nvidia/nemotron-3.5-super-vl:free` | ok | 248 | 331 | 1000000 | yes | - |
| openrouter | `~recursive/flint-latest:free` | ok | 248 | 919 | 262144 | yes | - |
| groq | `openai/gpt-oss-120b` | ok | 263 | 290 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3-ultra-550b-a55b:free` | ok | 381 | 565 | 1000000 | yes | - |
| openrouter | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | ok | 427 | 1081 | 256000 | yes | - |
| openrouter | `recursive/flint-v1.1:free` | ok | 953 | 1626 | 262144 | yes | - |
| openrouter | `meta/muse-ember-1.1:free` | ok | - | 798 | 1048576 | yes | - |
| openrouter | `google/gemma-4-26b-a4b-it:free` | 429 | - | 67 | 262144 | yes | - |
| openrouter | `google/gemma-4-31b-it:free` | 429 | - | 70 | 262144 | yes | - |
| openrouter | `scaledown/toolcall:free` | 400 | - | 29 | 1000000 | yes | - |

## Changes

Compared with 2026-12-11:

- Added: none
- Removed: none
- Status changed: `openrouter|liquid/lfm-3-1.7b:free` 429 -> ok

### Expiring within 14 days

None announced.

Expiry dates come from OpenRouter's `expiration_date` field. Groq publishes no expiry dates, so Groq models never appear here.
