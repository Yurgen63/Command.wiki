markdown
# Развертывание проекта

## Требования к окружению
- Java JDK 17 или выше
- Maven 3.8+
- Файл базы данных `transaction.mv.db` в корневой директории проекта

## Конфигурация
В файле `src/main/resources/application.properties` должны быть указаны следующие параметры для подключения к H2:

```properties
application.recommendations-db.url=jdbc:h2:file:./transaction
spring.datasource.driver-class-name=org.h2.Driver
```
## Запуск приложения
# 1. Соберите проект с помощью Maven:
```
bash
mvn clean package
```
# 2. Запустите собранный JAR-файл:
```
bash
java -jar target/star-0.0.1-SNAPSHOT.jar
(Или для запуска в режиме разработки используйте mvn spring-boot:run)
```
# 3. Проверьте работу сервиса через curl:
```
bash
curl http://localhost:8080/recommendation/cd515076-5d8a-44be-930e-8d4fcb79f42d
```
## Диаграмма размещения
```mermaid
flowchart LR
    Client["Клиент (браузер, Postman)"] -- "HTTP (порт 8080)" --> App["Spring Boot Приложение"]
    App -- "JDBC (READ_ONLY)" --> DB[("База данных H2 (file: transaction.mv.db)")]
```
## Ограничения текущей итерации (MVP)
Один экземпляр приложения (H2 embedded не поддерживает шаринг между инстансами).

Отсутствует аутентификация и авторизация на уровне API.

База данных открывается только для чтения (READ_ONLY).

