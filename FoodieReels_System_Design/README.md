# FoodieReels – Complete System Design Pack

A production-style system design blueprint for a full-stack food delivery platform with short-form food reels.

## Architecture decisions
- Frontend: Next.js + TypeScript + Tailwind CSS
- Backend: Python + FastAPI, initially a modular monolith
- Database: PostgreSQL
- Cache / ephemeral state: Redis
- Background jobs: Celery + Redis
- Realtime: FastAPI WebSockets
- Media: S3-compatible object storage + CDN
- Payments: Razorpay (test mode first)
- Maps: Google Maps or Mapbox
- Containers: Docker Compose
- CI/CD: GitHub Actions

## Documents
1. `01_product_scope_and_requirements.md` – actors, features, MVP scope and quality attributes
2. `02_system_architecture.md` – high-level architecture and request flows
3. `03_database_design.md` – entities, relationships, constraints and indexes
4. `04_api_design.md` – REST endpoints, payload examples and conventions
5. `05_order_payment_workflows.md` – order lifecycle, transactions, payment verification and idempotency
6. `06_reels_media_design.md` – video upload, processing, feed and recommendation design
7. `07_realtime_delivery_tracking.md` – location updates and WebSocket design
8. `08_security_and_vapt.md` – threat model, security controls and test plan
9. `09_deployment_and_devops.md` – Docker, environments, CI/CD, observability and scaling
10. `10_implementation_roadmap.md` – phased build plan and acceptance criteria
11. `11_system_design_interview_notes.md` – trade-offs and interview explanations
12. `diagrams/` – Mermaid source diagrams

## Recommended build order
Build the modular monolith first. Complete customer registration, restaurant/menu discovery, cart, order placement and restaurant order management before adding payments, reels processing, delivery tracking and advanced recommendations.

## Important
This is a design blueprint, not a claim that a deployed system or payment integration already exists. Use payment provider sandbox mode and test only systems you own or are authorized to assess.
