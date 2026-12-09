# Free-model snapshot 2026-12-09

Automated daily health check by [freemodel-sync](https://github.com/ndwlbj/freemodel-sync) 0.4.0, generated 2026-12-09T12:44:59Z. Results are informational only: one tiny request per model from GitHub Actions, so availability and latency can differ for you.

## Providers

| Provider | Status | Free models | Probes sent | Notes |
|---|---|---|---|---|
| openrouter | ok | 12 | 12 | daily free limit 50; 0 used / 50 left before this run, about 38 left after it (data may lag) |
| groq | ok | 4 | 4 | - |

**16** free models, **12** ok, 4 failed, 0 not probed (probe cap 15 per provider).

## Models

| Provider | Model | Status | TTFT ms | Total ms | Context | Tools | Expires |
|---|---|---|---|---|---|---|---|
| openrouter | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | ok | 118 | 245 | 256000 | yes | - |
| groq | `openai/gpt-oss-120b` | ok | 129 | 155 | 131072 | no | - |
| openrouter | `liquid/lfm-3-1.7b:free` | ok | 140 | 196 | 262144 | yes | - |
| openrouter | `nvidia/nemotron-3.5-lightning:free` | ok | 217 | 398 | 1000000 | yes | - |
| groq | `allam-2-7b` | ok | 226 | 235 | 4096 | no | - |
| groq | `openai/gpt-oss-20b` | ok | 231 | 245 | 131072 | no | - |
| openrouter | `~recursive/flint-latest:free` | ok | 277 | 807 | 262144 | yes | - |
| openrouter | `nvidia/nemotron-3.5-super-vl:free` | ok | 288 | 408 | 1000000 | yes | - |
| groq | `qwen/qwen3.8-27b` | ok | 331 | 338 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3-ultra-550b-a55b:free` | ok | 451 | 1099 | 1000000 | yes | - |
| openrouter | `recursive/flint-v1.1:free` | ok | 3072 | 3573 | 262144 | yes | - |
| openrouter | `meta/muse-ember-1.1:free` | ok | - | 426 | 1048576 | yes | - |
| openrouter | `google/gemma-4-26b-a4b-it:free` | 429 | - | 90 | 262144 | yes | - |
| openrouter | `google/gemma-4-31b-it:free` | 429 | - | 73 | 262144 | yes | - |
| openrouter | `particle-ai/particle-1:free` | 429 | - | 8080 | 1048576 | yes | - |
| openrouter | `scaledown/toolcall:free` | 400 | - | 28 | 1000000 | yes | - |

## Changes

Compared with 2026-12-08:

- Added: `openrouter|meta/muse-ember-1.1:free`
- Removed: none
- Status changed: `openrouter|liquid/lfm-3-1.7b:free` 429 -> ok, `openrouter|particle-ai/particle-1:free` ok -> 429

### Expiring within 14 days

None announced.

Expiry dates come from OpenRouter's `expiration_date` field. Groq publishes no expiry dates, so Groq models never appear here.
