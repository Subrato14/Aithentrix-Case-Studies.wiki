# Subscription Engine Workflow

1. Plan selection
2. Redirect to Stripe Checkout
3. Webhook receives subscription_created
4. Store subscription in DB
5. Generate invoice entries
6. Renewal cycle triggers
7. Notifications for upcoming payments
8. Grace period handling
9. Auto-cancel if unpaid
