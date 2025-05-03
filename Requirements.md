# Требования

## User Stories
| ID    | Как … | Я хочу … | Чтобы … |
|-------|-------|----------|---------|
| **US‑01** | Менеджер | создавать / удалять динамическое правило | управлять логикой рекомендаций |
| **US‑02** | Менеджер | просматривать статистику срабатываний правил | анализировать эффективность |
| **US‑03** | Пользователь | получать рекомендации через Telegram‑бот | видеть подходящие продукты |
| **US‑04** | Пользователь | получать рекомендации через REST API | интегрировать в мобильное приложение |
| **US‑05** | Внешняя система | сбросить кэш приложения | устранить устаревшие данные |

## Нефункциональные требования
| ID | Требование |
|----|------------|
| **NFR‑01** | Время ответа API ≤ 200 мс в 95‑м перцентиле |
| **NFR‑02** | 99,9 % доступности в месяц |
| **NFR‑03** | Все HTTP‑эндпоинты описаны в OpenAPI и валидируются |
| **NFR‑04** | Тест‑покрытие кода ≥ 80 % |

## Use‑Case Diagram
```mermaid
usecaseDiagram
    actor Manager
    actor User
    actor ExternalSystem

    User --> (Get Recommendations via Bot)
    User --> (Get Recommendations via REST)

    Manager --> (Manage Dynamic Rules)
    Manager --> (View Rule Stats)

    ExternalSystem --> (Clear Caches)

---

## 2. Traceability (страница `Traceability`)

```markdown
# Матрица трассировки требований

| Req ID | GitHub Issue | Pull Request / Branch | Статус |
|--------|--------------|-----------------------|--------|
| US‑01  | #12 | !45 (feature/rule-crud) | Done |
| US‑02  | #18 | !52 (feature/stats) | Done |
| US‑03  | #22 | !60 (feature/telegram-bot) | Done |
| US‑04  | #25 | !63 (feature/recommend-api) | Done |
| US‑05  | #27 | !65 (feature/cache-endpoint) | Done |
| NFR‑01 | #30 | – | Done |
| NFR‑02 | #31 | – | Done |
| NFR‑03 | #32 | !67 (swagger) | Done |
| NFR‑04 | #33 | – | Done |