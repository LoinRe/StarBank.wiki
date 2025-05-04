# Требования для развертывания приложения

## Необходимые сервисы
- **PostgreSQL** (v12+) для хранения правил.
- **Product Catalog API** (доступ через HTTP) для получения актуальных списков товаров.
- **Telegram Bot API** (доступ в интернет) для отправки уведомлений.

## Сборка JAR-архива
```bash
mvn clean package -DskipTests
```

## Запуск приложения
```bash
# запуск в профиле prod
java -jar \
  -Dspring.profiles.active=prod \
  target/starbank-0.1.0.jar
```

## Переменные окружения
```bash
# Активный Spring-профиль
SPRING_PROFILES_ACTIVE=prod

# Подключение к PostgreSQL
DB_URL=jdbc:postgresql://<host>:<port>/<database>
DB_USERNAME=<username>
DB_PASSWORD=<password>
```