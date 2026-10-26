```mermaid
classDiagram
    direction TB

    class RecommendationController {
        +getRecommendations(userId)
    }
    class RuleController {
        +create(dto)
        +findAll()
        +delete(id)
    }

    class RecommendationService {
        +getRecommendations(userId)
    }
    class RuleService {
        +create(dto)
        +findAll()
        +delete(id)
    }

    class DynamicRuleChecker {
        +check(userId, rule)
    }
    class RuleQueryFactory {
        +getQuery(type, arguments)
    }

    class RuleQuery {
        <<interface>>
        +evaluate(userId, arguments)
    }
    class UserOfQuery {
        +evaluate(userId, arguments)
    }
    class ActiveUserOfQuery {
        +evaluate(userId, arguments)
    }
    class TransactionSumCompareQuery {
        +evaluate(userId, arguments)
    }
    class DepositWithdrawCompareQuery {
        +evaluate(userId, arguments)
    }

    class RecommendationRuleSet {
        <<interface>>
        +check(userId)
    }
    class Invest500Rule {
        +check(userId)
    }
    class TopSavingRule {
        +check(userId)
    }
    class SimpleCreditRule {
        +check(userId)
    }

    class RecommendationsRepository {
        +countTransactions(userId, type)
        +hasProductType(userId, type)
        +getSumAmount(userId, type, txType)
        +getDepositWithdrawStats(userId, type)
        +getTopSavingStats(userId)
    }
    class RuleRepository {
        <<interface>>
        +findAll()
        +save(entity)
        +deleteById(id)
    }

    RecommendationController --> RecommendationService
    RuleController --> RuleService

    RecommendationService --> RecommendationRuleSet
    RecommendationService --> RuleRepository
    RecommendationService --> DynamicRuleChecker
    RuleService --> RuleRepository

    DynamicRuleChecker --> RuleQueryFactory
    RuleQueryFactory --> RuleQuery

    RuleQuery <|.. UserOfQuery
    RuleQuery <|.. ActiveUserOfQuery
    RuleQuery <|.. TransactionSumCompareQuery
    RuleQuery <|.. DepositWithdrawCompareQuery

    RecommendationRuleSet <|.. Invest500Rule
    RecommendationRuleSet <|.. TopSavingRule
    RecommendationRuleSet <|.. SimpleCreditRule

    UserOfQuery --> RecommendationsRepository
    ActiveUserOfQuery --> RecommendationsRepository
    TransactionSumCompareQuery --> RecommendationsRepository
    DepositWithdrawCompareQuery --> RecommendationsRepository
    Invest500Rule --> RecommendationsRepository
    TopSavingRule --> RecommendationsRepository
    SimpleCreditRule --> RecommendationsRepository
```