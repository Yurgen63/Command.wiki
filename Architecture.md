markdown
# Архитектура приложения

Ниже представлена диаграмма компонентов (в формате UML), отображающая слои приложения и связи между ними.

```mermaid
classDiagram
    direction TB

    class RecommendationController {
        +getRecommendations(userId: UUID) RecommendationResponse
    }

    class RecommendationService {
        -ruleSets: List~RecommendationRuleSet~
        +RecommendationService(ruleSets: List~RecommendationRuleSet~)
        +getRecommendations(userId: UUID) List~RecommendationDto~
    }

    class RecommendationRuleSet {
        <<interface>>
        +check(userId: UUID) Optional~RecommendationDto~
    }

    class Invest500Rule {
        -repository: RecommendationsRepository
        +check(userId: UUID) Optional~RecommendationDto~
    }

    class TopSavingRule {
        -repository: RecommendationsRepository
        +check(userId: UUID) Optional~RecommendationDto~
    }

    class SimpleCreditRule {
        -repository: RecommendationsRepository
        +check(userId: UUID) Optional~RecommendationDto~
    }

    class RecommendationsRepository {
        -jdbcTemplate: JdbcTemplate
        +hasProductType(userId: UUID, type: String) boolean
        +getSumAmount(userId: UUID, productType: String, transactionType: String) BigDecimal
        +getTopSavingStats(userId: UUID) TopSavingStats
    }

    class RecommendationDto {
        <<record>>
        +name: String
        +id: UUID
        +text: String
    }

    class RecommendationResponse {
        <<record>>
        +userId: UUID
        +recommendations: List~RecommendationDto~
    }

    %% Связи
    RecommendationController --> RecommendationService : использует
    RecommendationController ..> RecommendationResponse : создает
    RecommendationController ..> RecommendationDto : возвращает
    
    RecommendationService --> RecommendationRuleSet : вызывает все реализации
    
    RecommendationRuleSet <|.. Invest500Rule : реализует
    RecommendationRuleSet <|.. TopSavingRule : реализует
    RecommendationRuleSet <|.. SimpleCreditRule : реализует

    Invest500Rule --> RecommendationsRepository : использует
    TopSavingRule --> RecommendationsRepository : использует
    SimpleCreditRule --> RecommendationsRepository : использует

    RecommendationService ..> RecommendationDto : собирает