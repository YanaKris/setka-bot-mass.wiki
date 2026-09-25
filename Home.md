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
| filters | jsonb | фильтры поиска — параметры `GET /v1/search/accounts`: `text`, `status_ids`, `position_ids` (см. §7.2) |
| send_limit | int | максимум отправляемых сообщений |
| bearer_token | text | токен Сетки (см. §9 «Ограничения») |
| status | text | `created` / `running` / `finished` / `failed` / `stopped` |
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
| `POST /campaigns/{id}/preview` | Показать, кому уйдёт: поиск → дедупликация → срез до лимита, **без отправки и без записи в БД**. |
| `POST /campaigns/{id}/start` | Запустить: то же, что `preview`, плюс создание получателей и публикация заданий в очередь. |
| `POST /campaigns/{id}/stop` | Остановить идущую рассылку: кампания → `stopped`, оставшиеся получатели → `skipped`. |
| `GET /campaigns/{id}` | Статус и статистика: счётчики получателей по статусам. |
| `GET /campaigns` | Список кампаний. |
| `POST /test-send` | Тестовая отправка одному пользователю. Multipart: `recipient_id`, `message_text`, `pdf`, `bearer_token`, `record_to_sent_log` (bool, default `false` — тест не «сжигает» получателя для будущих рассылок). |
| `GET /health` | Проверка живости (для compose healthcheck). |

## 6. Поток данных рассылки

1. `POST /campaigns` — PDF сохраняется на диск (volume `uploads/`), кампания в БД со статусом `created`.
2. `POST /campaigns/{id}/start`:
   - статус → `running`;
   - клиент Сетки постранично вызывает поиск людей (см. §7.2, пагинация курсорная);
   - из найденных исключаются user_id, уже присутствующие в `sent_log`;
   - список обрезается до `send_limit`;
   - для каждого создаётся запись `recipients (status=pending)` и публикуется задание в очередь `send_tasks` (durable, persistent, publisher confirms).
3. Worker на каждое задание:
   - читает recipient и campaign из БД;
   - проверяет `sent_log` — если user_id уже там, помечает `skipped` и ack;
   - отправляет сообщение с PDF (см. §7.4 — контракт не разведан, шаг «получатель → чат» может добавиться);
   - успех → `recipients.status=sent`, запись в `sent_log`, ack;
   - сетевая ошибка / 5xx → ретрай с backoff (retry-очередь с TTL), после N попыток → `failed`;
   - 401 → кампания помечается `failed` с текстом «неверный токен», задание не ретраится (политика под вопросом: при коротком TTL токена это штатный исход, а не авария — §7.5).
4. Когда все получатели в терминальном статусе — кампания `finished`.
5. Если в процессе вызван `POST /campaigns/{id}/stop` — кампания переходит в `stopped`. Очередь при этом не чистится: worker сверяет статус кампании перед каждой отправкой и помечает оставшихся `skipped`, поэтому неразобранные задания протекают вхолостую за секунды.

## 7. API Сетки (внешний сервис)

