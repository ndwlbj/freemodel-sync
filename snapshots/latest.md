# Free-model snapshot 2026-12-11

Automated daily health check by [freemodel-sync](https://github.com/ndwlbj/freemodel-sync) 0.4.0, generated 2026-12-11T16:23:01Z. Results are informational only: one tiny request per model from GitHub Actions, so availability and latency can differ for you.

## Providers

| Provider | Status | Free models | Probes sent | Notes |
|---|---|---|---|---|
| openrouter | ok | 11 | 11 | daily free limit 50; 0 used / 50 left before this run, about 39 left after it (data may lag) |
| groq | ok | 4 | 4 | - |

**15** free models, **11** ok, 4 failed, 0 not probed (probe cap 15 per provider).

## Models

| Provider | Model | Status | TTFT ms | Total ms | Context | Tools | Expires |
|---|---|---|---|---|---|---|---|
| openrouter | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | ok | 107 | 288 | 256000 | yes | - |
| openrouter | `nvidia/nemotron-3.5-lightning:free` | ok | 132 | 417 | 1000000 | yes | - |
| groq | `openai/gpt-oss-20b` | ok | 220 | 232 | 131072 | no | - |
| groq | `openai/gpt-oss-120b` | ok | 224 | 252 | 131072 | no | - |
| groq | `allam-2-7b` | ok | 246 | 254 | 4096 | no | - |
| groq | `qwen/qwen3.8-27b` | ok | 253 | 255 | 131072 | no | - |
| openrouter | `nvidia/nemotron-3.5-super-vl:free` | ok | 268 | 355 | 1000000 | yes | - |
| openrouter | `~recursive/flint-latest:free` | ok | 310 | 910 | 262144 | yes | - |
| openrouter | `nvidia/nemotron-3-ultra-550b-a55b:free` | ok | 675 | 1041 | 1000000 | yes | - |
| openrouter | `recursive/flint-v1.1:free` | ok | 3394 | 4121 | 262144 | yes | - |
| openrouter | `meta/muse-ember-1.1:free` | ok | - | 1766 | 1048576 | yes | - |
| openrouter | `google/gemma-4-26b-a4b-it:free` | 429 | - | 69 | 262144 | yes | - |
| openrouter | `google/gemma-4-31b-it:free` | 429 | - | 76 | 262144 | yes | - |
| openrouter | `liquid/lfm-3-1.7b:free` | 429 | - | 50 | 262144 | yes | - |
| openrouter | `scaledown/toolcall:free` | 400 | - | 27 | 1000000 | yes | - |

## Changes

Compared with 2026-12-10:

- Added: none
- Removed: none
- Status changed: `openrouter|google/gemma-4-26b-a4b-it:free` ok -> 429, `openrouter|liquid/lfm-3-1.7b:free` ok -> 429

### Expiring within 14 days

None announced.

Expiry dates come from OpenRouter's `expiration_date` field. Groq publishes no expiry dates, so Groq models never appear here.
