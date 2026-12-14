# 5. Order and Payment Workflows

## Order state machine
`PENDING_PAYMENT -> PLACED -> ACCEPTED -> PREPARING -> READY_FOR_PICKUP -> PICKED_UP -> OUT_FOR_DELIVERY -> DELIVERED`

Possible terminal/exception states: `PAYMENT_FAILED`, `CANCELLED`, `REJECTED`, `REFUND_PENDING`, `REFUNDED`.

Validate every transition on the server. Do not let clients submit arbitrary status strings.

See `diagrams/03_order_state_machine.mmd` and `diagrams/04_checkout_sequence.mmd`.

## Checkout transaction
1. Client submits address and cart item identifiers/quantities.
2. Server loads cart and current menu rows.
3. Server checks availability, restaurant consistency and delivery eligibility.
4. Server calculates item subtotal, fees, taxes, discount and total.
5. In a database transaction, create order and immutable order-item snapshots.
6. Create payment attempt in pending state.
7. Commit transaction.
8. Create payment order with provider using server-side credentials.
9. Return provider checkout details to client.

## Payment verification
- Verify provider webhook signature using raw request body and secret.
- Validate provider order/payment identifiers and amount/currency.
- Deduplicate event ID in `payment_webhook_events`.
- Update payment and order state transactionally.
- Treat browser redirect as informational only; it is not proof of payment.
- Reconcile pending payments with provider API when webhook delivery is delayed.
- Refunds must be explicit, authorized and auditable.

## Idempotency
For order/payment creation:
- Client sends an idempotency key.
- Server stores key + user + request hash + result.
- Repeated identical request returns the original result.
- Reusing key with a different request returns conflict.
- Enforce uniqueness in the database.

## Concurrency
Use transactions and appropriate row locks when accepting an order, decrementing limited inventory or claiming a delivery. Avoid holding database transactions open during slow external API calls.

## Failure cases
- Provider timeout: mark payment attempt as unknown/pending and reconcile; don't assume failure.
- Duplicate webhook: no duplicate state transition.
- Restaurant rejects after payment: initiate policy-compliant refund.
- Customer retries checkout: reuse or safely create a new payment attempt according to state.
