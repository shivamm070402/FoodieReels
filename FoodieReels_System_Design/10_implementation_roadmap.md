# 10. Implementation Roadmap

The schedule below is an intensive MVP plan, not a guarantee of production readiness. Allow extra time for debugging, security fixes, payment-provider onboarding and deployment issues.

## Phase 1 – Foundation
- Create monorepo and GitHub repository
- Scaffold Next.js + TypeScript + Tailwind
- Scaffold FastAPI
- Docker Compose for PostgreSQL and Redis
- Configure environment settings and health checks

Acceptance: frontend and API run locally; DB connection works.

## Phase 2 – Data and identity
- Define SQLAlchemy models and Alembic migrations
- Registration/login/logout/refresh
- Password hashing and session handling
- Role and ownership dependencies

Acceptance: tests prove role boundaries and account isolation.

## Phase 3 – Restaurant and menu
- Restaurant CRUD and approval state
- Menu categories/items
- Search, filters and pagination
- Restaurant dashboard

Acceptance: owner can manage only their own restaurant.

## Phase 4 – Cart and orders
- Persistent cart
- Server-side price calculation
- Transactional order creation
- Restaurant accept/reject and preparation statuses

Acceptance: full order lifecycle works without online payment.

## Phase 5 – Payments
- Provider sandbox integration
- Payment attempt model
- Signed webhook and deduplication
- Idempotency and reconciliation

Acceptance: success, failure, duplicate and delayed webhook cases tested.

## Phase 6 – Reels and media
- Direct object-storage upload
- Processing worker and thumbnails
- Feed, likes, saves and moderation
- Link reel to menu item

Acceptance: published video plays from CDN/object storage.

## Phase 7 – Delivery
- Partner availability and assignment
- Pickup/delivery transitions
- Location API and Redis latest position
- Authorized WebSocket updates

Acceptance: customer sees updates only for their active order.

## Phase 8 – Admin and quality
- Admin moderation and audit logs
- Reviews and notifications
- Automated test suite
- VAPT and remediation

Acceptance: critical workflows pass regression and security tests.

## Phase 9 – Deployment
- Staging deployment
- CI/CD and smoke tests
- Production configuration
- Monitoring, backups and documentation

Acceptance: reproducible deployment and rollback procedure.

## Suggested daily workflow
1. Read the relevant design document.
2. Write acceptance criteria.
3. Implement one vertical slice.
4. Add tests before moving on.
5. Review authorization and error handling.
6. Update README and architecture decisions.
