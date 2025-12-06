# Architecture

## High-Level Diagram
Frontend (Next.js) → Backend API (Node/Nest){Stripe Webhooks} → DB (PostgreSQL)
                                     
                                

## Components
- API Gateway
- Auth Service
- Billing Service
- Webhook Processor
- Notification Engine
- Admin Dashboard Service
- Customer Portal
- Analytics Engine

## Integration Architecture
- Stripe Checkout
- Stripe Subscriptions
- Stripe Invoices
- Cron-based renewal reminders
