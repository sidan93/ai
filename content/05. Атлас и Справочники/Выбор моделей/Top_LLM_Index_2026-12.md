---
title: Model Selection — December 2026
tags: [models, selection, local_ai, cloud_ai]
aliases: [Выбор моделей декабрь 2026, Model Selection December 2026, model-selection-2026-12, 05.-атлас-и-справочники/выбор-моделей/model-selection-2026-12]
created: 2026-12-01
updated: 2026-12-15
status: time-sensitive
review_after: 2027-01-01
source_url: https://developers.openai.com/api/docs/models
---

# Model Selection — December 2026

> [!abstract] Как выбирать
> Исходный срез на **1 декабря 2026 года**; OpenAI актуализирован **15 декабря** (остальные семейства повторно не проверялись). Shortlist для собственного eval, а не абсолютный рейтинг. Сначала отсеки варианты, не подходящие по доступности, лицензии, данным и инструментам. Затем сравни качество, задержку и стоимость принятого результата.

Выбор рабочего сервиса описан в [[Справочник основных LLM|справочнике сервисов]], расчёт нагрузки — в [[Справочник LLM API]]. Здесь зафиксированы конкретные идентификаторы и цены на дату соответствующей проверки; перед production-внедрением перепроверь их.

## Что изменилось с октября

| Семейство | Октябрьский срез | Декабрьский срез |
| :--- | :--- | :--- |
| OpenAI | GPT-6 Astra, GPT-6.1 Sol | GPT-6.2 Astra и Sol (17 ноября); GPT-6.3 Astra (11 декабря) — новый флагман; Sol 6.2, Terra 6.1 и Luna 6 остаются кандидатами |
| Anthropic | Claude Fable 5.1 | Fable 5.2 (9 ноября); Opus, Sonnet и Haiku 5.5 сохраняются |
| Google | Gemini 4 Argon | Carbon (расширение доступа 10 ноября), Hydrogen (12 ноября), Neon в текущем каталоге; с 1 декабря изменились тарифы Carbon и Argon |
| DeepSeek | Flash, V4 Pro | Те же API IDs и версии backend; учитываем Peak/Off-peak |
| Local / self-hosted | Qwen, Gemma, gpt-oss, LFM3 | Те же базовые кандидаты плюс GigaChat 4 (анонс 26 ноября) с разными лицензиями на 37B и 708B |

Октябрьский выпуск остаётся историческим срезом. Появление новой версии не требует автоматической миграции: сначала сравни её с текущим backend на своих задачах.

## Облачный shortlist

Цены ниже — USD за 1 млн токенов, вход / выход, стандартная платная обработка без cache hit, дополнительных инструментов и налогов, если не указано иное. Для длинного контекста, priority, batch и специальных режимов возможны отдельные ставки. Это не стоимость подписки на чат.

### OpenAI

Актуально на 15 декабря 2026 года. 11 декабря вышел GPT-6.3 Astra по той же базовой цене, что и GPT-6.2 Astra; для повседневных задач остаётся GPT-6.2 Sol. В официальных анонсе и каталоге нет GPT-6.3 Sol.

| Кандидат | API ID | Вход / выход | Когда тестировать |
| :--- | :--- | ---: | :--- |
| GPT-6.3 Astra | `gpt-6.3-astra` | $8 / $40 | Сложные архитектурные решения, reasoning, долгие агентные задачи, анализ аудио и видео |
| GPT-6.2 Sol | `gpt-6.2-sol` | $2 / $10 | Основной исполнитель, coding, повседневная автоматизация |
| GPT-6.1 Terra | `gpt-6.1-terra` | $1 / $5 | Visual reasoning, computer use, текст |
| GPT-6 Luna | `gpt-6-luna` | $0.10 / $0.50 | Классификация, извлечение, маршрутизация после проверки качества |

