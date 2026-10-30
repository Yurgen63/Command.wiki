# Поведение системы (Activity Diagram)

Сценарий: обработка HTTP-запроса `GET /recommendation/{user_id}`.

## Диаграмма деятельности

```mermaid
flowchart TD
    Start(["GET /recommendation/{user_id}"]) --> Ctrl["Controller: извлечь user_id"]
    Ctrl --> Svc["RecommendationService.getRecommendations"]

    Svc --> StaticLoop{"Есть ещё статические правила?"}
    StaticLoop -- Да --> StaticCheck["Проверить правило<br/>Invest500 / TopSaving / SimpleCredit"]
    StaticCheck --> StaticMatch{"Условия выполнены?"}
    StaticMatch -- Да --> Add1["Добавить DTO в результат"]
    StaticMatch -- Нет --> StaticLoop
    Add1 --> StaticLoop
    StaticLoop -- Нет --> LoadDyn["Загрузить динамические правила из RuleRepository"]

    LoadDyn --> DynLoop{"Есть ещё динамические правила?"}
    DynLoop -- Да --> QueryLoop{"Есть ещё запросы в правиле?"}
    QueryLoop -- Да --> EvalQuery["RuleQueryFactory.getQuery → evaluate"]
    EvalQuery --> Negate{"negate = true?"}
    Negate -- Да --> Invert["Инвертировать результат"]
    Negate -- Нет --> CheckQ
    Invert --> CheckQ{"Результат true?"}
    CheckQ -- Нет --> DynLoop
    CheckQ -- Да --> QueryLoop
    QueryLoop -- Нет --> IncStats["RuleStatsRepository.increment"]
    IncStats --> Add2["Добавить DTO в результат"]
    Add2 --> DynLoop
    DynLoop -- Нет --> Build["RecommendationResponse"]
    Build --> End(["200 OK JSON"])
```

## Описание алгоритма

1. **Входная точка**: `RecommendationController` принимает запрос и извлекает `userId`.
2. **Статические правила**: `RecommendationService` последовательно проверяет все бины, реализующие `RecommendationRuleSet` (Invest 500, Top Saving, Простой кредит). Если правило срабатывает — рекомендация добавляется в общий список.
3. **Динамические правила**: сервис загружает из БД все правила, созданные менеджером. Для каждого правила:
   - Выполняется проверка каждого запроса (USER_OF, ACTIVE_USER_OF и т.д.).
   - Если указан флаг `negate`, результат запроса инвертируется.
   - Если **все** запросы вернули `true` — правило считается сработавшим. Увеличивается статистика (счётчик) и рекомендация добавляется в общий список.
4. **Формирование ответа**: Все найденные рекомендации (и статические, и динамические) объединяются в один JSON-массив и возвращаются клиенту с кодом 200 OK.