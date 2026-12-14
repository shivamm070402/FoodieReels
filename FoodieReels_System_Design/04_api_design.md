# 4. API Design

Base path: `/api/v1`

## Conventions
- JSON request/response bodies
- Bearer access token or secure cookie session
- UUID resource identifiers
- Pagination: `?limit=20&cursor=...`
- Consistent errors: `{ "error": { "code": "...", "message": "...", "request_id": "..." } }`
- Validate all inputs with Pydantic
- Apply authorization and ownership checks on every protected resource
- Use `Idempotency-Key` for order/payment creation operations where appropriate

## Authentication
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register` | Create customer account |
| POST | `/auth/login` | Authenticate |
| POST | `/auth/refresh` | Rotate refresh token |
| POST | `/auth/logout` | Revoke session |
| GET | `/users/me` | Current profile |

## Discovery
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/restaurants` | Search/list restaurants |
| GET | `/restaurants/{restaurant_id}` | Restaurant detail |
| GET | `/restaurants/{restaurant_id}/menu` | Menu |
| GET | `/reels/feed` | Cursor-paginated reels feed |
| GET | `/search` | Search restaurants and items |

## Customer commerce
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/cart` | Get active cart |
| POST | `/cart/items` | Add item |
| PATCH | `/cart/items/{item_id}` | Change quantity |
| DELETE | `/cart/items/{item_id}` | Remove item |
| POST | `/orders` | Validate cart and create pending order |
| GET | `/orders` | Customer order history |
| GET | `/orders/{order_id}` | Order detail |
| POST | `/orders/{order_id}/cancel` | Request cancellation under policy |

## Payments
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/orders/{order_id}/payment-intent` | Create provider payment order |
| POST | `/payments/webhooks/{provider}` | Receive signed provider webhook |
| GET | `/orders/{order_id}/payments` | Payment status/history |

## Restaurant operations
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/restaurant/menu-items` | Create menu item |
| PATCH | `/restaurant/menu-items/{id}` | Update owned item |
| POST | `/restaurant/reels` | Create media upload request |
| GET | `/restaurant/orders` | Incoming orders |
| POST | `/restaurant/orders/{id}/accept` | Accept order |
| POST | `/restaurant/orders/{id}/reject` | Reject order |
| POST | `/restaurant/orders/{id}/status` | Update preparation state |

## Delivery
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/delivery/availability` | Set availability |
| GET | `/delivery/assignments` | Assigned deliveries |
| POST | `/deliveries/{id}/pickup` | Confirm pickup |
| POST | `/deliveries/{id}/location` | Submit validated location |
| POST | `/deliveries/{id}/complete` | Confirm delivery |

## Admin and reviews
- `GET /admin/overview`
- `POST /admin/restaurants/{id}/approve`
- `POST /admin/users/{id}/suspend`
- `POST /admin/reels/{id}/moderate`
- `POST /reviews`
- `GET /restaurants/{id}/reviews`

## Example order request
```json
{
  "address_id": "uuid",
  "items": [
    { "menu_item_id": "uuid", "quantity": 2 }
  ],
  "instructions": "No onions"
}
```

The server must load current menu prices, validate availability, calculate totals and persist order/item snapshots. Ignore any client-supplied price or total.
