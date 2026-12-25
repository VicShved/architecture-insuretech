# Task5. Проектирование GraphQL API

Схема: [schema.graphql](schema.graphql).

## Анализ существующего REST API

Swagger-контракт `client-info` содержит три операции чтения:

| REST-операция | Назначение | Сущность |
|---|---|---|
| `GET /v1/clients/{id}` | Получить информацию о клиенте по ID | `Client` |
| `GET /v1/clients/{id}/documents` | Список документов клиента | `Document` |
| `GET /v1/clients/{id}/relatives` | Информация о родственниках клиента | `Relative` |

Ключевые сущности и их поля:

- `Client`: `id`, `name`, `age`;
- `Document`: `id`, `type`, `number`, `issueDate`, `expiryDate`;
- `Relative`: `id`, `relationType`, `name`, `age`.

## Решение

GraphQL-схема сохраняет все три операции в `Query` (`client`, `documents`,
`relatives`), но дополнительно даёт вложенные поля `Client.documents` и
`Client.relatives`. За счёт этого все данные для сценария можно получить
одним запросом и только в нужном объёме — без обращения к отдельным
ресурсам и без передачи лишних атрибутов карточки клиента.

### Пример: все данные клиента одним запросом

```graphql
query ClientCard($id: ID!) {
  client(id: $id) {
    id
    name
    age
    documents {
      id
      type
      number
      issueDate
      expiryDate
    }
    relatives {
      id
      relationType
      name
      age
    }
  }
}
```

### Пример: только контакты и родственники

```graphql
query ClientRelatives($id: ID!) {
  client(id: $id) {
    id
    name
    relatives {
      name
      relationType
    }
  }
}
```

### Пример: прямой эквивалент REST-операций

```graphql
query ClientDocuments($id: ID!) {
  documents(clientId: $id) {
    id
    type
    number
  }
}

query ClientRelatives($id: ID!) {
  relatives(clientId: $id) {
    id
    relationType
    name
    age
  }
}
```

## Оптимизация взаимодействия

- **Один запрос вместо нескольких.** Документы и родственники запрашиваются
  вместе с клиентом, что кратно снижает RPS `client-info`.
- **Гибкость выборки полей.** Потребитель (веб-приложение, `core-app`)
  запрашивает только нужные поля, не перегружая канал оставшимися
  атрибутами большой карточки клиента.
- **N+1 на стороне сервера.** Вложенные поля `documents` и `relatives`
  резолвятся батчингом (DataLoader) в рамках одного запроса к БД, поэтому
  схема не создаёт N+1-нагрузку на PostgreSQL.
- **Совместимость.** Поля описаны без жёсткой обязательности (`String`,
  `Int`, `Date`), кроме идентификаторов, чтобы не ломать схему при
  отсутствующих данных.
