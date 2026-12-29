# 0002: High-availability readiness baseline

- Status: Accepted as a design baseline
- Date: 2026-12-29

## Context

The starter should be suitable for projects that may need high availability,
without making the local fork-and-run experience unnecessarily complex. A
single-host Docker Compose environment is useful for development but does not
provide high availability.

## Decision

Design production deployments to tolerate an instance or availability-zone
failure, while keeping local development single-node. This is an HA-readiness
baseline, not a claim of bank-grade availability, regulatory compliance, or a
specific uptime guarantee.

The implementation and production deployment should follow these principles:

- Keep web and API processes stateless and horizontally scalable. Run multiple
  instances across at least two availability zones behind a load balancer.
- Use a managed PostgreSQL deployment with multi-zone failover, automated
  backups, and point-in-time recovery. Test restoration and failover.
- For RabbitMQ, use a multi-node production deployment with quorum queues across
  failure zones. Use publisher confirms, retry handling, and idempotent
  consumers because message delivery can be repeated.
- Make scheduler replicas coordinate through a distributed lease or equivalent
  so a scheduled occurrence is not executed by every replica.
- Keep local filesystem storage for development only. Use replicated,
  S3-compatible object storage for production files.
- Treat OIDC as an external dependency. Handle provider timeouts and temporary
  unavailability without losing application data.
- Add health and readiness checks, graceful shutdown, bounded timeouts, safe
  retries, monitoring, and alerting. Exercise failure and recovery procedures.

Use Docker Compose for the local default stack. Choose a production container
platform and managed-service providers when deployment requirements are known;
the architecture does not require Kubernetes.

## Consequences

- The application boundaries should support replication from the beginning,
  even though local development runs one instance of each service.
- Production availability depends on deployment topology, provider guarantees,
  operations, and tested recovery procedures—not only application code.
- Multi-zone services and operational monitoring add cost and complexity.
- Before production, define availability targets, recovery-time objective
  (RTO), recovery-point objective (RPO), and any applicable compliance
  requirements. Those targets are intentionally not specified here.
