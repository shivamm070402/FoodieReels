# 7. Realtime Delivery Tracking

## Flow
1. Delivery partner authenticates and has an active assigned delivery.
2. App requests location permission and sends coordinates over HTTPS.
3. API validates partner-to-delivery relationship and coordinate bounds.
4. Latest position is written to Redis with a short TTL.
5. WebSocket gateway publishes updates to authorized customer/restaurant subscribers.
6. Customer map updates marker and estimated route.
7. Optional sampled history is persisted for support/audit with retention limits.

See `diagrams/06_delivery_tracking.mmd`.

## WebSocket design
Example channels:
- `order:{order_id}` – order status updates
- `delivery:{delivery_id}` – location updates

Never authorize by channel name alone. On connect, validate token, resource ownership and current order/delivery relationship. Re-check permissions when role/state changes and close expired sessions.

## Location privacy
- Collect only during active delivery and with clear user consent.
- Do not expose partner location to unrelated users.
- Use short TTL for latest location.
- Restrict location history access and retention.
- Avoid putting precise coordinates in application logs.

## Update frequency
Start around 5–10 seconds while active, then tune based on battery, network and product needs. Reduce frequency when stationary or when app is backgrounded, subject to platform policies.

## Degraded mode
If WebSocket disconnects, client reconnects with backoff and fetches current order state through REST. If Redis is unavailable, do not fabricate location; show last update timestamp and degraded status.