> **Снят с боевого API частично.** Поиск людей и чтение чатов подтверждены трафиком — коллекция Insomnia в [#1 «Proxy sniffer api»](https://github.com/YanaKris/setka-bot-mass/issues/1), сессия 15–16.09.2026. **Отправка сообщения с PDF в реверс не попала**, по ней фактов нет — см. §7.4. Тел ответов в коллекции тоже нет: Insomnia сохраняет только запросы.

### 7.1. Общее

| | |
|---|---|
| Базовый URL | `https://api.setka.ru` |
| Версионирование | в пути — `/v1/…`, `/v2/…`; префикса `/api` нет |
| Авторизация | `Authorization: Bearer <JWT>` |

Хост `api-setka.ru`, который фигурировал в черновике этого раздела, в трафике не встречается — правильный `api.setka.ru`. Конфиг `SETKA_API_BASE_URL` остаётся: в dev туда подставляется мок ([#6](https://github.com/YanaKris/setka-bot-mass/issues/6)).

Токен — **JWT RS256**, payload: `jti`, `account_id` (UUID), `account_legacy_id` (число), `roles`, `permissions`, `exp`. Поля `iat` нет.

> ⚠️ **Токен, судя по всему, короткоживущий — и это ломает §1.** Точный TTL по коллекции не вычислить, но за одну сессию реверса токен пришлось перехватывать дважды: `exp` двух токенов одного аккаунта расходятся на 17 минут (16.09 11:38:49 и 11:55:40 MSK), причём у второго `exp` наступил через 20 секунд после последней правки запроса. Порядок — минуты, не часы.
>
> Модель «пользователь вводит токен один раз при создании рассылки» (§1) рассчитана на долгоживущий токен. Если TTL действительно минуты, массовая рассылка упадёт с `401` посередине: worker идёт по получателям последовательно с `prefetch=1`, да ещё и с паузой `SEND_DELAY_SECONDS` между отправками. Измерить TTL и выбрать решение (refresh, повторный ввод, что-то ещё) нужно **до** задачи [#8](https://github.com/YanaKris/setka-bot-mass/issues/8) — этим занимается [#21](https://github.com/YanaKris/setka-bot-mass/issues/21).

### 7.2. Поиск людей — `GET /v1/search/accounts`

Не `POST` с JSON-телом, как было в черновике, а `GET` с query-параметрами:

| Параметр | Наблюдалось | Что это |
|---|---|---|
| `text` | пустая строка | текстовый поиск |
| `status_ids` | `2` | фильтр по статусу; справочник допустимых id **неизвестен** |
| `position_ids` | `271ced3e-a163-49c6-b17a-15f0489049b1` | фильтр по должности, UUID; справочник **неизвестен** |
| `cursor` | пусто / `eyJvZmZzZXQiOjQwfQ==` | курсор пагинации |

Фильтры комбинируются — в коллекции есть запрос с одним `status_ids` и запрос с `status_ids` + `position_ids`.

**Пагинация курсорная.** `cursor` — base64 от JSON: `eyJvZmZzZXQiOjQwfQ==` разворачивается в `{"offset":40}`. Первая страница запрашивается с пустым `cursor`, наблюдаемый шаг — 40 записей.

Чего **нет**: тела ответа. Поля объекта аккаунта, имя массива с результатами, наличие `total` и то, откуда брать следующий курсор (из тела ответа или считать самим) — надо снимать отдельно. Без этого [#7](https://github.com/YanaKris/setka-bot-mass/issues/7) не закрыть.

### 7.3. Чаты — `GET /v2/chats/{chat_id}`

`GET /v2/chats/{chat_id}?direction=PREV&cursor=&limit=30`, где `chat_id` — UUID.

| Параметр | Наблюдалось |
|---|---|
| `direction` | `PREV` |
| `cursor` | пусто |
| `limit` | `30` |

Рассылке этот эндпоинт напрямую не нужен, но он показывает, что переписка живёт в `/v2/chats` — и отправка, вероятно, где-то рядом. Это подсказка для добора реверса, а не контракт.

### 7.4. Отправка сообщения с PDF — **не разведана**

Главный для проекта вызов в реверс не попал: в коллекции только `GET`-запросы — ни отправки сообщения, ни загрузки файла. Фактов по [#8](https://github.com/YanaKris/setka-bot-mass/issues/8) нет вообще, и это блокер — без отправки рассылка не существует.

Что известно косвенно: переписка лежит в `/v2/chats/{chat_id}` (§7.3), то есть отправка почти наверняка живёт под тем же префиксом и адресуется `chat_id`-ом, а не `account_id`-ом. Если так, появляется шаг, которого нет ни в схеме данных (§4), ни в потоке рассылки (§6): **получателя из поиска надо сначала превратить в чат** — найти существующий или создать. Ни один эндпоинт для этого не снят.

Гипотеза из [учебной документации](https://docs.google.com/document/u/2/d/1naBu8RO0VcJNsVy-7YSCGYbD8xn-IwrNF3oQU1fkOfw/mobilebasic) — `POST /api/v1/messages`, `multipart/form-data` с полями `recipient_id`, `text`, `file`, ответ `201` с `message_id` и списком `attachments`. Держать её как ориентир можно только в части «что нам нужно передать» (адресат, текст, файл): стиль путей в ней (`/api/v1`, `recipient_id` вместо `chat_id`) боевому API уже противоречит, а домен в примере ответа был вообще от другого сервиса. Как контракт для кода она не годится.

**Что нужно снять, чтобы закрыть #8:** поиск/создание чата по аккаунту, отправка сообщения в чат, загрузка вложения (отдельным запросом или тем же multipart), тела ответов и коды ошибок. Добор реверса — задача [#20](https://github.com/YanaKris/setka-bot-mass/issues/20).

### 7.5. Ошибки и лимиты

Ни одного не-2xx ответа в реверсе не зафиксировано: коды ошибок и rate limits по-прежнему неизвестны. Политика на время неопределённости:

- любой не-2xx ответ логируем целиком (статус + тело) — это и есть способ добрать знание о контракте;
- на сетевые ошибки и 5xx — ретраи с экспоненциальным backoff;
- `429` не наблюдался, но темп и так сбит паузой `SEND_DELAY_SECONDS` при `prefetch=1` — см. §9;
- для разработки и тестов используется собственный mock-сервер «Сетки» ([#6](https://github.com/YanaKris/setka-bot-mass/issues/6)); после §7.2 его надо править под `GET /v1/search/accounts`, курсорную пагинацию и хост `api.setka.ru`.

`401` требует отдельного решения. Старая политика «401 = неверный токен, останавливаем кампанию» исходила из того, что это авария. При коротком TTL (§7.1) протухание токена посреди рассылки — не авария, а штатный ход событий, и «останавливать кампанию» означает «не доставить большую часть сообщений». Пока TTL не измерен ([#21](https://github.com/YanaKris/setka-bot-mass/issues/21)), политику по `401` считать нерешённой.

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
| `SETKA_API_BASE_URL` | `http://setka-mock:8001` (dev) / `https://api.setka.ru` (prod, см. §7.1) |
| `UPLOADS_DIR` | `/data/uploads` |
| `SEND_MAX_RETRIES` | `5` |
| `SEND_DELAY_SECONDS` | `1` (пауза между отправками, см. §9) |

## 9. Ограничения и безопасность

- `bearer_token` хранится в БД **в открытом виде**. Для внутреннего инструмента это принятое ограничение; в публичный контур приложение выносить нельзя. Токен никогда не пишется в логи и не возвращается в ответах API (в схемах ответа поле исключено).
- Rate limits «Сетки» неизвестны. `prefetch=1` управляет параллелизмом, но не темпом, поэтому между отправками есть пауза `SEND_DELAY_SECONDS` (по умолчанию 1 с). Аккаунт, рассылающий сотни личных сообщений с вложением без пауз, — ровно тот паттерн, за который прилетает блокировка; при появлении 429 паузу увеличить.
- **Контракт API «Сетки» подтверждён наполовину.** Реверс ([#1](https://github.com/YanaKris/setka-bot-mass/issues/1)) снял поиск и чтение чатов, но **не отправку сообщения** — её контракта нет вообще, добор в [#20](https://github.com/YanaKris/setka-bot-mass/issues/20). Продукт строится на внешнем API, которого у нас нет по контракту: он может измениться без предупреждения. Чем эта цена сбита — в [плане разработки](https://github.com/YanaKris/setka-bot-mass/wiki/Development-plan), §6.
- **Токен «Сетки», похоже, живёт минуты, а не часы** (§7.1). Если подтвердится ([#21](https://github.com/YanaKris/setka-bot-mass/issues/21)), модель «ввести токен один раз при создании рассылки» не работает: длинная рассылка упадёт с `401` посередине, и пауза `SEND_DELAY_SECONDS` только растянет её под удар.
- Запущенную рассылку можно остановить (`POST /campaigns/{id}/stop`), но **уже отправленные сообщения необратимы**. Поэтому перед массовым запуском есть предпросмотр получателей и тестовая отправка на одного человека.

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

Задачи с критериями приёмки — в [issues](https://github.com/YanaKris/setka-bot-mass/issues). **Порядок работ, режим менторства, сроки и принятые размены — на отдельной странице [«План разработки»](https://github.com/YanaKris/setka-bot-mass/wiki/Development-plan).**

Весь код пишет джун; лид ревьюит и менторит, но не берётся за клавиатуру. Колонка «волна» — ранг задачи в графе зависимостей, а не календарная неделя; внутри волны задачи идут последовательно. ⚠️ — метка [`mentoring`](https://github.com/YanaKris/setka-bot-mass/labels/mentoring): забрать разбор у ментора **до** начала работы.

| Issue | Задача | О чём | Волна |
|---|---|---|---|
| [#1](https://github.com/YanaKris/setka-bot-mass/issues/1) | Proxy sniffer api | реверс `api.setka.ru`: поиск снят, отправка — нет | закрыта частично ⚠️ |
| [#2](https://github.com/YanaKris/setka-bot-mass/issues/2) | Init project | инфраструктура качества: CI, авто-ревью, стандарты | сделано |
| [#17](https://github.com/YanaKris/setka-bot-mass/issues/17) | T0. Test harness spike | тестовая оснастка, разбор ям async / respx / alembic | 0 ⚠️ |
| [#6](https://github.com/YanaKris/setka-bot-mass/issues/6) | T4. Setka mock server | мок-сервер «Сетки» для dev и e2e | 0 ⚠️ |
| [#4](https://github.com/YanaKris/setka-bot-mass/issues/4) | T2. Docker Compose | окружение одной командой | 0 и 4 ⚠️ |
| [#3](https://github.com/YanaKris/setka-bot-mass/issues/3) | T1. Project skeleton | каркас проекта: структура пакетов, конфиг, Scalar UI | 1 |
| [#20](https://github.com/YanaKris/setka-bot-mass/issues/20) | Proxy sniffer api II | добор реверса: отправка, чат, тела ответов | до 2 ⚠️ |
| [#21](https://github.com/YanaKris/setka-bot-mass/issues/21) | Setka token TTL and 401 strategy | TTL токена и политика `401` | до 2 ⚠️ |
| [#7](https://github.com/YanaKris/setka-bot-mass/issues/7) | T5. Setka client: people search | поиск людей с пагинацией | 2 |
| [#8](https://github.com/YanaKris/setka-bot-mass/issues/8) | T6. Setka client: send message with PDF | отправка сообщения с вложением | 2 |
| [#13](https://github.com/YanaKris/setka-bot-mass/issues/13) | T11. Test send to a single user | `POST /test-send` — 🎯 первое демо | 3 |
| [#5](https://github.com/YanaKris/setka-bot-mass/issues/5) | T3. Database models and migrations | модели БД, Alembic, репозитории | 4 ⚠️ |
| [#9](https://github.com/YanaKris/setka-bot-mass/issues/9) | T7. Campaign creation endpoint | `POST /campaigns` | 5 |
| [#18](https://github.com/YanaKris/setka-bot-mass/issues/18) | T11b. record_to_sent_log flag | флаг тестовой отправки, после появления `sent_log` | 5 |
| [#10](https://github.com/YanaKris/setka-bot-mass/issues/10) | T8. Campaign start: recipient selection | отбор, дедупликация, лимит, предпросмотр | 6 |
| [#11](https://github.com/YanaKris/setka-bot-mass/issues/11) | T9. RabbitMQ publishing | публикация заданий в очередь | 7 ⚠️ |
| [#12](https://github.com/YanaKris/setka-bot-mass/issues/12) | T10. Worker consumer | worker: разбор очереди и отправка, троттлинг | 7 ⚠️ |
| [#19](https://github.com/YanaKris/setka-bot-mass/issues/19) | T13. Stop campaign | `POST /campaigns/{id}/stop` — остановить рассылку | 8 |
| [#22](https://github.com/YanaKris/setka-bot-mass/issues/22) | T1b. Scalar offline | раздавать ассеты `/docs` локально — в закрытом контуре CDN недоступен | 8 ⚠️ |
| [#14](https://github.com/YanaKris/setka-bot-mass/issues/14) | T12. Stats, retries and DLQ | наблюдаемость и устойчивость | 8 ⚠️ |
| [#15](https://github.com/YanaKris/setka-bot-mass/issues/15) | End-to-end acceptance check | сквозная проверка (definition of done) | 9 |
