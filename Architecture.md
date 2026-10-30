# Архитектура приложения

## Диаграмма компонентов

На диаграмме показаны основные компоненты Spring Boot приложения, а также внешние системы, с которыми оно взаимодействует.

```mermaid
flowchart TB
    subgraph External["Внешние системы"]
        TG[Telegram Bot API]
        ClientHTTP[HTTP-клиенты<br/>менеджер / внешняя система]
        TGUser[Telegram-пользователи]
    end

    subgraph App["Spring Boot приложение «Стар»"]
        Bot[StarRecommendationBot]
        BotSvc[BotRecommendationService]
        RecCtrl[RecommendationController]
        RuleCtrl[RuleController]
        MgmtCtrl[ManagementController]
        RecSvc[RecommendationService]
        RuleSvc[RuleService]
        Rules[Static Rules<br/>Invest500 / TopSaving / SimpleCredit]
        DynChecker[DynamicRuleChecker]
        Repo[RecommendationsRepository<br/>+ Caffeine cache]
        RuleRepo[RuleRepository JPA]
        UserRepo[UserRepository]
    end

    subgraph Data["Базы данных"]
        H2[(H2 READ-ONLY<br/>transactions.mv.db)]
        PG[(PostgreSQL<br/>динамические правила)]
    end

    TGUser -->|сообщения| TG
    TG -->|long polling| Bot
    Bot --> BotSvc
    BotSvc --> UserRepo
    BotSvc --> RecSvc

    ClientHTTP -->|GET /recommendation| RecCtrl
    ClientHTTP -->|CRUD /rule| RuleCtrl
    ClientHTTP -->|/management| MgmtCtrl

    RecCtrl --> RecSvc
    RuleCtrl --> RuleSvc
    MgmtCtrl --> Repo

    RecSvc --> Rules
    RecSvc --> DynChecker
    RecSvc --> RuleRepo
    DynChecker --> Repo
    Rules --> Repo
    UserRepo --> H2
    Repo --> H2
    RuleSvc --> RuleRepo
    RuleRepo --> PG