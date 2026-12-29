# Development guide

## Status

The repository currently contains architecture and stack-choice documentation,
plus a Compose file for local PostgreSQL and RabbitMQ. The application code and
Dockerfiles have not been scaffolded yet.

## Local dependencies

From the repository root:

1. Install Docker with Compose support.
2. Copy `.env.example` to `.env` and fill in local configuration. Do not commit
   `.env` or real credentials.
3. Run `docker compose up -d` to start PostgreSQL and RabbitMQ.
4. Use `docker compose logs -f postgres` or `docker compose logs -f rabbitmq` to
   inspect a service.
5. Run `docker compose down` to stop the services. Named volumes preserve
   database and queue data between runs.

The local ports are PostgreSQL `5432`, RabbitMQ AMQP `5672`, and the RabbitMQ
management UI `15672`, all bound to localhost. The management UI is available
at `http://localhost:15672` using the credentials in `.env`.

The Compose file currently defines PostgreSQL and RabbitMQ only. Web, API,
worker, and scheduler containers can be added after their source and Dockerfiles
exist.

## Implementation conventions

- Keep the root Compose file as the simple entry point for local development.
- Keep each service's source and Docker build context under `services/`.
- Use upstream PostgreSQL and RabbitMQ images. Add custom configuration only
  when the application needs it, keeping the setup focused and easy to copy.
- Provide safe local defaults in `.env.example`; never include real secrets.
- Make database migrations explicit and versioned.
- Keep OIDC provider settings configurable so a fork can use its own provider.
- Store uploaded files through the storage interface. Use a local directory or
  mounted volume for development.
- Send asynchronous work through RabbitMQ and keep scheduled-job execution in
  the scheduler service.

## Before adding an alternative

Keep the initial stack as the one obvious path to run. Add another database,
queue, storage backend, or UI choice only when it has a documented configuration
and a tested way to run it; avoid making every combination part of the default
Compose stack.
