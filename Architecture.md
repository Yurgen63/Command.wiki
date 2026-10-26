classDiagram
    direction TB

    %% --- КОНТРОЛЛЕРЫ ---
    class RecommendationController {
        +getRecommendations(userId: UUID) RecommendationResponse
    }

    class RuleController {
        +create(RuleDto) RuleDto
        +findAll() RuleListResponse
        +delete(id: Long) void
    }

    %% --- СЕРВИСЫ ---
    class RecommendationService {
        -fixedRules: List~RecommendationRuleSet~
        -ruleRepository: RuleRepository
        -ruleMapper: RuleMapper
        -dynamicRuleChecker: DynamicRuleChecker
        +getRecommendations(userId: UUID) List~RecommendationDto~
    }

    class RuleService {
        -repository: RuleRepository
        -mapper: RuleMapper
        +create(RuleDto) RuleDto
        +findAll() List~RuleDto~
        +delete(id: Long) void
    }

    %% --- СЛОЙ ДИНАМИЧЕСКИХ ПРАВИЛ (ПАТТЕРН СТРАТЕГИЯ) ---
    class DynamicRuleChecker {
        -queryFactory: RuleQueryFactory
        +check(userId: UUID, rule: RuleDto) Optional~RecommendationDto~
    }

    class RuleQueryFactory {
        -queries: Map~String, RuleQuery~
        +getQuery(type: String, arguments: List~String~) RuleQuery
        -validateArguments(type: String, args: List~String~) void
    }

    class RuleQuery {
        <<interface>>
        +getQueryType() String
        +evaluate(userId: UUID, arguments: List~String~) boolean
    }

    class UserOfQuery {
        +evaluate(userId: UUID, arguments: List~String~) boolean
    }
    class ActiveUserOfQuery {
        +evaluate(userId: UUID, arguments: List~String~) boolean
    }
    class TransactionSumCompareQuery {
        +evaluate(userId: UUID, arguments: List~String~) boolean
    }
    class DepositWithdrawCompareQuery {
        +evaluate(userId: UUID, arguments: List~String~) boolean
    }

    %% --- СЛОЙ СТАРЫХ ПРАВИЛ (ФИКСИРОВАННЫЕ) ---
    class RecommendationRuleSet {
        <<interface>>
        +check(userId: UUID) Optional~RecommendationDto~
    }
    class Invest500Rule
    class TopSavingRule
    class SimpleCreditRule

    %% --- РЕПОЗИТОРИИ И БД ---
    class RecommendationsRepository {
        -jdbcTemplate: JdbcTemplate
        -countCache: Cache~CountKey, Integer~
        -sumCache: Cache~SumKey, BigDecimal~
        -statsCache: Cache~StatsKey, DepositWithdrawStats~
        +countTransactions(userId: UUID, productType: String) int
        +hasProductType(userId: UUID, productType: String) boolean
        +getSumAmount(userId: UUID, productType: String, transactionType: String) BigDecimal
        +getDepositWithdrawStats(userId: UUID, productType: String) DepositWithdrawStats
        +getTopSavingStats(userId: UUID) TopSavingStats
    }

    class RuleRepository {
        <<interface>>
        +findAll() List~RuleEntity~
        +save(RuleEntity) RuleEntity
        +deleteById(id: Long) void
    }

    %% --- СУЩНОСТИ И DTO ---
    class RuleEntity {
        +id: Long
        +productName: String
        +productId: UUID
        +productText: String
        +queries: List~RuleQueryEntity~
    }
    class RuleQueryEntity {
        +id: Long
        +query: String
        +negate: boolean
        +position: int
        +arguments: List~String~
    }
    class RuleDto {
        <<record>>
    }
    class QueryDto {
        <<record>>
    }
    class RecommendationDto {
        <<record>>
    }

    %% --- СВЯЗИ ---
    
    %% Контроллеры
    RecommendationController --> RecommendationService
    RuleController --> RuleService
    
    %% Сервис рекомендаций
    RecommendationService --> RecommendationRuleSet : вызывает
    RecommendationService --> RuleRepository : читает динамические правила
    RecommendationService --> DynamicRuleChecker : проверяет правила
    RecommendationService ..> RecommendationDto : возвращает

    %% Сервис правил
    RuleService --> RuleRepository : CRUD
    RuleService --> RuleMapper : маппинг DTO/Entity

    %% Движок динамических правил
    DynamicRuleChecker --> RuleQueryFactory : получает стратегию
    RuleQueryFactory --> RuleQuery : возвращает
    RuleQuery <|.. UserOfQuery
    RuleQuery <|.. ActiveUserOfQuery
    RuleQuery <|.. TransactionSumCompareQuery
    RuleQuery <|.. DepositWithdrawCompareQuery
    
    %% Старые правила
    RecommendationRuleSet <|.. Invest500Rule
    RecommendationRuleSet <|.. TopSavingRule
    RecommendationRuleSet <|.. SimpleCreditRule

    %% Все правила используют репозиторий
    UserOfQuery --> RecommendationsRepository
    ActiveUserOfQuery --> RecommendationsRepository
    TransactionSumCompareQuery --> RecommendationsRepository
    DepositWithdrawCompareQuery --> RecommendationsRepository
    Invest500Rule --> RecommendationsRepository
    TopSavingRule --> RecommendationsRepository
    SimpleCreditRule --> RecommendationsRepository

    %% Базы данных
    RecommendationsRepository --> H2_DB : читает (Read-Only)
    RuleRepository --> PostgreSQL_DB : читает/пишет