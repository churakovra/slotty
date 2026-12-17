# Slotty

Telegram-бот для преподавателей и их учеников. Преподаватель составляет расписание
и публикует свободные окошки, ученик записывается на подходящее время, переносит
занятия и оставляет отзывы. Бот состоит из двух процессов: обработчика Telegram
и отдельного notifier, который рассылает уведомления через RabbitMQ.

Версия: `0.0.8`.

## Возможности

### Преподаватель

- ведёт список учеников: прикрепляет и открепляет их по username;
- создаёт предметы с названием, длительностью и ценой, привязывает их к ученикам;
- добавляет окошки текстом на текущую или следующую неделю, очищает свободные
  окошки и удаляет отдельные;
- создаёт повторяющиеся правила для окошек;
- рассылает свободные окошки ученикам;
- настраивает напоминания перед занятием;
- подтверждает или отклоняет запросы учеников на перенос;
- смотрит статистику по занятиям и отзывы.

### Ученик

- получает свободные окошки от преподавателя и записывается на них;
- отменяет запись и запрашивает перенос;
- смотрит расписание занятий;
- оставляет оценку и комментарий после урока;
- смотрит свою статистику.

### Администратор

- выдаёт пользователю роль преподавателя командой `/make_teacher <username>`;
- открывает панель со сводкой по пользователям, преподавателям и занятиям.

## Стек

| Слой | Технологии |
| --- | --- |
| Telegram | aiogram 3, Python 3.12+ (в репозитории закреплён 3.13) |
| Хранилище | PostgreSQL 15, SQLAlchemy 2 (async), asyncpg, Alembic |
| Очередь | RabbitMQ, aio-pika |
| Валидация | Pydantic 2 |
| Запуск | Docker, Docker Compose, uv |
| Качество | Ruff, mypy, pytest |

## Быстрый старт

Нужны Docker с Docker Compose, `uv` (для миграций) и доступные из контейнеров
PostgreSQL и RabbitMQ: в `docker-compose.yml` описаны только процессы
приложения, база и брокер в него не входят.

1. Получите токен бота у [BotFather](https://t.me/BotFather).

2. Склонируйте репозиторий и создайте конфигурацию:

   ```bash
   git clone https://github.com/churakovra/slotty.git
   cd slotty
   cp .env.example app/config/envs/dev.env
   ```

3. Заполните `app/config/envs/dev.env`:

   ```dotenv
   APP_VERSION=dev
   BOT_TOKEN=123456:ABC...

   DB_NAME=slotty
   DB_USER=slotty
   DB_PASSWORD=slotty
   DB_HOST=postgres
   DB_PORT=5432

   AMQP_USER=slotty
   AMQP_PASSWORD=slotty
   AMQP_HOST=rabbitmq
   AMQP_PORT=5672
   AMQP_VHOST=/
   ```

   Настройки читаются из `app/config/envs/<APP_VERSION>.env`; если
   `APP_VERSION` не задан, используется `dev`. Значения `DB_HOST` и `AMQP_HOST`
   должны быть доступны из контейнеров.

4. Примените миграции к базе:

   ```bash
   make migrate
   ```

   Alembic подключается к `localhost`, поэтому запускайте миграции с хоста при
   опубликованном порте PostgreSQL.

5. Соберите и запустите приложение:

   ```bash
   docker compose up --build
   ```

   Запустятся два сервиса из одного образа: `scheduler` (опрос Telegram и
   отправка сообщений в RabbitMQ) и `notifier` (чтение очереди и доставка в
   Telegram). Логи: `make app-logs`. Остановка: `make app-down`.

## Локальная разработка

```bash
make install        # uv sync --locked
make migrate        # alembic upgrade head
make app            # запуск бота локально
```

Для отдельного запуска consumer:

```bash
SERVICE_TYPE=consumer APP_VERSION=dev uv run python -m app.main
```

В режимах `dev` и `qa` процесс приложения также открывает debugpy на порту
`5678`.

Команды качества:

```bash
make format         # ruff format
make lint           # ruff check
make fix            # форматирование и безопасные автоправки ruff
make typecheck      # mypy app
make check          # format-check, lint, unit-тесты, compileall
```

Тесты:

```bash
make test-unit          # быстрые unit-тесты, без БД
make test               # unit + integration с тестовым PostgreSQL в Docker
make test-integration   # только integration-тесты
make test-coverage      # полный прогон с coverage
```

Integration-тесты поднимают PostgreSQL 15 на `localhost:54321` через
`tests/docker-compose-test.yml` и требуют Docker. Полный список целей
`make` доступен через `make help`.

## Документация

Подробности по архитектуре, предметной области, разработке, эксплуатации и
тестированию — в [`docs/`](docs/README.md):

- [Архитектура](docs/architecture.md) — процессы, обработка update, слои,
  транзакции;
- [Доменная модель и сценарии](docs/domain.md) — роли, сущности, команды,
  сценарии преподавателя и ученика;
- [Разработка](docs/development.md) — настройка, команды, миграции;
- [Эксплуатация](docs/operations.md) — Docker Compose, RabbitMQ, ограничения;
- [Тестирование](docs/testing.md) — структура тестов и запуск.

## Структура

```text
slotty/
├── app/
│   ├── config/         настройки из переменных окружения
│   ├── database/       подключение, ORM, unit of work, миграции Alembic
│   ├── handlers/       команды, callback- и FSM-обработчики
│   ├── keyboard/       клавиатуры и callback-данные
│   ├── message/        модели и форматирование сообщений
│   ├── middlewares/    сессия БД, сервисы, пользователь
│   ├── notifier/       RabbitMQ producer/consumer и отправка сообщений
│   ├── repositories/   запросы к БД
│   ├── schemas/        Pydantic-схемы
│   ├── services/       бизнес-логика
│   ├── states/         состояния FSM
│   ├── utils/          строки бота, enum-ы, исключения, логирование
│   └── main.py         точка входа
├── docs/               документация
├── tests/              unit- и integration-тесты
├── .github/workflows/  CI
├── docker-compose.yml
├── Dockerfile
├── Makefile
├── pyproject.toml
└── uv.lock
```
