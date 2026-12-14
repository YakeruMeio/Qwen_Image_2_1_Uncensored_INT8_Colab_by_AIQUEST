# Qwen-Image 2.1 Agent (ветка `agent-dev`)

**Статус:** в разработке. Стабильная версия без агента — в ветке [`main`](https://github.com/YakeruMeio/Qwen_Image_2_1_Uncensored_INT8_Colab_by_AIQUEST).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YakeruMeio/Qwen_Image_2_1_Uncensored_INT8_Colab_by_AIQUEST/blob/agent-dev/Qwen_Image_2_1_Agent.ipynb)

## Что нового по сравнению с `main`

- **Убран Cloudflare-тоннель.** Доступ к Gradio — через нативный `google.colab.kernel.proxyPort(SERVER_PORT)`, работает с российских IP.
- **FastAPI-слой** на внутреннем порту 8000: `POST /generate` (с `num_images`), `GET /job/{id}` (возвращает `status`, `result`, `progress`, `images`, `descriptions`).
- **Пакетная генерация карточек:** один запрос → N картинок → N описаний. Переключение памяти (Qwen-Image ↔ Qwen2-VL) делается **2 раза на батч** вместо `2×N`.
- **Описание композиции** — Qwen2-VL-2B-Instruct, локально, на русском, связным абзацем. Загружается один раз на батч.
- **Структура папок по клиентам:** `/clients/{имя}/{тип}/{проект}/` + `inbox` и `outbox`.
- **Динамические площадки:** `config.yaml` → `platforms`. Поле `cards_per_project` (по умолчанию 5). Бриф может переопределить через `карточек: N`.
- **Анимация** — AnimateDiff-Lightning на T4 (16 кадров, 384×384).
- **Опциональный пуш `config.yaml` на GitHub** через PyGithub и Colab Secrets.

## 🌐 Язык

Всё, что **видит пользователь**, — на русском:
- все `print` и `yield` сообщения в UI
- все `gr.update` (статусы, ошибки, подсказки)
- статусы API (`в очереди`, `работает`, `описывает`, `готово`, `ошибка: …`)
- поля `progress`, `descriptions`, `result` в ответе `/job/{id}`
- имена файлов в `outbox/` (кроме префикса `card_` и seed)
- sidecar-файлы (`_prompt.txt`, `_описание.txt`)

Внутренние имена переменных, констант, ключей словарей (`BASE_MODEL_TYPE`, `_describe_model_id`, `MODE_VIGGLE` и т.п.) остаются на английском — это технический слой.

## Требования

- Google Colab (бесплатный T4).
- Google Drive (папка `colab_Qwen_Agent`).
- (Опционально) Colab Secrets для записи конфига на GitHub и отправки email.

## Быстрый старт

1. Создайте на Google Drive папку `colab_Qwen_Agent`.
2. Запустите ячейки 1 → 8 по порядку.
3. Откройте Gradio по ссылке из `serve_kernel_port_as_window`.
4. Задания — в `colab_Qwen_Agent/inbox/`. Бриф — `brief.txt`, референс — `reference.jpg`.
5. Кнопка «Проверить inbox» в Gradio запустит обработку.

## Формат задания в `inbox/`

```
inbox/
└── клиент_название/         ← имя клиента (до подчёркивания)
    ├── brief.txt             ← описание задачи
    └── reference.jpg         ← референс (опционально)
```

**`brief.txt`** — свободный текст. Агент ищет:
- Название площадки: `ozon`, `wildberries`, `яндекс маркет`, `мегамаркет` и т.д.
- `карточек: N` — количество карточек (иначе из `config.platforms[platform].cards_per_project`, дефолт 5)

## Настройки в `config.yaml`

`platforms.{name}`:
- `domain` — домен для поиска требований
- `orientation` — ориентация (`3:4`, `1:1`)
- `recommended_res` — `[ширина, высота]`
- `cards_per_project` — количество карточек по умолчанию (5)
- `verified` — требования проверены вручную

`email.enabled` — по умолчанию `False`.

---

## ⚙️ Мемо: что менять в ячейках, а не в конфиге

### 1. BASE path — «chroot» агента (Ячейка 2)

```python
BASE = Path('/content/drive/MyDrive/colab_Qwen_Agent')
```

Все операции агента — только относительно `BASE`. Менять в двух местах: `BASE` и `ALLOWED_ROOT`. Плейсхолдеры Gradio в Ячейке 8 тоже содержат это имя.

### 2. Colab Secrets (Ячейки 4 и 7)

- GitHub: `GITHUB_PAT`, `GITHUB_REPO` (`owner/repo`), `GITHUB_BRANCH` (`agent-dev`).
- Email: `EMAIL_SENDER`, `EMAIL_PASSWORD`, `EMAIL_RECIPIENT`.
- Все секреты — с включённым «Notebook access».

### 3. Версии пакетов (Ячейка 1)

Фиксированы под Wan2GP на коммите `91301f0eda…`:
- `transformers==4.54.0` — Qwen3-VL-8B и Qwen2-VL-2B работают, PEFT совместим.
- `diffusers==0.36.0` — базовая версия для кастомного пайплайна Qwen21.
- `gradio==5.50.0` — проверенная; Gradio 6.x замедляет WanGP в 10 раз.
- `mmgp==3.8.2`, `comfy-kitchen==0.2.35` — движок оффлоада и INT8-ядра.

### 4. DTYPE (Ячейка 3)

`DTYPE = torch.bfloat16 if gpu.major >= 8 else torch.float16` — на T4 `float16`, на A100+ `bfloat16`. **Не меняйте вручную**.

### 5. Порты (Ячейки 4 и 8)

- **FastAPI** — 8000, внутренний, через `proxyPort` наружу не выходит.
- **Gradio** — `SERVER_PORT` (7860 по умолчанию). Меняете одну переменную в Ячейке 8 — обе точки подхватывают.

### 6. Что **не** менять в ячейках

Всё остальное — в `config.yaml`.

---

## ⚠️ Что работает, а что placeholder

### Работает
- INT8-модель Qwen-Image 2.1 Uncensored через Wan2GP + mmgp.
- 4 режима: Viggle (6 шагов), Pruna (8), Alibaba (4), Quality (40 + CFG).
- Пакетная генерация: `num_images` в API, слайдер в Gradio (1–10).
- Пакетное описание композиции: Qwen2-VL-2B, один проход на батч.
- Image-to-image через референс (`ref_image`).
- 4 задачи: Создать / Правка и мультиреференс / Инпейнт / Аутпейнт.
- Прозрачный фон (RGBA).
- Обработка `inbox` по кнопке + email-отчёт.
- Динамические площадки (добавление из API/брифа).
- Анимация через AnimateDiff-Lightning (16 кадров, 384×384).
- Опциональный пуш конфига на GitHub.

### Placeholder / ещё не реализовано
- **Pre-flight check** (проверка результата по требованиям площадки) — нет.
- **`_profile.json`** — заполняется, но не используется для подстановки контекста.
- **Inbox watching** — только кнопка.
- **Аутентификация API** — внутренний порт, но токена нет.
- **Сохранение состояния очереди** — при перезапуске сессии Colab очередь теряется.
- **Автоматический поиск требований площадок** — упрощённый `discover_platform`.

---

## 💡 Советы по VRAM/RAM на T4

- Пакетная генерация N=5 занимает ~3–5 минут (Viggle 6 шагов, 1024×1024). Описание серии — ~30–60 секунд.
- Qwen2-VL-2B требует ~4.5 ГБ VRAM. Одновременно с Qwen-Image (9+ ГБ) не поместится — `describe_batch` выгружает Qwen-Image на время описаний.
- OOM при `900×1200`? Уменьшите до `768×1024` или `512×768`.
- Анимация требует RAM (профиль `VerylowRAM_LowVRAM_Slowest` — минимум 24 ГБ). На бесплатном Colab может упасть.

---

## 🐛 Возможные проблемы

- **Имя класса `QwenImage21Pipeline`** в `diffusers` меняется между версиями — но мы используем Wan2GP, а не `diffusers.from_pretrained`.
- **`variant='int8'`** через `diffusers` не работает — INT8 идёт через `comfy-kitchen` + `optimum-quanto`.
- **AnimateDiff-Lightning** требует `EulerDiscreteScheduler` с `timestep_spacing="trailing"`, `beta_schedule="linear"`.
- **Порядок ячеек:** 3 → 4 → 5 → 8. Ячейка 5 (агент) должна выполниться до Ячейки 8 (Gradio).

---

## 🔗 Стабильная версия

Без агентского слоя, с Cloudflare-тоннелем: ветка [`main`](https://github.com/YakeruMeio/Qwen_Image_2_1_Uncensored_INT8_Colab_by_AIQUEST).
