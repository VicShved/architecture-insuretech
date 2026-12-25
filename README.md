# Итоговая работа спринта 8 курса "Архитектура ПО"

Репозиторий содержит решения пяти заданий по архитектуре приложения InsureTech. Каждое задание расположено в отдельной директории `TaskN`.

## Содержание

- [Task1 — Проектирование технологической архитектуры](#task1--проектирование-технологической-архитектуры)
- [Task2 — Динамическое масштабирование контейнеров](#task2--динамическое-масштабирование-контейнеров)
- [Task3 — Переход на Event-Driven архитектуру](#task3--переход-на-event-driven-архитектуру)
- [Task4 — Проектирование продажи ОСАГО](#task4--проектирование-продажи-осаго)
- [Task5 — Проектирование GraphQL API](#task5--проектирование-graphql-api)

---

## Task1 — Проектирование технологической архитектуры

Артефакты:

- [Схема технологической архитектуры to-be (draw.io)](<Task1/InureTech_технологическая архитектура_to-be.drawio>)
- [Описание решения](Task1/README.md)

Ключевые решения: Active-Active в трёх зонах доступности, горизонтальное масштабирование (HPA/VPA/Cluster Autoscaler), GSLB + CDN, PostgreSQL + Patroni + etcd, резервное копирование pgBackRest/WAL-G, шардирование не применяется.

## Task2 — Динамическое масштабирование контейнеров

Артефакты:

- [Deployment](Task2/deployment.yaml)
- [Service](Task2/service.yaml)
- [Horizontal Pod Autoscaler](Task2/hpa.yaml)
- [Locustfile](Task2/locustfile.py)
- [Скриншоты и результаты нагрузки](Task2/screenshots.md)
- [Описание решения](Task2/README.md)

Результат: HPA увеличил количество реплик тестового приложения с 1 до 4 при росте утилизации памяти выше целевых 80%.

## Task3 — Переход на Event-Driven архитектуру

Артефакты:

- [Проблемы и риски](Task3/Проблемы_и_риски.md)
- [Диаграмма контейнеров as-is (draw.io)](Task3/InsureTech_C4_container_as_is.drawio)
- [Диаграмма контейнеров to-be (draw.io)](Task3/InsureTech_C4_container_diagram_to_be.drawio)
- [Описание решения](Task3/README.md)

Ключевые решения: переход синхронных REST-взаимодействий (core-app/ins-comp-settlement ↔ ins-product-aggregator) на Event Streaming через Kafka, паттерн Transactional Outbox для надёжной публикации событий.

## Task4 — Проектирование продажи ОСАГО

Артефакты:

- [Схема C4 с результатами задания (draw.io)](Task4/InsureTech_C4_OSAGO_to_be.drawio)
- [Описание решения](Task4/README.md)

Ключевые решения: отдельный сервис `osago-aggregator` со своим хранилищем и Transactional Outbox, асинхронная интеграция core-app ↔ osago-aggregator через Kafka, гибрид REST + SSE для веб-приложения, паттерны Timeout/Retry/Circuit Breaker/Bulkhead/Rate Limiting.

## Task5 — Проектирование GraphQL API

Артефакты:

- [Схема GraphQL](Task5/schema.graphql)
- [Описание решения](Task5/README.md)

Ключевые решения: перевод REST API сервиса `client-info` на GraphQL, сущности `Client`, `Document`, `Relative`, запросы `client`, `documents`, `relatives` и вложенные поля, оптимизация RPS за счёт гибкого выбора полей и батчинга (DataLoader).