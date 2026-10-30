# Таблица трейсинга требований

В этой таблице каждое требование связано с задачей (Issue) на GitHub. Статус отражает текущее состояние реализации.

## User Stories

| ID | Требование | Issue на GitHub | Статус |
|----|------------|-----------------|--------|
| US-1 | Получение рекомендаций через API | [#2](https://github.com/Yurgen63/Command/issues/2) | Done |
| US-2 | Получение рекомендаций через Telegram-бота | [#9](https://github.com/Yurgen63/Command/issues/9) | In Progress |
| US-3 | Управление динамическими правилами | [#11](https://github.com/Yurgen63/Command/issues/11) | In Progress |
| US-4 | Просмотр статистики срабатываний правил | [#11](https://github.com/Yurgen63/Command/issues/11) | In Progress |
| US-5 | Сброс кеша рекомендаций | [#14](https://github.com/Yurgen63/Command/issues/14) | In Progress |
| US-6 | Получение информации о сервисе | [#9](https://github.com/Yurgen63/Command/issues/9) | In Progress |

## Нефункциональные требования

| ID | Требование | Issue на GitHub | Статус |
|----|------------|-----------------|--------|
| NFR-1 | Производительность (≤ 500 мс, ≤ 10 SQL) | [#14](https://github.com/Yurgen63/Command/issues/14) | In Progress |
| NFR-2 | READ_ONLY + JdbcTemplate | [#8](https://github.com/Yurgen63/Command/issues/8) | Done |
| NFR-3 | Надёжность (read-only) | [#8](https://github.com/Yurgen63/Command/issues/8) | Done |
| NFR-4 | Расширяемость (Open/Closed) | [#12](https://github.com/Yurgen63/Command/issues/12) | In Progress |
| NFR-5 | Тестируемость (JUnit 5 + Mockito + @WebMvcTest) | [#9](https://github.com/Yurgen63/Command/issues/9) | In Progress |
| NFR-6 | Технологические ограничения (Java 17, Spring Boot 3) | [#10](https://github.com/Yurgen63/Command/issues/10) | In Progress |
| NFR-7 | Вторая БД (Postgres) + Liquibase | [#10](https://github.com/Yurgen63/Command/issues/10) | In Progress |
| NFR-8 | Кеширование (Caffeine) | [#14](https://github.com/Yurgen63/Command/issues/14) | In Progress |