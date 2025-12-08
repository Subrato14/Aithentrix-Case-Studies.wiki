# API Endpoints

Auth:
POST /auth/register
POST /auth/login
POST /auth/refresh

Plans:
POST /plans
GET /plans
PUT /plans/{id}

Subscriptions:
POST /subscribe/{planId}
GET /subscription/current
POST /subscription/cancel
POST /subscription/resume

Billing:
GET /invoices
GET /invoices/{id}
POST /payment/webhook

Admin:
GET /admin/metrics
GET /admin/users
GET /admin/subscriptions
