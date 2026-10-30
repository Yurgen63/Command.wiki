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
```

## Описание компонентов

### Внешние интерфейсы (входящие вызовы)

* **RecommendationController** — REST-эндпоинт `GET /recommendation/{userId}`. Делегирует получение рекомендаций сервису `RecommendationService`.
* **RuleController** — REST-эндпоинт `/rule`. Предоставляет CRUD-операции для динамических правил и статистику (`/rule/stats`). Работает через `RuleService`.
* **ManagementController** — служебные эндпоинты `/management/clear-caches` (сброс кешей) и `/management/info` (информация о сервисе).
* **StarRecommendationBot** — Telegram-бот (long polling). Принимает команды от пользователей и отправляет ответы через `BotRecommendationService`.

### Внутренние компоненты

* **RecommendationService** — ядро бизнес-логики. Собирает рекомендации из двух источников:
*  1. Статические правила (`Invest500Rule`, `TopSavingRule`, `SimpleCreditRule`), реализующие интерфейс `RecommendationRuleSet`.
*  2. Динамические правила из БД, проверяемые через `DynamicRuleChecker`.
* **DynamicRuleChecker** — проверяет срабатывание одного динамического правила. Для каждого запроса в правиле получает реализацию `RuleQuery` из `RuleQueryFactory` и вызывает `evaluate()`.
* **RuleQueryFactory** — собирает все бины `RuleQuery` (USER_OF, ACTIVE_USER_OF, TRANSACTION_SUM_COMPARE, TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW) и валидирует аргументы.
* **RecommendationsRepository** — доступ к БД транзакций (H2, read-only) через `JdbcTemplate`. Результаты кешируются в Caffeine.
* **RuleRepository** — JPA-репозиторий для динамических правил (PostgreSQL).
* **UserRepository** — JDBC-репозиторий для поиска пользователя по username (используется ботом).

### Базы данных

* **H2** — файл `transaction.mv.db`, режим READ_ONLY. Хранит транзакции клиентов.
* **PostgreSQL** — хранит динамические правила и статистику срабатываний. Миграции через Liquibase.