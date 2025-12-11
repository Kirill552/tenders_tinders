# План реализации: MVP Телеграм-бота Tender-Radar

**Ветка**: `001-tender-radar-mvp` | **Дата**: 2025-12-11 | **Спецификация**: `specs/001-tender-radar-mvp/spec.md`
**Входные данные**: Спецификация функции из `/specs/001-tender-radar-mvp/spec.md`

## Сводка

Разработка MVP Telegram-бота, реализующего "Tinder-механику" для поиска тендеров, с функционалом онбординга, кэширования предложений, и монетизацией через доступ к детальным AI-отчетам. Технически реализуется на Python (aiogram) с PostgreSQL и APScheduler.

## Технический контекст

**Язык/Версия**: Python 3.11.9
**Основные зависимости**: 
- `aiogram` (Telegram API framework)
- `sqlalchemy` + `asyncpg` (ORM & DB Driver)
- `pydantic` (Settings & Validation)
- `apscheduler` (TTL & Periodic tasks)
- `uv` (Package manager)
**Хранилище**: PostgreSQL (Docker)
**Тестирование**: `pytest`, `pytest-asyncio`, `testcontainers` (optional for DB)
**Целевая платформа**: Linux server (Docker container)
**Тип проекта**: Telegram Bot (Async IO)
**Цели производительности**: <1s отклик на кнопки, поддержка ~100 активных пользователей (MVP)
**Ограничения**: Работа в пределах лимитов Telegram Bot API (30 msg/sec), безопасность токенов.

## Проверка Конституции

*ГЕЙТ: Должен быть пройден до Фазы 0 (исследование).*

- [x] **Русский язык**: План и будущая документация на русском.
- [x] **Экосистема Python**: Используется Python 3.11.9, `venv`, `uv`, `asyncpg`.
- [x] **MVP Фокус**: Реализуется только функционал "Радар" и "Пейвол", без сложной подачи.
- [x] **Мобильный Ассистент**: Интерфейс через Telegram Bot.

## Структура проекта

### Документация (эта функция)

```text
specs/001-tender-radar-mvp/
├── plan.md              # Этот файл
├── research.md          # Вывод Фазы 0
├── data-model.md        # Вывод Фазы 1
├── quickstart.md        # Вывод Фазы 1
├── contracts/           # Вывод Фазы 1 (bot-interface.md)
└── tasks.md             # Вывод Фазы 2
```

### Исходный код (корень репозитория)

```text
src/
├── bot/                # Telegram Bot Layer
│   ├── handlers/       # Command & Callback handlers
│   │   ├── onboarding.py
│   │   ├── feed.py
│   │   └── payment.py
│   ├── keyboards/      # Inline & Reply markups
│   ├── middleware/     # Auth & Logging
│   └── states/         # FSM Group definitions
├── core/               # Infrastructure Layer
│   ├── config.py       # Pydantic Settings
│   ├── database.py     # SQLAlchemy session setup
│   └── scheduler.py    # APScheduler setup
├── models/             # Database Models (SQLAlchemy)
│   ├── user.py
│   ├── tender.py
│   └── transaction.py
├── services/           # Business Logic Layer
│   ├── tender_service.py # Filtering, Caching
│   ├── user_service.py   # Profile management
│   └── payment_service.py # Transaction logic
└── main.py             # Application Entrypoint

tests/
├── conftest.py
├── integration/
│   ├── test_onboarding_flow.py
│   └── test_db_operations.py
└── unit/
    └── test_tender_filter.py
```

**Решение по структуре**: Разделение на `bot` (представление), `services` (логика) и `models` (данные) обеспечивает чистоту архитектуры и тестируемость.

## Отслеживание сложности

| Нарушение | Почему необходимо | Более простая альтернатива отклонена, потому что |
|-----------|-------------------|-------------------------------------------------|
| PostgreSQL | Работа с транзакциями и надежность | SQLite (aiosqlite) хуже справляется с конкурентностью и миграциями данных при развитии продукта |