# 1. Product Scope and Requirements

## Product
FoodieReels combines:
- Food discovery through vertical short-form videos
- Restaurant and menu discovery
- Cart, checkout and order management
- Restaurant operations dashboard
- Delivery partner workflow and live tracking
- Admin and moderation dashboard

## Actors and permissions
| Actor | Main capabilities |
|---|---|
| Customer | Discover, save, order, pay, track, review |
| Restaurant owner/staff | Manage restaurant, menu, reels and incoming orders |
| Delivery partner | Set availability, accept assignment, update delivery and location |
| Admin/support | Approve restaurants, manage users, moderate content, handle disputes |

## Functional requirements
### Customer
- Register/login/logout and manage profile/address
- Browse and search restaurants and menu items
- Watch reels, like, save and share
- Add items to cart and checkout
- Pay through supported payment provider
- View order history and track active order
- Rate and review completed orders

### Restaurant
- Create/update restaurant profile subject to approval
- Manage menu, prices, availability and categories
- Upload reels and associate them with menu items
- Accept/reject orders and update preparation status
- View order history and basic revenue metrics

### Delivery partner
- Complete onboarding and availability toggle
- Receive delivery assignment
- Confirm pickup and delivery
- Send location updates while on active delivery
- View delivery history and earnings summary

### Admin
- Approve/suspend restaurants and delivery partners
- Manage users and roles
- Moderate reels and reviews
- Monitor orders, payments, refunds and audit events

## Non-functional requirements
- Security: enforce authentication, authorization and ownership checks
- Reliability: payment/order operations must be idempotent
- Consistency: order and payment state transitions must be validated
- Performance: paginate feeds and listings; index common queries
- Availability: degrade gracefully if maps, email or media processing is unavailable
- Maintainability: modular monolith with clear domain boundaries
- Observability: structured logs, metrics, traces and error reporting

## MVP boundaries
Include: auth, restaurants, menu, cart, order placement, restaurant order management, basic reels feed and admin approval.
Defer: ML ranking, multi-region deployment, Kubernetes, complex dispatch optimization and microservices.
