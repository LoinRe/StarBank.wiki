# Архитектура

## Component Diagram
```mermaid
graph TD
    subgraph Clients
        Bot[TG Bot]
        Mobile[Mobile App]
        Monitor[Monitoring System]
    end

    subgraph "StarBank (Spring Boot)"  // <-- ИСПРАВЛЕНО ЗДЕСЬ
        API[REST Controllers]
        RecService[Recommendation Service]
        DynEngine[Dynamic Rule Engine]
        StaticRules[Static Rule Sets]
        Cache[(Caffeine)]
        JPA[JPA Repositories]
        Stats[Rule Stats Service]
    end

    subgraph Databases
        PG[(PostgreSQL – rules)]
        H2[(H2 – history)]
    end

    Bot -->|HTTP| API
    Mobile -->|HTTP| API
    Monitor -->|HTTP| API

    API --> RecService
    RecService --> DynEngine
    RecService --> StaticRules
    RecService --> Cache
    RecService --> JPA
    DynEngine --> JPA
    Stats --> PG     // Предполагаем, что статистика пишется в основную БД правил
    JPA --> PG
    JPA --> H2