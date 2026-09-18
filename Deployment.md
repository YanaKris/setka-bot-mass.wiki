# setka-bot-mass — развёртывание

Две схемы одной топологии: что поднимается локально командой `docker compose up` и как тот же набор сервисов живёт в боевом контуре. Состав, порты и образы согласованы с [§3 Архитектура](https://github.com/YanaKris/setka-bot-mass/wiki#3-архитектура) и [§8 Стек и структура](https://github.com/YanaKris/setka-bot-mass/wiki#8-стек-и-структура).

В обеих схемах worker — **узкое место**: он один (`x1`), берёт из очереди по одному заданию за раз (`prefetch=1`) и держит паузу `SEND_DELAY_SECONDS` между отправками. Rate limits «Сетки» неизвестны, а аккаунт, рассылающий сотни личных сообщений с вложением без пауз, — ровно тот паттерн, за который прилетает блокировка. Одна отправка за раз здесь осознанное ограничение, а не недоделка; см. [§9 Ограничения и безопасность](https://github.com/YanaKris/setka-bot-mass/wiki#9-ограничения-и-безопасность).

## 1. dev — что поднимает `docker compose up`

> **Целевая топология.** На момент составления схемы не существует ни `Dockerfile`, ни `docker-compose.yml` — задачи [#3](https://github.com/YanaKris/setka-bot-mass/issues/3), [#4](https://github.com/YanaKris/setka-bot-mass/issues/4) и [#6](https://github.com/YanaKris/setka-bot-mass/issues/6) открыты. Состав, порты и образы взяты из §3/§8 вики и критериев приёмки #4 и #6.

```mermaid
flowchart LR
  subgraph host["хост-машина"]
    browser["Браузер<br/>scalar ui · /docs"]
  end
  subgraph compose["docker compose"]
    api["api<br/>setka-sender · py3.12<br/>:8000 · vol uploads"]
    rabbit["rabbitmq<br/>rabbitmq:3-mgmt<br/>:5672 · :15672"]
    worker["worker ×1<br/>setka-sender · py3.12<br/>prefetch=1 · uploads"]
    pg[("postgres<br/>postgres:16<br/>:5432 · vol pgdata")]
    mock["setka-mock<br/>mock_setka · py3.12<br/>:8001 · dev only"]
  end
  browser -->|"HTTP :8000"| api
  api -->|"AMQP :5672"| rabbit
  rabbit -->|"prefetch=1"| worker
  api -->|"TCP :5432"| pg
  worker -->|"TCP :5432"| pg
  api -->|"HTTP :8001"| mock
  worker -->|"HTTP :8001"| mock
```

Сервисы:

| Сервис | Роль | Образ | Порты и состояние |
|---|---|---|---|
| `api` | REST API + Scalar UI | `setka-sender` (py3.12) | `:8000`, том `uploads` |
| `rabbitmq` | брокер | `rabbitmq:3-mgmt` | `:5672`, панель `:15672` |
| `worker` | консьюмер, ×1 | `setka-sender` (py3.12) | `prefetch=1`, том `uploads` |
| `postgres` | БД | `postgres:16` | `:5432`, том `pgdata` |
| `setka-mock` | подменный API «Сетки» | `mock_setka` (py3.12) | `:8001`, **только dev** |

Связи:

| Откуда | Куда | Протокол | Зачем |
|---|---|---|---|
| браузер | `api` | HTTP `:8000` | оператор работает с хост-машины, пересекает границу зоны |
| `api` | `rabbitmq` | AMQP `:5672` | публикация заданий |
| `rabbitmq` | `worker` | `prefetch=1` | потребление по одному заданию |
| `api` | `postgres` | TCP `:5432` | кампании, получатели, журнал |
| `worker` | `postgres` | TCP `:5432` | запись результата отправки |
| `api` | `setka-mock` | HTTP `:8001` | поиск людей и тестовая отправка |
| `worker` | `setka-mock` | HTTP `:8001` | собственно отправка сообщений |

## 2. prod — боевой контур

> **Схема частично гипотетическая.** Хост и порт подтверждены реверсом ([#1](https://github.com/YanaKris/setka-bot-mass/issues/1)): `api.setka.ru`, HTTPS `:443`. А вот контракт отправки сообщения не снят — см. [§7.4 вики](https://github.com/YanaKris/setka-bot-mass/wiki#74-отправка-сообщения-с-pdf--не-разведана) и [#20](https://github.com/YanaKris/setka-bot-mass/issues/20). Лимиты и коды ошибок тоже неизвестны.

```mermaid
flowchart LR
  subgraph intranet["внутренняя сеть"]
    operator["Оператор<br/>scalar ui · /docs"]
  end
  subgraph closed["закрытый контур"]
    api["api<br/>setka-sender · py3.12<br/>:8000 · vol uploads"]
    rabbit["rabbitmq<br/>rabbitmq:3-mgmt<br/>tasks · retry · dlq"]
    worker["worker ×1<br/>setka-sender · py3.12<br/>prefetch=1 · uploads"]
    pg[("postgres<br/>postgres:16<br/>:5432 · vol pgdata")]
  end
  subgraph internet["интернет"]
    setka["API «Сетки»<br/>api.setka.ru · tls<br/>:443 · лимиты ?"]
  end
  operator -->|"HTTP :8000"| api
  api -->|"AMQP :5672"| rabbit
  rabbit -->|"prefetch=1"| worker
  api -->|"TCP :5432"| pg
  worker -->|"TCP :5432"| pg
  api -->|"HTTPS :443"| setka
  worker -->|"HTTPS :443"| setka
```

Отличия от dev:

- **`setka-mock` нет** — вместо него реальный `api.setka.ru` по HTTPS `:443` с неизвестными лимитами;
- **публичного доступа нет**: `api`, `rabbitmq`, `worker` и `postgres` живут в закрытом контуре, оператор заходит из внутренней сети;
- **наружу уходят только исходящие вызовы** — от `api` при поиске людей и тестовой отправке и от `worker` при массовой рассылке; входящих соединений из интернета в контур нет;
- у брокера появляются `retry`-очередь и `dlq` (задача [#14](https://github.com/YanaKris/setka-bot-mass/issues/14)).

**Почему контур закрытый:** `bearer_token` пользователя хранится в `postgres` открытым текстом — это принятое ограничение внутреннего инструмента, и именно оно запрещает выносить приложение в публичный контур. Подробнее — [§9 Ограничения и безопасность](https://github.com/YanaKris/setka-bot-mass/wiki#9-ограничения-и-безопасность).
