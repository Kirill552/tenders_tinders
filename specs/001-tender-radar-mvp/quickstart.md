# Быстрый старт: Tender-Radar MVP

## Предварительные требования
1. **Python 3.11.9**
2. **uv** (Package Manager) - `pip install uv`
3. **Docker & Docker Compose** (для PostgreSQL)
4. **Telegram Bot Token** (от @BotFather)

## Установка окружения

1. **Клонирование и переход**:
   ```bash
   git clone <repo>
   cd tender-radar
   ```

2. **Создание venv и установка зависимостей**:
   ```bash
   uv venv
   # Windows
   .venv\Scripts\activate
   # Linux/Mac
   source .venv/bin/activate
   
   uv pip install -r requirements.txt
   ```

3. **Настройка переменных окружения**:
   Создайте файл `.env` на основе `.env.example`:
   ```env
   BOT_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11
   DB_HOST=localhost
   DB_PORT=5432
   DB_USER=postgres
   DB_PASS=postgres
   DB_NAME=tender_radar
   PAYMENT_PROVIDER_TOKEN=... # Или токен XTR
   ```

## Запуск Базы Данных

```bash
docker-compose up -d db
```

При первом запуске применятся миграции (Alembic).

## Запуск Бота

```bash
python -m src.main
```

## Тестирование

```bash
pytest tests/
```
