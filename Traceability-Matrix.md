# Таблица трейсинга требований

В этой таблице каждое требование связано с задачей (Issue) на GitHub. Статус отражает текущее состояние реализации.

## User Stories (Бизнес-требования)

| ID | Требование | Issue на GitHub | Статус |
|----|------------|-----------------|--------|
| US-1 | Получение рекомендаций через API (включая 3 статических правила) | [#2](https://github.com/Yurgen63/Command/issues/2), [#4](https://github.com/Yurgen63/Command/issues/4), [#5](https://github.com/Yurgen63/Command/issues/5), [#6](https://github.com/Yurgen63/Command/issues/6) | Done |
| US-2 | Получение рекомендаций через Telegram-бота | [#18](https://github.com/Yurgen63/Command/issues/18) | Done |
| US-3 | Управление динамическими правилами (CRUD + интеграция) | [#11](https://github.com/Yurgen63/Command/issues/11), [#13](https://github.com/Yurgen63/Command/issues/13) | Done |
| US-4 | Просмотр статистики срабатываний правил | [#19](https://github.com/Yurgen63/Command/issues/19) | Done |
| US-5 | Сброс кеша рекомендаций | [#20](https://github.com/Yurgen63/Command/issues/20) | Done |
| US-6 | Получение информации о сервисе | [#20](https://github.com/Yurgen63/Command/issues/20) | Done |

## Нефункциональные требования

| ID | Требование | Issue на GitHub | Статус |
|----|------------|-----------------|--------|
| NFR-1 | Производительность (≤ 500 мс, ≤ 10 SQL) | [#14](https://github.com/Yurgen63/Command/issues/14) | Done |
| NFR-2 | READ_ONLY + JdbcTemplate | [#7](https://github.com/Yurgen63/Command/issues/7), [#8](https://github.com/Yurgen63/Command/issues/8) | Done |
| NFR-3 | Надёжность (read-only) | [#8](https://github.com/Yurgen63/Command/issues/8) | Done |
| NFR-4 | Расширяемость (Open/Closed, движок запросов) | [#3](https://github.com/Yurgen63/Command/issues/3), [#12](https://github.com/Yurgen63/Command/issues/12) | Done |
| NFR-5 | Тестируемость (JUnit 5 + Mockito + Swagger + Wiki) | [#9](https://github.com/Yurgen63/Command/issues/9) | Done |
| NFR-6 | Технологические ограничения (Java 17, Spring Boot 3) | [#10](https://github.com/Yurgen63/Command/issues/10) | Done |
| NFR-7 | Вторая БД (Postgres) + Liquibase | [#10](https://github.com/Yurgen63/Command/issues/10) | Done |
| NFR-8 | Кеширование (Caffeine) | [#14](https://github.com/Yurgen63/Command/issues/14) | Done |