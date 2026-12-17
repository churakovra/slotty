# Slotty

Telegram-бот для преподавателей и учеников: преподаватель публикует свободные окошки, ученик записывается на занятие, переносит его и оставляет отзыв. Бот состоит из обработчика Telegram и отдельного notifier, который рассылает уведомления через RabbitMQ.

Версия: `0.0.8`.

## Возможности

- **Преподаватель:** ученики, предметы, свободные окошки и повторяющиеся правила, рассылка окошек, напоминания, запросы на перенос, статистика и отзывы.
- **Ученик:** запись на свободные окошки, отмена и перенос, расписание, отзывы и статистика.
- **Администратор:** выдача роли преподавателя командой `/make_teacher <username>` и панель со сводкой.

## Стек

aiogram 3, Python 3.12+, PostgreSQL 15, SQLAlchemy 2 (async), asyncpg, Alembic, RabbitMQ (aio-pika), Pydantic 2, Docker Compose, uv. Качество: Ruff, mypy, pytest.

## Быстрый старт

Нужны Docker Compose, `uv` и доступные из контейнеров PostgreSQL и RabbitMQ.

```bash
git clone https://github.com/churakovra/slotty.git
cd slotty
cp .env.example app/config/envs/dev.env   # заполните BOT_TOKEN, DB_*, AMQP_*
make migrate
docker compose up --build
```

Настройки читаются из `app/config/envs/<APP_VERSION>.env` (по умолчанию `dev`). Alembic подключается к `localhost`, поэтому миграции запускаются с хоста при опубликованном порте PostgreSQL. Запускаются два сервиса: `scheduler` и `notifier`.

## Разработка

```bash
make install        # uv sync --locked
make app            # локальный запуск бота
make test-unit      # unit-тесты без БД
make test           # unit + integration с тестовым PostgreSQL
make check          # format-check, lint, unit-тесты, compileall
make lint
make typecheck      # mypy
```

Integration-тесты поднимают PostgreSQL 15 на `localhost:54321` через Docker. Полный список целей — `make help`.

## Документация

Архитектура, доменная модель, разработка, эксплуатация и тестирование — в [`docs/`](docs/README.md).
