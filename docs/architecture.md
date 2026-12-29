# Target architecture

This document describes the current repository layout and the intended first
runnable version of the starter. The repository has documentation, stack
choice notes, and local Compose infrastructure, but no application code yet.

## Current repository layout

```text
.
├── README.md
├── .env.example
├── .gitignore
├── compose.yaml
├── docs/
│   ├── architecture.md
│   ├── development.md
│   ├── skillset.md
│   └── decisions/
│       ├── 0001-initial-stack.md
│       └── 0002-ha-readiness-baseline.md
└── services/
    ├── backend/
    │   └── README.md
    └── web/
        └── README.md
```

The selected technologies and skill areas are summarized in
[skillset.md](skillset.md). There is no separate `infra/` directory; the root
Compose file configures the local PostgreSQL and RabbitMQ dependencies.

## Planned backend service layout

The API, message worker, and scheduler will be separate processes in one Go
module, sharing internal packages where appropriate:

```text
services/backend/
├── README.md
├── go.mod
├── Dockerfile
├── cmd/
│   ├── api/
│   ├── worker/
│   └── scheduler/
└── internal/
    ├── auth/
    ├── config/
    ├── database/
    ├── messaging/
    └── storage/
```

The root `compose.yaml` currently runs PostgreSQL and RabbitMQ for local
development. It will be extended with application services after their source
and Dockerfiles are added.

## Components

| Component | Responsibility |
| --- | --- |
| Web | Render the user interface with TanStack Start and call the backend API. |
| API | Expose application endpoints, enforce authorization, and coordinate persistence and other services. |
| Authentication | Use OIDC for sign-in; keep provider-specific configuration outside source code. |
| PostgreSQL | Store application data and durable state. |
| RabbitMQ | Carry asynchronous messages between producers and workers. |
| Worker | Consume messages and perform background work. |
| Scheduler | Trigger recurring jobs and enqueue work for the worker where appropriate. |
| Storage | Store files on the local filesystem initially, behind an interface that can later support object storage. |

## Main interactions

1. A user visits the web UI and signs in through an OIDC provider.
2. The web UI calls the API for application operations.
3. The API reads and writes application data in PostgreSQL.
4. The API or scheduler publishes asynchronous work to RabbitMQ.
5. The worker consumes messages and performs background processing.
6. Components that handle files use the storage interface rather than depending
   directly on the filesystem implementation.

The exact OIDC provider, session or token model, message format, and file access
policy still need to be chosen during implementation.

## Docker and local development

Docker Compose is intended to provide a consistent local environment for the
web app, Go processes, PostgreSQL, and RabbitMQ. Persistent data should use
named volumes. Secrets and developer-specific values belong in an untracked
`.env` file based on `.env.example`, not in source control.

Local Compose is a single-node development setup, not an HA deployment. The
production HA-readiness baseline—including stateless app replicas, multi-zone
stateful services, and recovery objectives—is recorded in
[0002-ha-readiness-baseline.md](decisions/0002-ha-readiness-baseline.md).
