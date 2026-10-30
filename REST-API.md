# REST API — OpenAPI / Swagger

Сервис предоставляет REST API для получения рекомендаций, управления динамическими правилами и служебных операций.

Swagger UI доступен по адресу: `http://localhost:8080/swagger-ui/index.html`

## Сводная таблица эндпоинтов

| Метод | Путь | Описание |
|-------|------|----------|
| GET | `/recommendation/{userId}` | Получить рекомендации пользователя |
| POST | `/rule` | Создать динамическое правило |
| GET | `/rule` | Получить все динамические правила |
| DELETE | `/rule/{id}` | Удалить правило |
| GET | `/rule/stats` | Статистика срабатываний правил |
| POST | `/management/clear-caches` | Сбросить кеши рекомендаций |
| GET | `/management/info` | Информация о сервисе (name, version) |

## Примеры запросов

### GET /recommendation/{userId}

Возвращает список рекомендаций для указанного пользователя.

```bash
curl http://localhost:8080/recommendation/cd515076-5d8a-44be-930e-8d4fcb79f42d
Успешный ответ (200 OK):

```json
{
  "user_id": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "recommendations": [
    {
      "name": "Invest 500",
      "id": "147f6a0f-3b91-413b-ab99-87f081d60d5a",
      "text": "Откройте свой путь к успеху..."
    }
  ]
}
```
Если рекомендаций нет, возвращается пустой массив:

```json
{
  "user_id": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
  "recommendations": []
}
```
### POST /rule
Создает новое динамическое правило.

```bash
curl -X POST http://localhost:8080/rule \
  -H "Content-Type: application/json" \
  -d '{
    "product_name": "Новый продукт",
    "product_id": "11111111-1111-1111-1111-111111111111",
    "product_text": "Описание продукта",
    "rule": [
      { "query": "USER_OF", "arguments": ["DEBIT"], "negate": false },
      { "query": "TRANSACTION_SUM_COMPARE", "arguments": ["DEBIT", "DEPOSIT", ">", "10000"], "negate": false }
    ]
  }
```
### GET /rule
Возвращает список всех правил в формате {"data": [...]}.

### DELETE /rule/{id}
Удаляет правило по идентификатору. Возвращает 204 No Content при успехе или 404 Not Found, если правила нет.

### GET /rule/stats
Возвращает статистику срабатываний правил.

```json
{
  "stats": [
    { "rule_id": "1", "count": "5" }
  ]
}
```
### POST /management/clear-caches
Сбрасывает все кеши рекомендаций (countCache, sumCache, statsCache). Возвращает 200 OK.

### GET /management/info
Возвращает название и версию сервиса из pom.xml.

```json
{
  "name": "star",
  "version": "0.0.1-SNAPSHOT"
}
```