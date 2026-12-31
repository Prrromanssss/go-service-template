# go-service-template

A skeleton for a Go service: hexagonal architecture with a touch of DDD.

It shows where code should live and which way dependencies point. The adapters are stubs, so copy the structure and fill in your own logic.

## Idea

Business logic sits in the middle and knows nothing about HTTP, Postgres or Telegram. Everything external plugs in through interfaces.

```mermaid
flowchart LR
    subgraph Primary adapters
        D["delivery<br/>http · grpc · redis · tg · cron"]
    end
    subgraph Core
        U[usecases] --> E[entity]
    end
    subgraph Secondary adapters
        I["infra<br/>postgres · clickhouse · redis · http · grpc"]
    end
    D -->|"delivery/usecase.go"| U
    U -->|"usecases/infra.go"| I
```

Arrows show the flow of calls. In code, `infra` satisfies interfaces that `usecases` declares, so the core never imports an adapter.

## Layout

```
app/
├── cmd/main.go            wiring: builds adapters and passes them to the use case
├── config/
├── internal/some_domain/  one folder per domain
│   ├── entity/            domain entities and their rules
│   ├── usecases/          application logic
│   │   ├── infra.go       ports for storage, cache and external services
│   │   └── models/        commands, queries and read models
│   ├── delivery/          incoming: http, grpc, redis consumer, telegram, cron
│   │   └── usecase.go     port the handlers depend on
│   └── infra/             outgoing: postgres, clickhouse, redis, http, grpc
└── pkg/                   shared code without business logic
```

## Rules

1. Interfaces are declared by the side that uses them.
2. Each delivery has its own models and does not leak them into the core.
3. An entity is created through its constructor, which is the place for validation.
4. A new domain is a new folder next to `some_domain`.
