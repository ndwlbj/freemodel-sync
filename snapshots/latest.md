# Free-model snapshot 2026-12-10

Automated daily health check by [freemodel-sync](https://github.com/ndwlbj/freemodel-sync) 0.4.0, generated 2026-12-10T15:22:07Z. Results are informational only: one tiny request per model from GitHub Actions, so availability and latency can differ for you.

## Providers

| Provider | Status | Free models | Probes sent | Notes |
|---|---|---|---|---|
| openrouter | ok | 11 | 11 | daily free limit 50; 0 used / 50 left before this run, about 39 left after it (data may lag) |
| groq | ok | 4 | 4 | - |

**15** free models, **13** ok, 2 failed, 0 not probed (probe cap 15 per provider).

## Models

| Provider | Model | Status | TTFT ms | Total ms | Context | Tools | Expires |
|---|---|---|---|---|---|---|---|
| openrouter | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | ok | 131 | 261 | 256000 | yes | - |
| groq | `openai/gpt-oss-120b` | ok | 136 | 163 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3.5-lightning:free` | ok | 145 | 253 | 1000000 | yes | - |
| groq | `openai/gpt-oss-20b` | ok | 212 | 212 | 131072 | no | - |
| groq | `allam-2-7b` | ok | 242 | 253 | 4096 | no | - |
| openrouter | `nvidia/nemotron-3.5-super-vl:free` | ok | 305 | 409 | 1000000 | yes | - |
| openrouter | `~recursive/flint-latest:free` | ok | 338 | 967 | 262144 | yes | - |
| openrouter | `nvidia/nemotron-3-ultra-550b-a55b:free` | ok | 421 | 859 | 1000000 | yes | - |
| openrouter | `google/gemma-4-26b-a4b-it:free` | ok | 435 | 446 | 262144 | yes | - |
| openrouter | `recursive/flint-v1.1:free` | ok | 497 | 1152 | 262144 | yes | - |
| groq | `qwen/qwen3.8-27b` | ok | 848 | 857 | 131072 | no | - |
| openrouter | `liquid/lfm-3-1.7b:free` | ok | 1286 | 1464 | 262144 | yes | - |
| openrouter | `meta/muse-ember-1.1:free` | ok | - | 5493 | 1048576 | yes | - |
| openrouter | `google/gemma-4-31b-it:free` | 429 | - | 151 | 262144 | yes | - |
| openrouter | `scaledown/toolcall:free` | 400 | - | 51 | 1000000 | yes | - |

## Changes

Compared with 2026-12-09:

- Added: none
- Removed: `openrouter|particle-ai/particle-1:free`
- Status changed: `openrouter|google/gemma-4-26b-a4b-it:free` 429 -> ok

### Expiring within 14 days

None announced.

Expiry dates come from OpenRouter's `expiration_date` field. Groq publishes no expiry dates, so Groq models never appear here.