Для миграции оставь контрольные варианты: [GPT-6.2 Astra](https://developers.openai.com/api/docs/models/gpt-6.2-astra) (`gpt-6.2-astra`, $8 / $40), [GPT-6 Astra](https://developers.openai.com/api/docs/models/gpt-6-astra) (`gpt-6-astra`, $10 / $50) и [GPT-6.1 Sol](https://developers.openai.com/api/docs/models/gpt-6.1-sol) (`gpt-6.1-sol`, $2 / $10). GPT-6.2 Astra по-прежнему описан в API, дата его отключения не объявлена.

**Цена и режимы.** Cached input при Standard для четырёх моделей в таблице: $0.40 / $0.10 / $0.05 / $0.01 соответственно. У GPT-6.3 Astra запись кэша на 30 минут / 12 часов стоит $10 / $20 за 1 млн токенов. При входе свыше 272K токенов тариф для всего запроса — $16 / $60 (cached input $0.80). Fast стоит вдвое дороже Standard, Batch — вдвое дешевле; Ultrafast и Flex не поддерживаются.

**Возможности и доступность.** GPT-6.3 Astra: контекст 1.05 млн токенов (до 128K на выходе), Responses API и Chat Completions. В Responses API — нативный аудиовход, анализ видео через `video_read` и persistent reasoning (beta, до 24 часов работы над задачей). Последний задаётся отдельно от фиксированного `reasoning.effort`, а не как ещё один его уровень. Развёртывание в ChatGPT и Codex началось для Plus, Pro, Business, Edu и Enterprise; фактический доступ зависит от аккаунта и платформы. РФ отсутствует в [списке поддерживаемых стран](https://help.openai.com/en/articles/7947663-chatgpt-and-openai-api-supported-countries-and-territories). Альтернативные платформы: [AWS Bedrock](https://docs.aws.amazon.com/en_en/bedrock/latest/userguide/model-card-openai-gpt-6-3-astra.html) (GA; `openai.gpt-6.3-astra` в Mantle, `us.openai.gpt-6.3-astra` / `global.openai.gpt-6.3-astra` в Runtime) и [Google Cloud](https://docs.cloud.google.com/gemini/platform/models/partner-models/openai/gpt-6-3-astra) (`gpt-6.3-astra`, [ограниченный GA по запросу](https://docs.cloud.google.com/gemini/platform/models/partner-models/openai), Responses API без Chat Completions и Batch). На обеих платформах вход — текст и изображения, не аудио/видео. Проверяй регион, endpoint, инструменты и отдельный прайс.

**Миграция 6.2 → 6.3.** В Responses API удали `reasoning.mode: pro`, замени `service_tier: ultrafast` на `fast` или используй настройки проекта по умолчанию; в Agents API явно обнови tier вместе с моделью. Сначала прогони eval: сравни старый prompt с вариантом без лишних общих инструкций, сохрани критерии результата и обязательные проверки. Подробнее: [[astra-prompt-migration|Как писать промпты для GPT‑6.3 Astra]] и [официальный migration guide](https://developers.openai.com/api/docs/guides/latest-model).

**Другие изменения API в декабре:**

- 11 декабря добавлены специализированные конфигурации `gpt-6.3-astra-healthcare`, `gpt-6.1-terra-healthcare`, `gpt-6-luna-healthcare` (Responses API, доступ зависит от организации и модели). Для Astra Healthcare опубликована промо-ставка Standard $8 / $40, cached input $0.40 за 1 млн токенов при коротком контексте, как минимум до 31 декабря; отдельные тарифы Terra и Luna Healthcare в проверенном прайсе не указаны. Условия работы с медицинскими данными — [в справке OpenAI](https://help.openai.com/en/articles/20001656-healthcare-model-configurations-in-the-openai-api).
- 11 декабря отключены `gpt-5`, `gpt-5-mini`, `gpt-5-nano`, `gpt-5-pro`, `o3`, `o3-pro` и их указанные в списке snapshots. Рекомендуемые замены: соответственно Sol 6.2, Terra 6.1, Luna 6, Sol 6.2 (`reasoning.mode: pro` в Responses API), Sol 6.2, Sol 6.2 (с тем же pro mode). Это не отключение всего семейства GPT-5.
- Для мультимодальных интеграций: с 1 декабря отключены `gpt-image-1-mini`, `gpt-image-1.5` (включая snapshot) и `chatgpt-image-latest`; замены — `gpt-image-2.6-sunburst` и `gpt-image-2.6-flare`. В тот же день объявлено отключение `gpt-live-1` и `gpt-realtime-2` с 1 июня 2027 года; замены — `gpt-live-1.1` и `gpt-realtime-2.1`. С 15 декабря закрывается self-serve fine-tuning для новых заданий; inference существующих fine-tuned моделей возможен до отключения базовой модели.

Источники: [анонс GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/), [model card](https://developers.openai.com/api/docs/models/gpt-6.3-astra), [каталог](https://developers.openai.com/api/docs/models), [прайс](https://developers.openai.com/api/docs/pricing), [API changelog](https://developers.openai.com/api/docs/changelog), [API deprecations](https://developers.openai.com/api/docs/deprecations).

### Anthropic

| Кандидат | API ID | Вход / выход | Когда тестировать |
| :--- | :--- | ---: | :--- |
| Claude Fable 5.2 | `claude-fable-5-2` | $8 / $40 | Сложный reasoning и долгие агентные задачи |
| Claude Opus 5.5 | `claude-opus-5-5` | $4 / $20 | Агентная разработка и интеллектуальная работа |
| Claude Sonnet 5.5 | `claude-sonnet-5-5` | $2 / $10 | Основной исполнитель с балансом цены и качества |
| Claude Haiku 5.5 | `claude-haiku-5-5` | $0.10 / $0.50 | Поток коротких задач; при prompt >100K ставка $0.50 / $2.50 |

Fable 5.2 и Mythos 5.2 основаны на одной модели, но имеют разные условия доступа и защитные ограничения. Mythos не входит в общедоступный shortlist. Проверь варианты effort и цену отдельной консультации дорогой модели: использование Advisor не делает его вызовы бесплатными. Для prompt caching различаются запись и чтение.

Источники: [анонс Fable и Mythos](https://www.anthropic.com/claude-fable-and-mythos-5-2), [каталог](https://platform.claude.com/docs/en/models/overview), [прайс](https://platform.claude.com/docs/en/about-claude/pricing).

### Google

| Кандидат | API ID | Вход / выход | Когда тестировать |
| :--- | :--- | ---: | :--- |
| Gemini 4 Carbon | `gemini-4-carbon` | $4 / $20 | Сложный код, научные и мультимодальные задачи |
| Gemini 4 Neon | `gemini-4-neon` | $3 / $15 | Быстрое выполнение сложных задач |
| Gemini 4 Argon | `gemini-4-argon` | $4 / $20 | Reasoning; сравни расход токенов с Carbon |
| Gemini 4 Hydrogen | `gemini-4-hydrogen` | $1.50 / $7.50 | Быстрые coding и tool-use итерации |
| Gemini 3.8 Flash | `gemini-3.8-flash` | $0.75 / $3.75 | Агентные задачи с ограниченным бюджетом |
| Gemini 3.5 Flash-Lite | `gemini-3.5-flash-lite` | $0.30 / $2.50 | Массовая обработка |
| Gemini 3.1 Pro Preview | `gemini-3.1-pro-preview` | $2 / $12 | Существующие интеграции; preview, при prompt >200K — $4 / $18 |

Carbon и Argon: вводные $2 / $10 завершились 30 ноября, с 1 декабря действует $4 / $20. Для 3.8 Flash текущая цена заявлена до 31 декабря, с 1 января — $1.50 / $7.50. Google включает thinking tokens в оплачиваемый выход. Ставки инструментов и хранения кэша смотри отдельно. Carbon, Neon и Argon не имеют free tier в текущем прайсе.

С 1 декабря запросы к старому `gemini-2.5-pro` маршрутизируются на 3.8 Flash, а к `gemini-2.5-flash` — на 3.5 Flash-Lite. Успешный ответ на старый ID не доказывает неизменность backend.

Источники: [каталог](https://ai.google.dev/gemini-api/docs/models), [прайс](https://ai.google.dev/gemini-api/docs/pricing).

### DeepSeek

| API ID | Backend | Off-peak вход / выход | Peak вход / выход |
| :--- | :--- | ---: | ---: |
| `deepseek-flash` | DeepSeek-V4.1-Flash-1017 | $0.15 / $0.60 | $0.30 / $1.20 |
| `deepseek-v4-pro` | DeepSeek-V4-Pro-0813 | $0.66 / $1.98 | $1.32 / $3.96 |

Cached input: Flash $0.003 / $0.006, Pro $0.022 / $0.044 (Off-peak / Peak). Оба поддерживают thinking и non-thinking; vision указан для Flash, но не для Pro. Не смешивай цены разных периодов нагрузки и не принимай прежние API aliases за фиксированные snapshots.

Источник: [DeepSeek Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing/).

## GigaChat 4: российский кандидат для self-hosted eval

26 ноября команда представила два MoE-варианта. Оба заявлены с контекстом до 1 млн токенов, tool use и режимами Instant / Reasoning. Заявленные результаты авторов — основание включить модель в тест, а не независимое доказательство превосходства.

| Checkpoint | Всего / активных параметров | Лицензия | Сценарий |
| :--- | :--- | :--- | :--- |
| [`ai-sage/GigaChat4-708B-A41B`](https://huggingface.co/ai-sage/GigaChat4-708B-A41B) | 708B / 41B | MIT | Серверный self-hosted, в том числе коммерческий при соблюдении лицензии |
| [`ai-sage/GigaChat4-37B-A4B-GGUF`](https://huggingface.co/ai-sage/GigaChat4-37B-A4B-GGUF) | 37B / около 3.8B | Noncommercial License for individuals 1.0 | Личные некоммерческие эксперименты в пределах лицензии |

Не переноси MIT старшего checkpoint на младший. Для 37B корпоративное коммерческое использование требует отдельного разрешения. Для 708B FP8 порядок объёма самих весов — сотни гигабайт (грубая оценка 708 GB при одном байте на параметр, без служебных данных и кэша). Активные параметры не определяют объём хранения всех экспертов.

Для 708B ориентируйся на инструкции model card по SGLang и vLLM. Для 37B наличие GGUF ещё не гарантирует поддержку в штатной LM Studio: [PR поддержки llama.cpp](https://github.com/ggml-org/llama.cpp/pull/32767) на дату среза остаётся Draft. Запуск не проверялся.

### GigaChat API и доступность в РФ

GigaChat 4 нельзя включать в таблицу облачных цен по одному имени Hugging Face. В проверенном [каталоге Cloud.ru](https://cloud.ru/docs/foundation-models/ug/topics/overview__available__models) подтверждены предыдущие поколения GigaChat, но публичные API ID и цены для 37B/708B GigaChat 4 не подтверждены. Сбер сообщил о прекращении покупки новых пакетов с 1 ноября и работе прежнего pay-as-you-go до 30 ноября включительно; действующие пакеты имеют собственные условия. Проверяй фактический каталог и доступность аккаунта у Cloud.ru.

Источники: [анонс GigaChat 4](https://giga.chat/blog/posts/gigachat-4), [история GigaChat API](https://developers.sber.ru/docs/ru/gigachat/changelog), [каталог и цены Cloud.ru](https://cloud.ru/products/evolution-ai-factory/catalog-foundation-models).

## Локальный shortlist

| Кандидат | Первый тест | Лицензия / ограничение |
| :--- | :--- | :--- |
| `qwen3.8:27b` | Текст, изображения и tools; файл Ollama 18 GB | Apache-2.0 для Qwen3.8-27B, не для всех моделей семейства |
| `gemma4:e2b`, `gemma4:e4b`, `gemma4:12b`, `gemma4:26b`, `gemma4:31b` | Выбор под железо и модальности | Apache-2.0; проверить конкретную сборку и её условия |
| `gpt-oss:20b`, `gpt-oss:120b` | Reasoning, инструменты, structured output | Apache-2.0; проверить также политику использования |
| `LiquidAI/LFM3-1.7B` | Компактные text-only agents, extraction и tools | LFM Open License v1.0; проверить коммерческие условия; не основной кандидат для сложного coding/reasoning |
| GigaChat 4 37B / 708B | Русскоязычные и агентные задачи | Разные лицензии и runtime, см. предыдущий раздел |

Точные model cards и теги: [Qwen](https://huggingface.co/Qwen/Qwen3.8-27B) / [Ollama](https://ollama.com/library/qwen3.8), [Gemma](https://gemma.ai/models/gemma-4/model-card/) / [Ollama](https://ollama.com/library/gemma4), [gpt-oss 20B](https://huggingface.co/openai/gpt-oss-20b) / [120B](https://huggingface.co/openai/gpt-oss-120b) / [Ollama](https://ollama.com/library/gpt-oss), [LFM3](https://huggingface.co/LiquidAI/LFM3-1.7B).

Для всех локальных моделей фиксируй точный checkpoint, revision, quantization и runtime. Размер скачивания не равен необходимой RAM/VRAM: есть KV-cache, память движка и системы. При CPU offload проверяй задержку, при MoE — размещение всех весов. Подробнее: [[Железо для локальных моделей]] и [[Форматы и квантование]].

Облачные GPT, Claude и Gemini доступны как проприетарные сервисы, а не как веса под MIT/Apache. У DeepSeek hosted API также собственные условия сервиса; лицензия скачиваемого checkpoint не заменяет их. Для любой модели отдельно проверяй хранение данных, обучение на запросах, региональную доступность, условия использования результатов и ограничения договора.

## Как собрать shortlist под задачу

| Задача | Первый набор кандидатов для eval |
| :--- | :--- |
| Сложная архитектура, большой рефакторинг | GPT-6.3 Astra, Fable 5.2, Gemini 4 Carbon |
| Повседневный coding-agent | GPT-6.2 Sol, Sonnet 5.5, Gemini 4 Hydrogen; DeepSeek Flash как ценовая альтернатива |
| Классификация, routing, извлечение | Luna, Haiku 5.5, Flash-Lite; LFM3 при локальном исполнении |
| Мультимодальные документы | GPT-6.3 Astra (в том числе аудио и видео через Responses API), Gemini 4, Terra, Qwen 3.8 27B при локальном исполнении |
| Self-hosted для бизнеса | Qwen 3.8 27B, Gemma 4, gpt-oss; GigaChat 4 708B при наличии инфраструктуры |

Отдельный класс — API принятия решений (например, Gemini Decisions API из ноябрьского анонса). Это не взаимозаменяемые chat completions модели: сравнивай такие интерфейсы по калибровке и точности конкретных решений, а не по качеству длинной генерации.

## Мини-eval вместо выбора по одному числу

1. Собери 10–30 своих задач и критерии приёмки; раздели простые и сложные сценарии.
2. Зафиксируй model ID или checkpoint/revision, prompt, tools, effort, ограничения времени и бюджета.
3. Прогони одинаковые задачи. Проверяй отдельно правильность результата, JSON Schema, tool calls и регрессии. Валидный JSON не доказывает корректность данных.
4. Считай стоимость всех попыток, ручных исправлений и консультаций дорогих моделей, делённую на число принятых результатов. Сравни также долю успешных задач и p95 latency.
5. Для local измеряй отдельно скорость обработки входа и генерации, память и поведение на длинном контексте; не переноси результаты чужого GPU на своё железо.
6. Повтори после изменения backend, прайса или runtime. Для автоматизации проверяй реальный контракт endpoint, а не только совместимость названия API.

### Пример расчёта

Иллюстрация, не результат запуска: запрос с 100 000 оплачиваемых входных и 10 000 выходных токенов без кэша, инструментов и повторов стоит $1.20 на GPT-6.3 Astra (`gpt-6.3-astra`) и $0.30 на GPT-6.2 Sol (`gpt-6.2-sol`) при приведённых ставках Standard для короткого контекста. Это четырёхкратная разница за один вызов, но не обязательно за решённую задачу: дополнительные попытки и проверка могут изменить итог. Для маршрутизации сначала измерь дешёвого исполнителя, затем добавь эскалацию сложных случаев и сравни с дорогой моделью без маршрутизации.

Сравнительный прогон всех перечисленных моделей не выполнялся. Каталоги и model cards подтверждают опубликованные характеристики, но не доступность конкретного аккаунта и не качество на твоих данных.

## Связанные материалы

- [[Справочник основных LLM]] — сервисы и рабочие сценарии.
- [[Справочник LLM API]] — стоимость, лимиты и условия использования.
- [[_Local AI Index]] — выбор runtime и локальный запуск.
- [[Top_LLM_Index_2026-10|Предыдущий срез: октябрь 2026]] — исторический контекст.
