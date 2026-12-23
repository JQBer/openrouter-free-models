**English** | [Русский](README.ru.md)

# OpenRouter free models

**12 models** you can call for free right now. Checked every day against the public OpenRouter API. Last check: 2026-12-23.

| Model | ID | Context | Input | Tools | Free until |
| - | - | - | - | - | - |
| [Prime Intellect: INTELLECT-4](https://openrouter.ai/prime-intellect/intellect-4:free) | `prime-intellect/intellect-4:free` | 1M | text | yes |  |
| [Recursive: Flint 1.1](https://openrouter.ai/recursive/flint-v1.1:free) | `recursive/flint-v1.1:free` | 262K | text | yes |  |
| [ScaleDown: Toolcall](https://openrouter.ai/scaledown/toolcall:free) | `scaledown/toolcall:free` | 1M | text | yes |  |
| [LiquidAI: LFM3-1.7B](https://openrouter.ai/liquid/lfm-3-1.7b:free) | `liquid/lfm-3-1.7b:free` | 262K | text | yes |  |
| [Particle AI: Particle-1](https://openrouter.ai/particle-ai/particle-1:free) | `particle-ai/particle-1:free` | 1M | text, images | yes |  |
| [NVIDIA: Nemotron 3.5 Super VL](https://openrouter.ai/nvidia/nemotron-3.5-super-vl:free) | `nvidia/nemotron-3.5-super-vl:free` | 1M | text, images, video | yes |  |
| [Z.ai: GLM 5.3](https://openrouter.ai/z-ai/glm-5.3:free) | `z-ai/glm-5.3:free` | 1M | text | yes | 2027-01-07 |
| [NVIDIA: Nemotron 3.5 Lightning](https://openrouter.ai/nvidia/nemotron-3.5-lightning:free) | `nvidia/nemotron-3.5-lightning:free` | 1M | text | yes |  |
| [NVIDIA: Nemotron 3 Ultra](https://openrouter.ai/nvidia/nemotron-3-ultra-550b-a55b:free) | `nvidia/nemotron-3-ultra-550b-a55b:free` | 1M | text | yes |  |
| [NVIDIA: Nemotron 3 Nano Omni](https://openrouter.ai/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free) | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | 256K | text, audio, images, video | yes |  |
| [Google: Gemma 4 26B A4B](https://openrouter.ai/google/gemma-4-26b-a4b-it:free) | `google/gemma-4-26b-a4b-it:free` | 262K | images, text, video | yes |  |
| [Google: Gemma 4 31B](https://openrouter.ai/google/gemma-4-31b-it:free) | `google/gemma-4-31b-it:free` | 262K | images, text, video | yes |  |

Newest first. An empty last column means no end date has been announced, not that the model stays free forever.

## Limits

| Account | Free requests per day |
| - | - |
| Fewer than 10 credits purchased | 50 |
| 10 or more credits purchased | 1000 |

Source: [OpenRouter FAQ](https://openrouter.ai/docs/faq). Extra accounts or keys do not raise the limit.

Got error 429, or want to see how many requests are left? Read [the guide](https://reddyx.xyz/en/blog/openrouter-besplatnye-modeli-limity).

## Try one

```bash
curl https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"google/gemma-4-26b-a4b-it:free","messages":[{"role":"user","content":"Hello"}]}'
```

Need the list in code? Take [`models.json`](models.json):

```bash
curl -s https://raw.githubusercontent.com/JQBer/openrouter-free-models/main/models.json
```

Free providers may store prompts or train on them. Do not send passwords or private documents.

## Changes

Tracking started on 2026-12-23. Added and removed models will appear here.

---

Unofficial list by [REDDYX](https://reddyx.xyz/en/). Also see: [awesome-ai-finds](https://github.com/JQBer/awesome-ai-finds), [ai-github-trending](https://github.com/JQBer/ai-github-trending).
