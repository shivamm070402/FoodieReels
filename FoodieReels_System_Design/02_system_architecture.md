# 2. System Architecture

## Architecture style
Start with a **modular monolith**. One FastAPI deployment contains independently organized domain modules. This minimizes operational complexity while preserving boundaries that can later be extracted if justified by scale.

## Logical components
- Next.js web app: customer experience and role-based dashboards
- Nginx / managed ingress: TLS termination, routing and request limits
- FastAPI: REST API, authorization and domain services
- PostgreSQL: source of truth for users, restaurants, menus, orders, payments and deliveries
- Redis: cache, rate-limit counters, short-lived state and Celery broker
- Celery workers: email, notifications, video processing and analytics jobs
- Object storage: original and processed media
- CDN: deliver video and image assets
- WebSockets: authenticated order and delivery updates
- External providers: payment, maps/routing, email/SMS

## Request flow
1. Browser sends HTTPS request to the frontend or API.
2. API validates request schema and authentication.
3. Authorization checks role, ownership and resource state.
4. Domain service performs business rules.
5. Repository accesses PostgreSQL; Redis is used only where appropriate.
6. API returns a stable response schema.
7. Slow side effects are emitted to background jobs using a reliable event/outbox pattern where needed.

## Core design principles
- PostgreSQL is authoritative for financial and order state.
- Redis is disposable; never rely on cache as the only copy of important data.
- Use database transactions for multi-row business operations.
- Use an outbox table or durable job strategy for critical events.
- External calls should have timeouts, retries with backoff and idempotency.
- Keep secrets on the server; never ship payment secret keys to the browser.
- Use pagination and bounded query sizes for feeds and listings.

## Diagram
See `diagrams/01_high_level_architecture.mmd`.
