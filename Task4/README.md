# Task4. Проектирование продажи ОСАГО

Схема: [InsureTech_C4_OSAGO_to_be.drawio](InsureTech_C4_OSAGO_to_be.drawio) .

## 1. Требуется ли `osago-aggregator` своё хранилище данных?

Да. `osago-aggregator-db` (PostgreSQL) хранит состояние заявок и опросов по каждой СК и таблицу `outbox` для надёжной публикации событий через Transactional Outbox → Debezium → Kafka.

## 2. Какой API `osago-aggregator` предоставляет `core-app`?

Синхронного REST API нет — взаимодействие идёт через Kafka-топики:

- читает `osago-application-submitted` (ключ = ИД заявки "applicationId");
- публикует `osago-offer-received` (по одному событию на СК, сразу после ответа) и `osago-offers-completed` (все СК ответили или прошло 60 с).

Со страховыми компаниями `osago-aggregator` общается по REST: `POST /applications`, `GET /offers`. Штатный опрос предложений идёт по расписанию с jitter и адаптацией к времени ответа СК (чаще к дедлайну), последний опрос — перед 60 с; backoff применяется только при ошибках.

## 3. Средство интеграции `core-app` ↔ `osago-aggregator`

Асинхронно через Kafka (EDA, публикация-подписка). Это позволяет не держать соединения до 60 с и выдерживать до 2500 одновременных заявок. Используются партиционирование по `applicationId`.

## 4. API для веб-приложения в `core-app`

Остальная функциональность ОСАГО (создание заявки, хранение и выбор предложений, оформление) остаётся в `core-app`.

- **REST:** `POST /v1/osago/applications` → `202 {applicationId}`; `GET /v1/osago/applications/{id}` — статус и уже полученные предложения; выбор предложения и оформление — через REST.
- **SSE:** `GET /v1/osago/applications/{id}/offers/stream` (`text/event-stream`) — событие `offer` отправляется сразу после ответа очередной СК, `completed` — когда ответили все или прошло 60 с.
- **Доставка событий в SSE:** одна общая consumer group `core-app` читает `osago-offer-received` один раз, сохраняет предложение в `core-db` идемпотентно (`application_id + insurer_id`) и публикует в Redis Pub/Sub на канал `sse:application:{applicationId}`. Подписан только под с активным SSE; дубли отсекаются по `eventId`; при пропуске — снапшот по REST и `Last-Event-ID`.

## 5. Средство интеграции веб-приложение ↔ `core-app`

Гибрид: REST (Client Pull) для команд и снапшота + SSE (Server Push) для потока предложений. SSE показан на схеме отдельными стрелками через `api-gateway`: `core-app → api-gateway → web-app`.

## 6. Паттерны отказоустойчивости

- **Timeout** — на каждый вызов к СК (connect/read 2–5 с) и общий дедлайн заявки 60 с; SSE 65 с.
- **Retry** — только при ошибках (5xx/таймаут).
- **Polling** — `GET /offers` по расписанию с jitter и адаптацией к статистике времени ответа СК (чаще к дедлайну 60 с); backoff для штатного опроса не используется.
- **Circuit Breaker** — отдельно на каждую СК, чтобы медленная или недоступная СК не блокировала остальные.
- **Bulkhead** — отдельные пулы соединений/тредов и лимиты на каждую СК.
- **Rate Limiting** — на API Gateway (`limit_req`: 20 RPS на партнёра) и token bucket на каждую СК в `osago-aggregator`.
- На Kafka-стыке `core-app` ↔ `osago-aggregator` Circuit Breaker/Retry не нужны: достаточно идемпотентности consumer.

На схеме применённые паттерны отмечены иконками.

## 7. Работа при нескольких экземплярах и геораспределении

Согласовано с Task1: Active-Active в трёх зонах доступности, в каждой зоне — свой кластер Kubernetes с полным набором сервисов, GSLB направляет трафик в ближайшую здоровую зону, PostgreSQL+Patroni — master + sync/async реплики. Контейнеры Task4 разворачиваются в каждой зоне; решение не зависит от конкретного пода или зоны:

- **Kafka** — единый логический кластер, растянутый на зоны (RF=3, `min.insync.replicas=2`), чтобы события были доступны подам во всех зонах.
- **`osago-aggregator`** — stateless-поды в Kafka consumer group в каждой зоне; состояние, расписание опросов (`next_poll_at` + jitter) и дедлайн 60 с хранятся в `osago-aggregator-db` (HA PostgreSQL+Patroni, доступ через HAProxy/Patroni к текущему master). `lease` / `SKIP LOCKED` гарантирует, что опрос ведёт один под; после отказа пода или зоны его продолжит любой другой.
- **Rate Limiter (token bucket) на каждую СК** — единый распределённый на все реплики и зоны. Состояние bucket хранится не в памяти пода, а в общем хранилище (Redis с HA/Lua или в БД с атомарным `acquire`). Иначе N подов × M зон превысят квоту СК в N×M раз. При недоступности хранилища лимитер работает консервативно: запросы к СК вслепую не отправляются, опрос откладывается до восстановления или дедлайна.
- **Bulkhead на СК** — локальный семафор/пул соединений на каждом поде защищает ресурсы пода; при необходимости добавляется общий распределённый лимит конкурентных вызовов на СК. Локальный Bulkhead не умножает RPS-квоту СК, потому что исходящий поток дополнительно ограничен общим token bucket.
- **Redis Pub/Sub (SSE fan-out)** — общий HA Redis (Sentinel/Cluster) на все зоны; `offer`/`completed` публикуется в канал `sse:application:{applicationId}` после commit в `core-db`; подписан только под с активным SSE. Доставка at-most-once; пропуск восстанавливается снапшотом из `core-db` и `Last-Event-ID`.
- **`core-app`** — одна общая consumer group читает `osago-offer-received` один раз: идемпотентно пишет в `core-db` (unique `application_id + insurer_id`) и публикует в Redis Pub/Sub; SSE-соединения распределены по подам всех зон без broadcast-чтения Kafka. Запись идёт в текущего master PostgreSQL+Patroni; при реконнекте: `SUBSCRIBE` → снапшот по REST → SSE с `Last-Event-ID`.
- **Отказ зоны или пода** — GSLB исключает зону из балансировки; клиент переподключается в другую зону, получает снапшот по REST с актуального master/sync-реплики и продолжает SSE с `Last-Event-ID`. Sticky sessions не обязательны.
