Ок, вот полная исправленная версия вашего Markdown-документа:

# Требования

## User Stories
| ID    | Как         | Я хочу                       | Чтобы                       |
|-------|-------------|------------------------------|-----------------------------|
| US‑01 | Менеджер    | CRUD‑управлять динамическими правилами | контролировать рекомендации |
| US‑02 | Менеджер    | просматривать статистику правил | оценивать эффективность    |
| US‑03 | Пользователь | получать рекомендации в Telegram‑боте | видеть подходящие продукты  |
| US‑04 | Пользователь | получать рекомендации через REST API | использовать в мобильном приложении |
| US‑05 | Внешняя система | сбросить кэш приложения      | очистить устаревшие данные |

## Нефункциональные требования
| ID     | Требование                     |
|--------|--------------------------------|
| NFR‑01 | Время ответа API ≤ 200 мс      |
| NFR‑02 | Доступность 99,9 %             |
| NFR‑03 | Все эндпоинты описаны в OpenAPI |
| NFR‑04 | Покрытие тестами ≥ 80 %        |

## Диаграмма вариантов использования

```mermaid
flowchart TD
    User["Пользователь"]
    Manager["Менеджер"]
    Ext["Внешняя система"]

    UC1["Получить рекомендации<br/>через бот"]
    UC2["Получить рекомендации<br/>через REST"]
    UC3["Управлять правилами"]
    UC4["Просматривать статистику"]
    UC5["Сбросить кэш"]

    User --> UC1
    User --> UC2
    Manager --> UC3
    Manager --> UC4
    Ext --> UC5

Traceability (страница Traceability)
# Матрица трассировки требований
<!-- замените #NN и PR #NN на реальные номера -->

| Req ID | GitHub Issue | Pull Request / Branch | Статус |
|--------|--------------|-----------------------|--------|
| US‑01  | #NN          | PR #NN (feature/rule-crud) | Done   |
| US‑02  | #NN          | PR #NN (feature/stats) | Done   |
| US‑03  | #NN          | PR #NN (feature/telegram-bot) | Done   |
| US‑04  | #NN          | PR #NN (feature/recommend-api) | Done   |
| US‑05  | #NN          | PR #NN (feature/cache-endpoint) | Done   |
| NFR‑01 | #NN          | –                     | Done   |
| NFR‑02 | #NN          | –                     | Done   |
| NFR‑03 | #NN          | PR #NN (swagger)      | Done   |
| NFR‑04 | #NN          | –                     | Done   |
IGNORE_WHEN_COPYING_START
content_copy
download
Use code [with caution](https://support.google.com/legal/answer/13505487).
Markdown
IGNORE_WHEN_COPYING_END
Теперь блок `mermaid` отделен от остального контента, и рендеринг диаграммы должен работать корректно в системах, поддерживающих Mermaid (например, GitHub, GitLab).
IGNORE_WHEN_COPYING_START
content_copy
download
Use code [with caution](https://support.google.com/legal/answer/13505487).
IGNORE_WHEN_COPYING_END