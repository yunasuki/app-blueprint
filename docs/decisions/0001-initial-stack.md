# 0001: Initial application stack

- Status: Accepted for the first runnable version
- Date: 2026-12-29

## Context

The repository is intended to be a forkable starter that demonstrates a
cohesive application architecture and can be adapted into other projects. It
needs a web UI, API, persistent data, asynchronous messaging, authentication,
file storage, and scheduled work.

## Decision

Use the following initial stack:

- TanStack Start for the web application, using Vite.
- Go with Chi for the API and backend processes.
- OIDC for authentication.
- PostgreSQL for relational data.
- RabbitMQ for asynchronous messaging.
- A separate Go scheduler service for recurring jobs.
- Local filesystem storage first, behind an interface that permits a later
  object-storage implementation.
- Docker Compose as the local entry point for running the stack.

## Consequences

- The first implementation can be developed and run as one cohesive project.
- The API, worker, and scheduler can share Go packages while remaining separate
  processes.
- OIDC provider selection and session or token handling remain implementation
  decisions; credentials must be supplied through local configuration.
- Local filesystem storage is convenient for development, but deployments that
  need durable or shared files will require an appropriate storage backend.
- Alternate technology choices should be added as explicit options without
  making the default stack harder to run.
