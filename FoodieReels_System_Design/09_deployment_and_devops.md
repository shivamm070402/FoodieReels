# 9. Deployment and DevOps

## Local development
Use Docker Compose for:
- PostgreSQL
- Redis
- FastAPI
- Celery worker
- Next.js frontend

Keep local secrets in ignored `.env` files and provide `.env.example` with placeholders only.

## Environments
- Local: developer machines and test data
- Staging: production-like configuration, sandbox payment provider
- Production: managed database, private networking, real provider credentials and backups

Never copy production personal data into local development.

## CI pipeline
1. Install pinned dependencies.
2. Run formatting/linting.
3. Run static type checks.
4. Run backend unit/integration tests.
5. Run frontend tests and build.
6. Run dependency/security checks.
7. Build immutable container images.
8. Deploy to staging.
9. Run smoke tests.
10. Promote to production with approval and rollback plan.

## Operations
- Structured JSON logs with request/correlation IDs
- Error reporting (e.g. Sentry)
- Metrics: request latency, error rate, DB pool, queue depth, worker failures
- Alerts for payment webhook failures and stuck orders
- Database backups and tested restores
- Health/readiness endpoints
- Graceful shutdown and worker retry policies

## Scaling
1. Optimize SQL and add indexes.
2. Add cache for read-heavy, non-sensitive data.
3. Add CDN and direct object-storage uploads.
4. Scale stateless API instances horizontally.
5. Tune DB connection pools and use managed DB capacity.
6. Scale Celery workers by queue depth.
7. Partition/archive high-volume event tables only when justified.
8. Extract a service only when team ownership or measured bottlenecks require it.

## Avoid premature complexity
Do not begin with Kubernetes, Kafka or microservices for the MVP. Add them only when operational and throughput needs justify the cost.
