# Skillset

This starter demonstrates a practical full-stack application stack. The choices
below describe the initial direction, not a claim that the services have already
been implemented.

## Web

- **React with TanStack Start** for the application framework.
- **Vite** as the build tool used by TanStack Start.
- **TanStack Router** for type-safe routing, integrated with Start.
- **Tailwind CSS** for styling and design tokens.
- **shadcn/ui with Radix UI primitives** for accessible, customizable UI
  components.
- **Lucide** for icons.
- **TanStack Query** for client-side API caching and server-state management.
- **TanStack Form with Zod** for form state and validation.

## Backend

- **Go with Chi** for the HTTP API.
- **OpenID Connect (OIDC)** for authentication.
- **PostgreSQL** for relational data and durable application state.
- **RabbitMQ** for asynchronous messaging.
- **A separate Go scheduler process** for recurring jobs.
- **Local filesystem storage initially**, behind an interface that can later
  support object storage.

The API, worker, and scheduler are planned as separate processes in one Go
module, sharing internal packages where appropriate.

## Platform and reliability

- **Docker Compose** for the default local development environment.
- **Health checks, safe retries, idempotent message handling, and graceful
  shutdown** as application reliability practices.
- **Stateless application processes and multi-zone managed services** as the
  production high-availability direction; see the
  [HA readiness baseline](decisions/0002-ha-readiness-baseline.md).

The exact package versions, OIDC provider, production hosting platform, and
availability objectives will be selected as implementation requirements become
clear.
