# setka-bot-mass — описание проекта

Внутренний инструмент массовой рассылки личных сообщений с PDF-вложением через API социальной сети «Сетка».

## 1. Цель

Автоматизировать отправку сообщения с PDF (например, резюме) людям, найденным по фильтру (профессия, статус, уровень связи), с контролем:

1. **Лимит** — задаётся максимальное количество отправляемых сообщений на одну рассылку.
2. **Дедупликация** — сообщение не отправляется тем, кому уже отправляли (в любой из прошлых рассылок).
3. **Тестовая отправка** — возможность отправить сообщение одному конкретному пользователю по его id (для проверки текста/PDF перед массовым запуском).

Авторизация в «Сетке» — по Bearer-токену. Токен **вводится пользователем при создании рассылки** (поле формы), приложение своих учёток в «Сетке» не имеет.

## 2. Интерфейс

Отдельного фронтенда нет. Управление — через REST API приложения и **Scalar API Reference** на `/docs` (современная замена Swagger UI, пакет [`scalar-fastapi`](https://github.com/scalar/scalar/tree/main/integrations/fastapi)): встроенный playground позволяет прямо из браузера заполнить форму, приложить PDF и запустить рассылку.

## 3. Архитектура

```
                ┌────────────────────────────────────────────┐
                │                docker compose               │
                │                                            │
 браузер ──────▶│  api (FastAPI + Scalar /docs)               │
 (Scalar UI)    │   │        │                                │
                │   │        └──────────▶ PostgreSQL          │
                │   │                      ▲                  │
                │   ▼                      │                  │
                │  RabbitMQ ──▶ worker ────┘                  │
                │  (очередь     (консьюмер)                   │
                │   send_tasks)     │                         │
                └───────────────────┼─────────────────────────┘
                                    ▼
                          API Сетки (внешний)
```

Два процесса из одного кодовой базы:

| Процесс | Роль |
|---|---|
| **api** | REST API + Scalar UI. Создаёт кампании, ищет получателей, публикует задания в очередь, отдаёт статистику. |
| **worker** | Консьюмер RabbitMQ. Берёт задание «отправить одному получателю», шлёт сообщение в API Сетки, пишет результат в БД. |

**Гранулярность очереди: одно сообщение RabbitMQ = один получатель** (payload: `campaign_id`, `recipient_id`). Это осознанное решение:

- ретраи точечные — упавшая отправка одному юзеру не трогает остальных;
- можно поднять несколько worker-ов параллельно;
- идемпотентность проста — worker перед отправкой проверяет `sent_log` по одному `external_user_id`;
- прогресс кампании виден в реальном времени по статусам получателей.

## 4. Схема данных (PostgreSQL)

### campaigns — рассылки
| Поле | Тип | Описание |
|---|---|---|
| id | uuid PK | |
| message_text | text | текст сообщения |
| pdf_path | text | путь к сохранённому PDF на диске |
| pdf_filename | text | оригинальное имя файла |
| filters | jsonb | фильтры поиска (profession, status, connection_level) |
| send_limit | int | максимум отправляемых сообщений |
| bearer_token | text | токен Сетки (см. §9 «Ограничения») |
| status | text | `created` / `running` / `finished` / `failed` |
| error | text nullable | причина ошибки (например, 401 — неверный токен) |
| created_at, started_at, finished_at | timestamptz | |

### recipients — получатели конкретной кампании
| Поле | Тип | Описание |
|---|---|---|
| id | uuid PK | |
| campaign_id | uuid FK → campaigns | |
| external_user_id | text | id пользователя в «Сетке» (`u_123456`) |
| name | text | имя (из ответа поиска, для отчётности) |
| status | text | `pending` / `sent` / `failed` / `skipped` |
| error | text nullable | текст ошибки отправки |
| message_id | text nullable | id сообщения из ответа Сетки |
| sent_at | timestamptz nullable | |

Уникальный индекс `(campaign_id, external_user_id)`.

### sent_log — глобальный журнал «кому уже отправляли»
| Поле | Тип | Описание |
|---|---|---|
| external_user_id | text PK (уникальный) | |
| campaign_id | uuid | какая кампания отправила |
| sent_at | timestamptz | |

Дедупликация работает через эту таблицу в двух местах:
1. при старте кампании — найденные пользователи, уже присутствующие в `sent_log`, не попадают в получатели;
2. в worker-е перед отправкой — повторная доставка задания из очереди не приводит к двойной отправке (идемпотентность).

## 5. REST API приложения

| Метод и путь | Назначение |
|---|---|
| `POST /campaigns` | Создать рассылку. Multipart-форма: `message_text`, `pdf` (файл), `filters` (JSON-строка), `send_limit`, `bearer_token`. Возвращает id кампании. |
| `POST /campaigns/{id}/start` | Запустить: поиск людей → дедупликация → срез до лимита → публикация заданий в очередь. |
| `GET /campaigns/{id}` | Статус и статистика: счётчики получателей по статусам. |
| `GET /campaigns` | Список кампаний. |
| `POST /test-send` | Тестовая отправка одному пользователю. Multipart: `recipient_id`, `message_text`, `pdf`, `bearer_token`, `record_to_sent_log` (bool, default `false` — тест не «сжигает» получателя для будущих рассылок). |
| `GET /health` | Проверка живости (для compose healthcheck). |

## 6. Поток данных рассылки

1. `POST /campaigns` — PDF сохраняется на диск (volume `uploads/`), кампания в БД со статусом `created`.
2. `POST /campaigns/{id}/start`:
   - статус → `running`;
   - клиент Сетки постранично вызывает поиск людей (см. §7.1, пагинация через `next_offset`);
   - из найденных исключаются user_id, уже присутствующие в `sent_log`;
   - список обрезается до `send_limit`;
   - для каждого создаётся запись `recipients (status=pending)` и публикуется задание в очередь `send_tasks` (durable, persistent, publisher confirms).
3. Worker на каждое задание:
   - читает recipient и campaign из БД;
   - проверяет `sent_log` — если user_id уже там, помечает `skipped` и ack;
   - отправляет сообщение с PDF (см. §7.2);
   - успех → `recipients.status=sent`, запись в `sent_log`, ack;
   - сетевая ошибка / 5xx → ретрай с backoff (retry-очередь с TTL), после N попыток → `failed`;
   - 401 → кампания помечается `failed` с текстом «неверный токен», задание не ретраится.
4. Когда все получатели в терминальном статусе — кампания `finished`.

## 7. API Сетки (внешний сервис)

> ⚠️ **Черновик.** Контракт ниже взят из документации к учебной постановке, а не снят с боевого `api-setka.ru`. Реальные эндпоинты, поля и коды ошибок выясняются в [#1 «Proxy sniffer api»](https://github.com/YanaKris/setka-bot-mass/issues/1) — после него этот раздел переписывается по фактам, а мок из [#6](https://github.com/YanaKris/setka-bot-mass/issues/6) правится под него. До тех пор раздел годится как рабочая гипотеза: он задаёт форму клиента (§8) и позволяет вести задачи, не дожидаясь реверса.

Выжимка из [документации](https://docs.google.com/document/u/2/d/1naBu8RO0VcJNsVy-7YSCGYbD8xn-IwrNF3oQU1fkOfw/mobilebasic) — здесь всё необходимое, ходить в Google Doc не нужно.

Общее: заголовок `Authorization: Bearer <token>`. **Базовый URL в документации не указан** — задаётся конфигом `SETKA_API_BASE_URL`.

### 7.1. Поиск людей — `POST /api/v1/search/people`

`Content-Type: application/json`

Запрос:
```json
{
  "filters": {
    "profession": "Инженер-программист",
    "status": "hiring",
    "connection_level": "strong"
  },
  "pagination": { "limit": 20, "offset": 0 }
}
```

Ответ `200 OK`:
```json
{
  "success": true,
  "data": {
    "total": 42,
    "items": [
      {
        "id": "u_123456",
        "name": "Анна Смирнова",
        "status": "online",
        "career": {
          "profession": "Инженер-программист",
          "industry": "Информационные технологии",
          "company": "Яндекс"
        },
        "connection_type": "strong"
      }
    ],
    "next_offset": 20
  }
}
```

Пагинация: повторять запрос, подставляя `next_offset` в `pagination.offset`, пока не соберём нужное количество или страницы не кончатся.

### 7.2. Отправка сообщения с PDF — `POST /api/v1/messages`

`Content-Type: multipart/form-data`

Поля формы:
- `recipient_id: u_123456`
- `text: Здравствуйте, рассмотрите моё резюме на позицию.`
- `file: resume.pdf` (бинарные данные)

Ответ `201 Created`:
```json
{
  "success": true,
  "data": {
    "message_id": "msg_98765",
    "recipient_id": "u_123456",
    "text": "Здравствуйте, рассмотрите моё резюме на позицию.",
    "attachments": [
      {
        "id": "att_001",
        "file_name": "resume.pdf",
        "file_size": 245760,
        "mime_type": "application/pdf",
        "download_url": "https://cdn.hh.ru/messages/msg_98765/resume.pdf"
      }
    ],
    "status": "sent",
    "timestamp": "2026-08-04T10:30:00+03:00"
  }
}
```

### 7.3. Чего в документации нет

Коды ошибок (401/429/5xx) и rate limits не описаны. Поэтому:
- любой не-2xx ответ логируем целиком (статус + тело);
- на сетевые ошибки и 5xx — ретраи с экспоненциальным backoff;
- 401 трактуем как «неверный/протухший токен» и останавливаем кампанию;
- для разработки и тестов используется собственный mock-сервер Сетки ([#6](https://github.com/YanaKris/setka-bot-mass/issues/6)).

## 8. Стек и структура

- Python 3.12, FastAPI, `scalar-fastapi` (UI на `/docs`)
- SQLAlchemy 2 (async) + Alembic, драйвер asyncpg
- aio-pika (RabbitMQ), httpx (клиент Сетки)
- pydantic-settings (конфиг из env), pytest + pytest-cov + respx
- Docker Compose: `postgres`, `rabbitmq`, `api`, `worker`, `setka-mock` (для dev)

```
src/setka_sender/
├── api/            # FastAPI-роуты — только HTTP-слой
├── services/       # бизнес-логика (CampaignService, SendService)
├── repositories/   # доступ к БД (CampaignRepository, RecipientRepository, SentLogRepository)
├── clients/        # SetkaClient — HTTP к «Сетке»
├── queue/          # publisher / consumer RabbitMQ
├── models/         # SQLAlchemy-модели
├── core/           # конфиг, фабрика сессий БД, логирование
└── worker.py       # entrypoint worker-процесса
mock_setka/        # mock-сервер Сетки (отдельное mini-FastAPI приложение)
tests/
├── unit/
├── integration/    # маркер @pytest.mark.integration, нужны postgres+rabbitmq
└── e2e/
```

Конфигурация (env / `.env`):

| Переменная | Пример |
|---|---|
| `DATABASE_URL` | `postgresql+asyncpg://app:app@postgres:5432/setka` |
| `RABBITMQ_URL` | `amqp://guest:guest@rabbitmq:5672/` |
| `SETKA_API_BASE_URL` | `http://setka-mock:8001` (dev) / реальный хост (prod) |
| `UPLOADS_DIR` | `/data/uploads` |
| `SEND_MAX_RETRIES` | `5` |

## 9. Ограничения и безопасность

- `bearer_token` хранится в БД **в открытом виде**. Для внутреннего инструмента это принятое ограничение; в публичный контур приложение выносить нельзя. Токен никогда не пишется в логи и не возвращается в ответах API (в схемах ответа поле исключено).
- Rate limits Сетки неизвестны — worker обрабатывает задания последовательно (prefetch=1 на консьюмера); при появлении 429 добавить паузы.

## 10. Стандарты разработки (обязательно к прочтению перед задачами)

Источник правды — **[CLAUDE.md](https://github.com/YanaKris/setka-bot-mass/blob/master/CLAUDE.md)** в корне репозитория. Этот же файл читает авто-ревью в CI и Claude Code у разработчика, поэтому правки вносятся туда, а не сюда.

Коротко, что там зафиксировано:

- **TDD без исключений** — сначала падающий тест, потом минимальный код до GREEN, потом рефакторинг. Тест, написанный после кода, ничего не доказывает.
- **ООП + SOLID** — SRP (клиент только HTTP, репозиторий только БД, сервис только оркестрация), DIP через `typing.Protocol` и внедрение через конструктор, OCP вместо правки чужих `if`-ов.
- **Слои** `api` → `services` → `repositories` / `clients` / `queue`; `services` не импортирует FastAPI, httpx и aio-pika.
- **DRY** — общий код (Bearer-заголовок, разбор ответов Сетки, фабрика сессий) в `core` и `clients`; копипаст между `api` и `worker` запрещён.
- **Покрытие** — ≥ 85 % всего (gate в CI), ≥ 90 % для `services`, `clients`, `repositories`; пирамида unit → integration → e2e.
- **Безопасность** — `bearer_token` не пишется в логи и не возвращается в ответах API; конфиг только из env.
- **Рабочий процесс** — одна задача = один issue = одна ветка = один PR; ветка `<номер issue>-slug`, в теле PR `Closes #N` (по этой привязке авто-ревью подтягивает критерии приёмки).

## 11. Декомпозиция

Задачи с критериями приёмки — в [issues](https://github.com/YanaKris/setka-bot-mass/issues):

| Issue | Задача | О чём |
|---|---|---|
| [#1](https://github.com/YanaKris/setka-bot-mass/issues/1) | Proxy sniffer api | реверс реального API `api-setka.ru` |
| [#2](https://github.com/YanaKris/setka-bot-mass/issues/2) | Init project | инфраструктура качества: CI, авто-ревью, стандарты |
| [#3](https://github.com/YanaKris/setka-bot-mass/issues/3) | T1. Project skeleton | каркас проекта: структура пакетов, конфиг, Scalar UI |
| [#4](https://github.com/YanaKris/setka-bot-mass/issues/4) | T2. Docker Compose | окружение одной командой |
| [#5](https://github.com/YanaKris/setka-bot-mass/issues/5) | T3. Database models and migrations | модели БД, Alembic, репозитории |
| [#6](https://github.com/YanaKris/setka-bot-mass/issues/6) | T4. Setka mock server | мок-сервер «Сетки» для dev и e2e |
| [#7](https://github.com/YanaKris/setka-bot-mass/issues/7) | T5. Setka client: people search | поиск людей с пагинацией |
| [#8](https://github.com/YanaKris/setka-bot-mass/issues/8) | T6. Setka client: send message with PDF | отправка сообщения с вложением |
| [#9](https://github.com/YanaKris/setka-bot-mass/issues/9) | T7. Campaign creation endpoint | `POST /campaigns` |
| [#10](https://github.com/YanaKris/setka-bot-mass/issues/10) | T8. Campaign start: recipient selection | отбор, дедупликация, лимит |
| [#11](https://github.com/YanaKris/setka-bot-mass/issues/11) | T9. RabbitMQ publishing | публикация заданий в очередь |
| [#12](https://github.com/YanaKris/setka-bot-mass/issues/12) | T10. Worker consumer | worker: разбор очереди и отправка |
| [#13](https://github.com/YanaKris/setka-bot-mass/issues/13) | T11. Test send to a single user | `POST /test-send` |
| [#14](https://github.com/YanaKris/setka-bot-mass/issues/14) | T12. Stats, retries and DLQ | наблюдаемость и устойчивость |
| [#15](https://github.com/YanaKris/setka-bot-mass/issues/15) | End-to-end acceptance check | сквозная проверка (definition of done) |
