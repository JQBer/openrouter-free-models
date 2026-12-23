[English](README.md) | **Русский**

# Бесплатные модели OpenRouter

**12 моделей**, к которым сейчас можно обращаться бесплатно. Список каждый день сверяется с открытым API OpenRouter. Последняя проверка: 2026-12-23.

| Модель | ID | Контекст | Что понимает | Инструменты | Доступна до |
| - | - | - | - | - | - |
| [Prime Intellect: INTELLECT-4](https://openrouter.ai/prime-intellect/intellect-4:free) | `prime-intellect/intellect-4:free` | 1M | текст | да |  |
| [Recursive: Flint 1.1](https://openrouter.ai/recursive/flint-v1.1:free) | `recursive/flint-v1.1:free` | 262K | текст | да |  |
| [ScaleDown: Toolcall](https://openrouter.ai/scaledown/toolcall:free) | `scaledown/toolcall:free` | 1M | текст | да |  |
| [LiquidAI: LFM3-1.7B](https://openrouter.ai/liquid/lfm-3-1.7b:free) | `liquid/lfm-3-1.7b:free` | 262K | текст | да |  |
| [Particle AI: Particle-1](https://openrouter.ai/particle-ai/particle-1:free) | `particle-ai/particle-1:free` | 1M | текст, картинки | да |  |
| [NVIDIA: Nemotron 3.5 Super VL](https://openrouter.ai/nvidia/nemotron-3.5-super-vl:free) | `nvidia/nemotron-3.5-super-vl:free` | 1M | текст, картинки, видео | да |  |
| [Z.ai: GLM 5.3](https://openrouter.ai/z-ai/glm-5.3:free) | `z-ai/glm-5.3:free` | 1M | текст | да | 2027-01-07 |
| [NVIDIA: Nemotron 3.5 Lightning](https://openrouter.ai/nvidia/nemotron-3.5-lightning:free) | `nvidia/nemotron-3.5-lightning:free` | 1M | текст | да |  |
| [NVIDIA: Nemotron 3 Ultra](https://openrouter.ai/nvidia/nemotron-3-ultra-550b-a55b:free) | `nvidia/nemotron-3-ultra-550b-a55b:free` | 1M | текст | да |  |
| [NVIDIA: Nemotron 3 Nano Omni](https://openrouter.ai/nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free) | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | 256K | текст, звук, картинки, видео | да |  |
| [Google: Gemma 4 26B A4B](https://openrouter.ai/google/gemma-4-26b-a4b-it:free) | `google/gemma-4-26b-a4b-it:free` | 262K | картинки, текст, видео | да |  |
| [Google: Gemma 4 31B](https://openrouter.ai/google/gemma-4-31b-it:free) | `google/gemma-4-31b-it:free` | 262K | картинки, текст, видео | да |  |

Сначала новые. Пустая последняя колонка значит, что дату окончания не объявили, а не что модель бесплатна навсегда.

## Лимиты

| Аккаунт | Бесплатных запросов в день |
| - | - |
| Куплено меньше 10 кредитов | 50 |
| Куплено 10 кредитов или больше | 1000 |

Источник: [FAQ OpenRouter](https://openrouter.ai/docs/faq). Новые аккаунты и ключи лимит не увеличивают.

Получаешь ошибку 429 или хочешь узнать остаток? Читай [гайд](https://reddyx.xyz/blog/openrouter-besplatnye-modeli-limity).

## Попробовать

```bash
curl https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"google/gemma-4-26b-a4b-it:free","messages":[{"role":"user","content":"Hello"}]}'
```

Нужен список в коде? Возьми [`models.json`](models.json):

```bash
curl -s https://raw.githubusercontent.com/JQBer/openrouter-free-models/main/models.json
```

Бесплатные поставщики могут хранить запросы или учиться на них. Не отправляй пароли и личные документы.

## Изменения

Следим с 2026-12-23. Здесь появятся добавленные и убранные модели.

---

Неофициальный список от [REDDYX](https://reddyx.xyz/). Ещё: [awesome-ai-finds](https://github.com/JQBer/awesome-ai-finds), [ai-github-trending](https://github.com/JQBer/ai-github-trending).
