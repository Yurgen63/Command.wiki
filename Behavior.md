markdown
# Поведение системы (Activity Diagram)

Сценарий: обработка HTTP-запроса `GET /recommendation/{user_id}`.

```mermaid
flowchart TD
    Start(["Начало: GET /recommendation/{user_id}"]) --> Ctrl["Controller: извлечь user_id"]
    Ctrl --> Svc["Service: получить список всех RecommendationRuleSet"]
    
    Svc --> LoopStart{"Есть еще правила?"}
    
    LoopStart -- Да --> GetRule["Взять следующее правило"]
    GetRule --> CheckRule["Rule.check userId"]
    
    CheckRule --> IsMatch{"Условия выполнены?"}
    
    IsMatch -- Да --> AddResult["Добавить RecommendationDto в результат"]
    AddResult --> LoopStart
    IsMatch -- Нет --> LoopStart
    
    LoopStart -- Нет --> BuildResponse["Собрать RecommendationResponse"]
    BuildResponse --> End(["Конец: 200 OK + JSON"])