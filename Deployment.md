# Развертывание проекта

## Требования к окружению

- **Java JDK 17** или выше
- **Maven 3.8+** (или используйте встроенный `mvnw`)
- **PostgreSQL 14+** — для хранения динамических правил
- Файл базы данных `transaction.mv.db` в корневой директории проекта — для чтения транзакций (H2, read-only)

## Подготовка баз данных

### 1. База данных для транзакций (H2)

Файл `transaction.mv.db` должен находиться в корне проекта. Он подключается в режиме `READ_ONLY` и не требует дополнительной настройки.

### 2. База данных для динамических правил (PostgreSQL)

Перед запуском приложения создайте базу данных и пользователя. Выполните в `psql` (или pgAdmin):

```sql
CREATE DATABASE star;
CREATE USER star WITH PASSWORD 'star';
GRANT ALL PRIVILEGES ON DATABASE star TO star;
```
Миграции Liquibase применятся автоматически при старте приложения.

### Сборка JAR-архива

```bash
./mvnw clean package
```
Результат: target/star-0.0.1-SNAPSHOT.jar. В процессе сборки автоматически прогоняются тесты (36 тестов).

### Запуск приложения

```bash
java -jar target/star-0.0.1-SNAPSHOT.jar
Приложение запустится на порту 8080.
```
## Переменные среды (Spring Boot Configuration)

Параметры в `application.properties` можно переопределить через переменные среды. Это удобно для запуска в Docker или CI/CD.

| Property в `application.properties` | Переменная среды | Пример значения |
|-------------------------------------|------------------|-----------------|
| `spring.datasource.url` | `SPRING_DATASOURCE_URL` | `jdbc:postgresql://localhost:5432/star` |
| `spring.datasource.username` | `SPRING_DATASOURCE_USERNAME` | `star` |
| `spring.datasource.password` | `SPRING_DATASOURCE_PASSWORD` | `star` |
| `application.recommendations-db.url` | `APPLICATION_RECOMMENDATIONS_DB_URL` | `jdbc:h2:file:./transaction;ACCESS_MODE_DATA=r` |
| `telegram.bot.token` | `TELEGRAM_BOT_TOKEN` | `<токен_бота>` |
| `telegram.bot.username` | `TELEGRAM_BOT_USERNAME` | `StarRecommendationBot` |

### Проверка работоспособности
После запуска откройте в браузере:

Swagger UI: http://localhost:8080/swagger-ui/index.html

Пример запроса рекомендаций: http://localhost:8080/recommendation/cd515076-5d8a-44be-930e-8d4fcb79f42d
