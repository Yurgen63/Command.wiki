# Таблица трейсинга требований

В этой таблице каждое требование связано с задачей (Issue) на GitHub. Статус отражает текущее состояние реализации.

## User Stories

| ID | Требование | Issue на GitHub | Статус |
|----|------------|-----------------|--------|
| US-1 | Получение рекомендаций через API | [#2](https://github.com/Yurgen63/Command/issues/2) | Done |
| US-2 | Получение рекомендаций через Telegram-бота | [#15](https://github.com/Yurgen63/Command/issues/15) | Done |
| US-3 | Управление динамическими правилами | [#11](https://github.com/Yurgen63/Command/issues/11) | Done |
| US-4 | Просмотр статистики срабатываний правил | [#11](https://github.com/Yurgen63/Command/issues/11) | Done |
| US-5 | Сброс кеша рекомендаций | [#14](https://github.com/Yurgen63/Command/issues/14) | Done |
| US-6 | Получение информации о сервисе | [#14](https://github.com/Yurgen63/Command/issues/14) | Done |

## Нефункциональные требования

| ID | Требование | Issue на GitHub | Статус |
|----|------------|-----------------|--------|
| NFR-1 | Производительность (≤ 500 мс, ≤ 10 SQL) | [#8](https://github.com/Yurgen63/Command/issues/8) | In Progress |
| NFR-2 | READ_ONLY + JdbcTemplate | [#9](https://github.com/Yurgen63/Command/issues/9) | Done |
| NFR-3 | Надёжность (read-only) | [#9](https://github.com/Yurgen63/Command/issues/9) | Done |
| NFR-4 | Расширяемость (Open/Closed) | [#7](https://github.com/Yurgen63/Command/issues/7) | Done |
| NFR-5 | Тестируемость (JUnit 5 + Mockito + @WebMvcTest) | [#10](https://github.com/Yurgen63/Command/issues/10) | Done |
| NFR-6 | Технологические ограничения (Java 17, Spring Boot 3) | [#9](https://github.com/Yurgen63/Command/issues/9) | Done |
| NFR-7 | Вторая БД (Postgres) + Liquibase | [#10](https://github.com/Yurgen63/Command/issues/10) | Done |
| NFR-8 | Кеширование (Caffeine) | [#14](https://github.com/Yurgen63/Command/issues/14) | Done |