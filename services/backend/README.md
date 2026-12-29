# Backend services

This directory is planned as one Go module containing the API, RabbitMQ worker,
and scheduled-job process. The processes will be built from the same module and
can share internal packages; they will run independently in Docker Compose.

## Components

- **API (`cmd/api`)**: Go with Chi; expose application endpoints, enforce
  authorization, and coordinate PostgreSQL, messaging, and file storage.
- **Worker (`cmd/worker`)**: consume RabbitMQ messages and perform asynchronous
  work. Handlers should be safe to retry and idempotent.
- **Scheduler (`cmd/scheduler`)**: trigger recurring jobs and publish work to
  RabbitMQ. Production replicas must coordinate so each scheduled occurrence
  is not run more than once.

## Shared packages

The planned `internal/` packages will keep cross-cutting implementation details
in one place:

- `auth/`: OIDC integration and authorization helpers.
- `config/`: configuration loaded from environment variables.
- `database/`: PostgreSQL access and migrations.
- `messaging/`: RabbitMQ connections, publishing, and consumption.
- `storage/`: file-storage interface and the initial local-filesystem
  implementation.

## Development and deployment

The root Compose configuration will run the API, worker, scheduler, PostgreSQL,
and RabbitMQ for local development. Production deployment should follow the
[HA readiness baseline](../../docs/decisions/0002-ha-readiness-baseline.md).

This service is not scaffolded yet; this README records its intended
responsibilities and boundaries.
