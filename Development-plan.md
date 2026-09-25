# План разработки

Эта страница отвечает на один вопрос: **в каком порядке и кто делает задачи проекта, если основной разработчик — джун, для которого это первый коммерческий проект.**

Что именно делать в каждой задаче — в [issues](https://github.com/YanaKris/setka-bot-mass/issues), там же критерии приёмки. Как писать код — в [CLAUDE.md](https://github.com/YanaKris/setka-bot-mass/blob/master/CLAUDE.md). Что за продукт — на [главной](https://github.com/YanaKris/setka-bot-mass/wiki).

## 1. Кто что делает

**Весь код пишет джун.** Лид не берётся за клавиатуру ни в одной задаче — он ревьюит каждый PR, отвечает на вопросы, разбирает незнакомые куски на словах и не даёт закопаться.

Из этого следует главное ограничение плана: **риск по незнакомым технологиям нечем погасить, кроме времени.** Обычно инфраструктурные задачи отдают тому, кто их уже делал; здесь такой возможности нет. Поэтому задачи размечены не по исполнителю, а по уровню риска — метка [`mentoring`](https://github.com/YanaKris/setka-bot-mass/labels/mentoring) означает «до начала работы забрать у ментора разбор, а не идти в документацию с нуля».

| | Обычные задачи | Задачи с меткой `mentoring` |
|---|---|---|
| Что | клиент, сервисы, роуты, бизнес-правила | compose, мок, publisher, consumer, retry/DLQ, alembic |
| Тесты | unit на фейках, `respx` | integration против живых postgres и RabbitMQ |
| Риск | предсказуемый | ямы, которые плохо гуглятся |
| Режим | джун сам, ревью по PR | разбор до начала, таймбокс, эскалация через 2 часа |
| Задачи | [#3](https://github.com/YanaKris/setka-bot-mass/issues/3) [#7](https://github.com/YanaKris/setka-bot-mass/issues/7) [#8](https://github.com/YanaKris/setka-bot-mass/issues/8) [#9](https://github.com/YanaKris/setka-bot-mass/issues/9) [#10](https://github.com/YanaKris/setka-bot-mass/issues/10) [#13](https://github.com/YanaKris/setka-bot-mass/issues/13) [#18](https://github.com/YanaKris/setka-bot-mass/issues/18) [#19](https://github.com/YanaKris/setka-bot-mass/issues/19) | [#4](https://github.com/YanaKris/setka-bot-mass/issues/4) [#5](https://github.com/YanaKris/setka-bot-mass/issues/5) [#6](https://github.com/YanaKris/setka-bot-mass/issues/6) [#11](https://github.com/YanaKris/setka-bot-mass/issues/11) [#12](https://github.com/YanaKris/setka-bot-mass/issues/12) [#14](https://github.com/YanaKris/setka-bot-mass/issues/14) [#17](https://github.com/YanaKris/setka-bot-mass/issues/17) [#20](https://github.com/YanaKris/setka-bot-mass/issues/20) [#21](https://github.com/YanaKris/setka-bot-mass/issues/21) [#22](https://github.com/YanaKris/setka-bot-mass/issues/22) |

Задачи внутри волны идут **последовательно** — исполнитель один. Волна означает только ранг в графе зависимостей, а не то, что что-то делается параллельно.

## 2. Волны

Волна — ранг задачи в графе зависимостей, а не календарная неделя. Внутри волны задачи идут параллельно.

| Волна | Задачи | Что появляется |
|---|---|---|
| **0** | [#17](https://github.com/YanaKris/setka-bot-mass/issues/17) спайк оснастки, [#6](https://github.com/YanaKris/setka-bot-mass/issues/6) мок «Сетки», [#4](https://github.com/YanaKris/setka-bot-mass/issues/4) минимальный compose (`api`+`mock`) | рабочий `make test` и живой мок |
| **1** | [#3](https://github.com/YanaKris/setka-bot-mass/issues/3) каркас | `/health`, Scalar `/docs`, конфиг из env |
| **2** | [#20](https://github.com/YanaKris/setka-bot-mass/issues/20) добор реверса и [#21](https://github.com/YanaKris/setka-bot-mass/issues/21) TTL токена → [#7](https://github.com/YanaKris/setka-bot-mass/issues/7) → [#8](https://github.com/YanaKris/setka-bot-mass/issues/8) клиент «Сетки» | контракт отправки, поиск людей, отправка с PDF |
| **3** | [#13](https://github.com/YanaKris/setka-bot-mass/issues/13) `POST /test-send` | 🎯 **ДЕМО: сообщение ушло через наш API** |
| **4** | [#5](https://github.com/YanaKris/setka-bot-mass/issues/5) БД и репозитории, [#4](https://github.com/YanaKris/setka-bot-mass/issues/4) полный compose | схема, три репозитория |
| **5** | [#9](https://github.com/YanaKris/setka-bot-mass/issues/9) создание кампании, [#18](https://github.com/YanaKris/setka-bot-mass/issues/18) флаг `record_to_sent_log` | `POST /campaigns` |
| **6** | [#10](https://github.com/YanaKris/setka-bot-mass/issues/10) отбор, дедуп, предпросмотр | `preview` и `start` |
| **7** | [#11](https://github.com/YanaKris/setka-bot-mass/issues/11) publisher, [#12](https://github.com/YanaKris/setka-bot-mass/issues/12) worker | рассылка работает целиком |
| **8** | [#19](https://github.com/YanaKris/setka-bot-mass/issues/19) стоп кампании, [#14](https://github.com/YanaKris/setka-bot-mass/issues/14) статистика, retry, DLQ, [#22](https://github.com/YanaKris/setka-bot-mass/issues/22) Scalar без CDN | прод-готовность |
| **9** | [#15](https://github.com/YanaKris/setka-bot-mass/issues/15) сквозная приёмка | definition of done |

**Контрольная точка — конец волны 3.** Демо + ретро + честный ответ на вопрос, тянет ли джун темп. Если нет, волны 4–9 пересобираются, а не продавливаются.

> ⚠️ **Демо волны 3 сейчас заблокировано не темпом, а неизвестным контрактом.** Реверс ([#1](https://github.com/YanaKris/setka-bot-mass/issues/1)) снял поиск, но не отправку сообщения — см. [§7.4 главной](https://github.com/YanaKris/setka-bot-mass/wiki#74-отправка-сообщения-с-pdf--не-разведана). Пока [#20](https://github.com/YanaKris/setka-bot-mass/issues/20) не закрыт, «сообщение ушло через наш API» можно показать только против мока, то есть против собственной гипотезы. Это меняет смысл контрольной точки: она перестаёт отвечать на вопрос «работает ли продукт» и отвечает только на «тянет ли джун темп».

## 3. Почему walking skeleton, а не по слоям

Напрашивающийся порядок — каркас, докер, БД, мок, клиент, кампании — откладывает первый работающий сценарий на самый конец. У этого две цены, и обе платит команда, а не архитектура:

- у джуна месяц нет обратной связи: не на что посмотреть, не с чем сверить своё представление о продукте;
- у лида месяц нет сигнала о способностях джуна — а это ровно тот сигнал, ради которого стоит начинать.

Поэтому первые четыре волны собирают **тончайший сквозной срез**: HTTP внутрь → клиент → «Сетка» → `message_id` в ответе. Без БД, без очереди, без дедупликации. Это `POST /test-send` ([#13](https://github.com/YanaKris/setka-bot-mass/issues/13)), и в исходной декомпозиции он стоял тринадцатым.

Всё, что идёт после волны 3, — это масштаб и бухгалтерия: сохранить, отобрать, поставить в очередь, посчитать, не отправить дважды.

Два следствия, которые пришлось развести явно:
- зависимость [#13](https://github.com/YanaKris/setka-bot-mass/issues/13) → [#9](https://github.com/YanaKris/setka-bot-mass/issues/9) **инвертирована**: валидация PDF рождается в `/test-send`, а создание кампании её переиспользует;
- флаг `record_to_sent_log` **вынесен** в отдельную задачу [#18](https://github.com/YanaKris/setka-bot-mass/issues/18) на волну 5 — ему нужна таблица `sent_log`, и без разделения демо ждало бы базу.

## 4. Правила для джуна

1. **Сырой JSON от «Сетки» не покидает `clients/`.** Наружу — только `Person`, `SentMessage` и доменные исключения. Контракт «Сетки» временный (см. §6), и переделка должна стоить один слой, а не весь проект.
2. **Застрял больше двух часов на инструментах — пиши.** Не на логике — на инструментах: alembic, event loop, докер, брокер. Это не слабость, это экономика: вдвоём такое чинится за двадцать минут. Авто-ревью в CI не умеет замечать застрявшего.
3. **Не твои решения:** схема БД, новые зависимости, контракт «Сетки», пороги покрытия, способ реализации стопа. Предлагать — обязательно, менять молча — нет.

Плюс всё из [CLAUDE.md](https://github.com/YanaKris/setka-bot-mass/blob/master/CLAUDE.md): TDD без исключений, одна задача = одна ветка = один PR, ветка `<номер issue>-slug`, в теле PR `Closes #N`.

## 5. Сроки

Грубая оценка для человека, у которого это первый коммерческий проект, — с ревью, вопросами и переделками. Один исполнитель, параллелизма нет:

| | Оценка |
|---|---|
| Волны 0–3 (до демо) | **5–6 недель** |
| Волны 4–9 | **10–13 недель** |
| Итого до [#15](https://github.com/YanaKris/setka-bot-mass/issues/15) | **4–5 месяцев** |

Разница между чистым временем и календарём уходит в ревью, обсуждения и вторые подходы. Закладывать надо календарь.

**Если срок жёстче — вот что реально влезает.** Две недели — это волны 0–3 и ничего больше: отправка одного сообщения с PDF одному человеку через наш API, против мока. Ни БД, ни кампаний, ни дедупликации, ни очереди. Массовой рассылки, то есть собственно продукта, за две недели не будет.

Что резать, если срок поджимает, в порядке очереди:

1. [#14](https://github.com/YanaKris/setka-bot-mass/issues/14) — retry и DLQ. Рассылка работает и без них, просто упавшие отправки не переотправляются сами.
2. **Очередь целиком.** RabbitMQ, отдельный worker, publisher confirms — это инфраструктура для системы, которая шлёт миллионы сообщений. Здесь внутренний инструмент, один пользователь, сотни сообщений. Рассылка живёт в фоновой задаче того же процесса: статусы в БД, идемпотентность через тот же `sent_log`, ретраи — цикл с backoff. Дедупликация, лимит, стоп и предпросмотр сохраняются полностью. Убирает [#11](https://github.com/YanaKris/setka-bot-mass/issues/11), почти всё [#14](https://github.com/YanaKris/setka-bot-mass/issues/14), половину [#12](https://github.com/YanaKris/setka-bot-mass/issues/12) и все интеграционные тесты против брокера — то есть верхнюю половину сложности проекта. Цена: несколько worker'ов не поднять, после рестарта процесса рассылку надо продолжать вручную.

TDD и пороги покрытия не режем — на них держится всё остальное, и режут их обычно первыми именно потому, что последствия видны не сразу.

## 6. Что решено осознанно

Три размена, которые приняты с открытыми глазами. Записаны, чтобы через месяц никто не считал их случайностью.

**Реверс API «Сетки» отложен.** Строим на моке. Значит §7 главной страницы — гипотеза, и на ней стоят [#6](https://github.com/YanaKris/setka-bot-mass/issues/6), [#7](https://github.com/YanaKris/setka-bot-mass/issues/7), [#8](https://github.com/YanaKris/setka-bot-mass/issues/8), [#12](https://github.com/YanaKris/setka-bot-mass/issues/12) — четыре задачи из четырнадцати. Цена сбита тремя вещами: правило про `clients/` (§4.1), контрактные тесты в [#7](https://github.com/YanaKris/setka-bot-mass/issues/7) и список заведомо угаданных мест в `mock_setka/README.md`. Подробности и порядок действий после реверса — в [#1](https://github.com/YanaKris/setka-bot-mass/issues/1).

**`sent_log.external_user_id` — первичный ключ.** Означает «этому человеку больше никогда, ни в какой кампании, ни с каким содержимым». Для рассылки резюме это, вероятно, правильно, но это дверь в одну сторону: отправить тем же людям другой PDF потом будет нельзя без миграции. **Решение подтверждается комментарием в [#5](https://github.com/YanaKris/setka-bot-mass/issues/5) до начала задачи** — молча бетонировать нельзя.

**Стоп сделан через статус, а не через чистку очереди.** `POST /campaigns/{id}/stop` переводит кампанию в `stopped`, worker сверяет статус перед каждой отправкой, оставшиеся задания протекают вхолостую. Так нет гонок с уже забранными сообщениями, не нужен management API из кода, и всё тестируется на фейках. Детали — в [#19](https://github.com/YanaKris/setka-bot-mass/issues/19).

## 7. Что добавлено к исходной постановке

Три вещи, которых в первой декомпозиции не было. Все три — про «а если ошиблись», и все три дешёвые:

- **Стоп кампании** ([#19](https://github.com/YanaKris/setka-bot-mass/issues/19)) — сейчас запущенную рассылку нечем отменить, кроме как руками убивать worker. Для инструмента, который необратимо шлёт сообщения живым людям, это не удобство.
- **Предпросмотр получателей** (внутри [#10](https://github.com/YanaKris/setka-bot-mass/issues/10)) — увидеть, **кому** уйдёт, до того как уйдёт. Это `start` минус публикация, то есть почти бесплатно.
- **Троттлинг** (внутри [#12](https://github.com/YanaKris/setka-bot-mass/issues/12)) — `SEND_DELAY_SECONDS` между отправками. `prefetch=1` управляет параллелизмом, но не темпом, а rate limits «Сетки» неизвестны.

## 8. Что сознательно не делаем

- Фронтенд — управление через Scalar `/docs`, этого достаточно для внутреннего инструмента.
- Несколько worker-ов параллельно — архитектура позволяет, но до появления реальных объёмов не нужно.
- Шифрование `bearer_token` в БД — принятое ограничение, см. §9 главной страницы. В публичный контур приложение выносить нельзя.
- Планировщик и отложенный запуск рассылок.
