```markdown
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