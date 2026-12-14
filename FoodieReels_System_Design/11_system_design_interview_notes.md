# 11. System Design Interview Notes

## Why modular monolith?
A small team can ship faster with one deployable application and clear module boundaries. Microservices add network failures, distributed transactions, deployment and observability overhead. Extract only after measured need.

## Why PostgreSQL?
Orders, payments, users and restaurant/menu relationships are relational and require transactions, constraints and consistent reads.

## Why Redis?
Useful for short-lived cache, rate limiting, Celery broker and latest delivery location. It is not the source of truth for orders or payments.

## Why object storage and CDN for reels?
Video is large binary content. Object storage scales independently from application servers, while CDN reduces latency and API bandwidth.

## Why WebSockets for tracking?
They allow server-to-client updates without constant polling. REST remains the fallback for initial state and reconnect recovery.

## How to prevent duplicate payment processing?
Use idempotency keys, unique provider event IDs, signature verification and transactional state transitions.

## How to prevent users accessing other users' orders?
Every order query checks authenticated user ownership (or explicit staff/admin authorization). Random UUIDs do not replace authorization.

## What if Redis fails?
Core order data remains in PostgreSQL. Cache can be bypassed; tracking may show stale/no live position with a timestamp. Queue-dependent work should retry durably.

## What if a payment webhook is delayed?
Keep payment in pending/unknown state, reconcile with provider API and avoid marking order paid based on the browser redirect.

## What if traffic grows?
Measure first. Add indexes, query optimization, CDN, caching, stateless API replicas and worker capacity. Consider read replicas or service extraction only when needed.

## Trade-offs to explain
- Offset vs cursor pagination: cursor is more stable for changing feeds.
- Polling vs WebSockets: polling is simpler; WebSockets suit frequent live updates.
- Synchronous vs background media processing: background processing avoids long API requests.
- Strong consistency vs cache: financial/order state uses DB; feed data can tolerate bounded staleness.
