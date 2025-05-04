# Архитектура

### Диаграмма компонентов (Component Diagram)

```mermaid
flowchart TD
  %% Клиенты
  subgraph Clients
    Bot[TG Bot]
    Monitor[Monitoring System]
    ExtSys[Внешняя система сброса кэша]
  end

  %% Приложение
  subgraph StarBankApp["StarBank Recommendation App"]
    API[REST Controllers]
    RecSvc[Recommendation Service]
    DynEngine[Dynamic Rule Engine]
    StaticRules[Static Rule Repository]
    Cache[(Caffeine Cache)]
    Repo[JPA Repositories]
    StatsSvc[Rule Statistics Service]
  end

  %% Базы данных
  subgraph Databases
    RulesDB[(PostgreSQL Rules)]
    HistoryDB[(H2 User History)]
  end

  %% Внешние сервисы
  subgraph ExternalSystems
    CatalogAPI[Product Catalog API]
  end

  %% Входящие запросы
  Bot     -->|REST| API
  Monitor -->|REST| API
  ExtSys  -->|REST| API

  %% Внутренние связи
  API       --> RecSvc
  RecSvc    --> Cache
  RecSvc    --> DynEngine
  RecSvc    --> StaticRules
  RecSvc    --> Repo
  RecSvc    --> CatalogAPI

  DynEngine --> Repo
  DynEngine --> StatsSvc
  StatsSvc  --> RulesDB

  Repo      --> RulesDB
  Repo      --> HistoryDB
```

**Пояснение к компонентам:**

*   **Clients**
    *   `TG Bot` отправляет REST‑запросы к приложению.
    *   `Monitoring System` опрашивает метрики и статус через API.
    *   `Внешняя система сброса кэша` вызывает эндпоинт очистки Caffeine Cache.
*   **StarBank Recommendation App**
    *   `REST Controllers` принимают запросы и передают управление в сервис.
    *   `Recommendation Service` проверяет кэш, загружает статические и динамические правила, агрегирует результат и возвращает ответ.
    *   `Dynamic Rule Engine` подтягивает актуальные правила из БД и статистику.
    *   `Static Rule Repository` хранит жёстко заданные правила.
    *   `JPA Repositories` работают с PostgreSQL (правила) и H2 (история взаимодействий).
    *   `Rule Statistics Service` собирает и хранит статистику применения правил.
*   **Databases**
    *   `PostgreSQL Rules`: Хранилище динамических правил и статистики.
    *   `H2 User History`: Временная БД для истории пользователя (может быть заменена).
*   **External Systems**
    *   `Product Catalog API` — источник актуального списка товаров.

---

### Алгоритм выдачи рекомендаций (Flowchart Diagram)

```mermaid
flowchart TD
    Start([Начало процесса]) --> CheckCache{Есть ли свежий кэш?}
    CheckCache -- Да --> FromCache[/Вернуть из кэша/] --> ReturnResp[/Отдать рекомендации клиенту/] --> End([Конец процесса])
    CheckCache -- Нет --> LoadProfile[/Загрузить профиль и историю/]
    LoadProfile --> LoadStatic[/Загрузить статические правила/]
    LoadStatic --> LoadDynamic[/Запросить динамические правила/]
    LoadDynamic --> ApplyRules[/Применить правила/]
    ApplyRules --> FilterSort[/Отфильтровать и ранжировать/]
    FilterSort --> SaveCache[/Сохранить результат в кэш/]
    SaveCache --> ReturnResp
```

**Описание алгоритма выдачи рекомендаций:**

1.  **Проверка кэша**: Если для пользователя есть свежий результат в кэше (Caffeine) — возвращаем его немедленно.
2.  **Загрузка данных**: Если кэша нет или он устарел:
    *   Загружаем профиль пользователя и его историю взаимодействий (из `HistoryDB`).
    *   Загружаем статические правила (белые/черные списки) из `Static Rule Repository`.
    *   Загружаем динамические правила из `RulesDB` через `Dynamic Rule Engine`.
    *   При необходимости обращаемся к `Product Catalog API` за актуальными данными о товарах.
3.  **Применение правил**: Обрабатываем данные пользователя: сначала применяем статические правила, затем динамические.
4.  **Фильтрация и ранжирование**: Объединяем результаты применения правил, удаляем дубликаты/неподходящие товары, сортируем по релевантности.
5.  **Кэширование**: Сохраняем полученный список рекомендаций в кэш (Caffeine) для данного пользователя с установленным временем жизни.
6.  **Ответ клиенту**: Отправляем итоговый список рекомендаций через REST API (`TG Bot` или `Mobile App`).