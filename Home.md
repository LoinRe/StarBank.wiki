# StarBank — Recommendation Service

**Краткое описание**  
Spring Boot‑сервис, который подбирает клиентам банка персональные продукты (карты, вклады, ИИС и т.д.) на основе **статических** и **динамических** правил.  
Сервис доступен через REST API и Telegram‑бот; менеджеры управляют правилами и смотрят статистику через административные эндпоинты.

---

## Стек технологий
| Слой | Технологии |
|------|------------|
| Язык / Framework | **Java 17**, Spring Boot 3 |
| Сборка | **Maven 3.9** (+ GitHub Actions CI) |
| Внешние интерфейсы | REST (OpenAPI/Swagger), Telegram Bot API |
| Хранение данных | PostgreSQL (правила), H2 (история), Liquibase |
| Кэш | Caffeine Cache |
| Тесты | JUnit 5, Mockito |
| Документация | springdoc‑openapi, Javadoc |

---

## Исполнители команды
| Участник | Роль |
|----------|------|
| **UlinSergey** | Backend Developer |
| **Labro0cd**   | Backend Developer |
| **DanilIsaev** | QA / DevOps |
| **LoinRe (Tanya)** | Team Lead / Architect |

---

## Быстрые ссылки
- **[Requirements](Requirements)** — User Story + NFR, Use‑Case‑диаграмма  
- **[Architecture](Architecture)** — диаграммы компонентов и activity  
- **[API ( Swagger UI )](https://github.com/LoinRe/StarBank/blob/main/docs/openapi.yaml)** — описание REST‑эндпоинтов  
- **[Deployment](Deployment)** — окружение, команды запуска, переменные среды  
- **[Traceability](Traceability)** — матрица «требование ↔ Issue/PR»  
- **[Project Board](https://github.com/users/LoinRe/projects/2)** — ход работ команды  

---

## Быстрый запуск (локально)

```bash
# Клонируем репозиторий
git clone https://github.com/LoinRe/StarBank.git
cd StarBank

# Сборка jar‑файла без тестов
mvn clean package -DskipTests

# Запуск приложения
java -jar target/starbank-0.1.0.jar
Репозиторий: https://github.com/LoinRe/StarBank
Версия сборки и git‑хеш доступны по эндпоинту /actuator/info.