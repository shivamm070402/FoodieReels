# 3. Database Design

## Core tables
| Table | Purpose |
|---|---|
| users | Identity, credentials hash, status |
| user_roles | Role assignments if users can have multiple roles |
| addresses | Customer delivery addresses |
| restaurants | Restaurant profile, owner, approval and service area |
| restaurant_staff | Staff membership and permissions |
| menu_categories | Menu grouping |
| menu_items | Food item, price, availability |
| reels | Video metadata and linked restaurant/menu item |
| reel_likes | Unique user/reel likes |
| reel_saves | Saved reels |
| reel_views | Optional event/aggregate tracking |
| carts | Customer's active cart |
| cart_items | Items and quantities |
| orders | Order header, totals, status and address snapshot |
| order_items | Immutable item name/price/quantity snapshots |
| payments | Provider reference, amount, state and verification data |
| payment_webhook_events | Provider event IDs for deduplication |
| deliveries | Delivery assignment and status |
| delivery_location_events | Optional sampled location history |
| reviews | Verified-order reviews |
| notifications | In-app notification records |
| audit_logs | Security-sensitive administrative actions |
| outbox_events | Durable events for async processing |

## Relationships
- User 1:N addresses
- User 1:N orders
- Restaurant 1:N menu items
- Restaurant 1:N reels
- Restaurant 1:N orders
- Order 1:N order items
- Order 1:N payment attempts (recommended for retries)
- Order 0:1 active delivery (or 1:N delivery attempts if reassignment is supported)
- User 1:N reviews; reviews should reference a completed order

See `diagrams/02_entity_relationships.mmd`.

## Data rules
- Use UUID primary keys for externally addressable records.
- Store money as integer paise (`BIGINT`) or exact `NUMERIC`; never use floating point.
- Store timestamps in UTC (`TIMESTAMPTZ`).
- Store an address snapshot and item name/price snapshots on the order.
- Use foreign keys and check constraints.
- Enforce unique `(user_id, reel_id)` on likes and saves.
- Enforce unique provider webhook event ID.
- Never store raw card numbers, CVV or payment credentials.

## Suggested indexes
- `users(lower(email))` unique index
- `restaurants(status, city_or_area)` and search indexes as requirements grow
- `menu_items(restaurant_id, is_available)`
- `reels(status, published_at DESC)`
- `orders(user_id, created_at DESC)`
- `orders(restaurant_id, status, created_at DESC)`
- `payments(provider_order_id)` unique where applicable
- `deliveries(partner_id, status)`
- `reviews(restaurant_id, created_at DESC)`

## Cart model
For MVP, cart can be persisted in PostgreSQL. Validate that all items belong to the same restaurant unless multi-restaurant checkout is explicitly designed. Recalculate all prices, taxes, fees, discounts and delivery charges on the server at checkout.
