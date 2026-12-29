# app-blueprint

A forkable, Docker-based full-stack starter that can be configured and used as
the foundation for other projects.

## Initial stack

- Web: TanStack Start
- API and background processes: Go with Chi
- Authentication: OpenID Connect (OIDC)
- Database: PostgreSQL
- Messaging: RabbitMQ
- File storage: local filesystem initially, behind a storage interface
- Scheduled jobs: a separate Go scheduler service

The application services are planned; the root Compose file currently provides
PostgreSQL and RabbitMQ for local development. The goal is to keep the default
setup cohesive, runnable, and straightforward to adapt after forking.

Start the local infrastructure with:

```sh
cp .env.example .env
docker compose up -d
```

## Documentation

- [Skillset](docs/skillset.md)
- [Target architecture](docs/architecture.md)
- [Development guide](docs/development.md)
- [Initial stack decision](docs/decisions/0001-initial-stack.md)
- [HA readiness baseline](docs/decisions/0002-ha-readiness-baseline.md)
