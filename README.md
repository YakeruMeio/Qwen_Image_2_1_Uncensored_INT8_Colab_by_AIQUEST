# Qwen-Image 2.1 Agent (ветка `agent-dev`)

**Статус:** в разработке. Стабильная версия без агента — в ветке [`main`](https://github.com/YakeruMeio/Qwen_Image_2_1_Uncensored_INT8_Colab_by_AIQUEST).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YakeruMeio/Qwen_Image_2_1_Uncensored_INT8_Colab_by_AIQUEST/blob/agent-dev/Qwen_Image_2_1_Agent.ipynb)

## Что нового по сравнению с `main`

- **Убран Cloudflare-тоннель.** Доступ к Gradio — через нативный `google.colab.kernel.proxyPort(7860)`, работает с российских IP.
- **FastAPI-слой** на внутреннем порту 8000: эндпоинты `/generate` и `/job/{id}` для программного управления.
- **Структура папок по клиентам:** `/clients/{имя_клиента}/{тип_работы}/{проект}/` + `inbox` и `outbox`.
- **Динамические площадки** в `config.yaml`: Ozon, WB, Яндекс.Маркет, Мегамаркет.
- **Паспорт проекта:** sidecar-логи, `паспорт.md`, ZIP-архив на выходе.
- **Опциональный пуш `config.yaml` на GitHub** через PyGithub и Colab Secrets.

## Требования

- Google Colab (бесплатный T4).
- Google Drive (папка под агента, см. ниже).
- (Опционально) Colab Secrets для записи конфига на GitHub.

## Быстрый старт

1. Откройте ноутбук по бейджу выше.
2. **Перед запуском ячеек** создайте на Google Drive папку под агента, например `AI_Agent`.
3. В **Ячейке 2** замените `Workspace` на имя этой папки (см. раздел «BASE path»).
4. Запустите ячейки 1 → 7 по порядку.
5. В конце Ячейки 5 найдите ссылку `https://...proxyPort...` — откройте её.
6. Положите референс и бриф в `AI_Agent/inbox/`. Результаты ищите в `AI_Agent/outbox/`.

## Структура папок на Диске
