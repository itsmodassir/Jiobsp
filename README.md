# Jiobsp
**1.Complete System Architecture Overview**
                           ┌────────────────────┐
                           │    Client Browser   │
                           └──────────┬─────────┘
                                      │
                           ┌──────────▼─────────┐
                           │   Frontend (Next)  │
                           └──────────┬─────────┘
                                      │ REST API
                           ┌──────────▼─────────┐
                           │  API Gateway Layer │
                           └──────────┬─────────┘
                                      │
        ┌─────────────────────────────┼─────────────────────────────┐
        │                             │                             │
┌───────▼────────┐         ┌──────────▼──────────┐        ┌────────▼────────┐
│ Auth Service   │         │   Client Service     │        │  Admin Service   │
└───────┬────────┘         └──────────┬──────────┘        └────────┬────────┘
        │                             │                             │
┌───────▼────────┐         ┌──────────▼──────────┐        ┌────────▼────────┐
│ Wallet Service │         │  Pricing Engine      │        │  Reporting       │
└───────┬────────┘         └──────────┬──────────┘        └────────┬────────┘
        │                             │                             │
┌───────▼────────┐         ┌──────────▼──────────┐
│ Message Service│────────►│ Queue Processor     │
└───────┬────────┘         └──────────┬──────────┘
        │                             │
        │                     ┌───────▼────────┐
        │                     │ Jio BSP API     │
        │                     └───────┬────────┘
        │                             │
        │                     ┌───────▼────────┐
        │                     │ WhatsApp Cloud  │
        │                     └────────────────┘
        │
┌───────▼────────┐
│ Webhook Service│◄──── Jio Callbacks
└────────────────┘

Supporting Layer:
- PostgreSQL
- Redis
- Object Storage
- Logging Service


**2. Backend Folder Architecture (NestJS Style)**
src/
│
├── main.ts
├── app.module.ts
│
├── config/
│   ├── database.config.ts
│   ├── redis.config.ts
│   ├── jio.config.ts
│
├── common/
│   ├── guards/
│   ├── interceptors/
│   ├── decorators/
│   ├── filters/
│   └── utils/
│
├── modules/
│
│   ├── auth/
│   │   ├── auth.controller.ts
│   │   ├── auth.service.ts
│   │   ├── jwt.strategy.ts
│   │   └── dto/
│
│   ├── users/
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   └── entities/
│
│   ├── clients/
│   │   ├── clients.controller.ts
│   │   ├── clients.service.ts
│   │   ├── entities/
│   │   └── dto/
│
│   ├── wallet/
│   │   ├── wallet.controller.ts
│   │   ├── wallet.service.ts
│   │   ├── transaction.entity.ts
│   │   └── dto/
│
│   ├── pricing/
│   │   ├── pricing.service.ts
│   │   ├── pricing.controller.ts
│   │   └── entities/
│
│   ├── messages/
│   │   ├── messages.controller.ts
│   │   ├── messages.service.ts
│   │   ├── queue.processor.ts
│   │   └── entities/
│
│   ├── jio/
│   │   ├── jio.service.ts
│   │   ├── jio.api.ts
│   │   └── dto/
│
│   ├── webhook/
│   │   ├── webhook.controller.ts
│   │   ├── webhook.service.ts
│
│   ├── admin/
│   │   ├── admin.controller.ts
│   │   ├── admin.service.ts
│
│   └── reports/
│       ├── reports.service.ts
│       ├── reports.controller.ts
│
└── database/
    ├── migrations/
    └── seeders/


**3.Database Architecture (Core Tables)**

Core Multi-Tenant Tables
users
roles
permissions

clients
pricing_plans
client_pricing

wallets
wallet_transactions

messages
message_status_logs

templates
webhook_logs

audit_logs

**4. Wallet & Message Flow (Critical Logic)**

1. Client clicks "Send"
2. Validate JWT
3. Fetch pricing
4. Check wallet balance
5. Deduct wallet
6. Push to Redis Queue
7. Worker sends to Jio
8. Save message log
9. Webhook updates status
10. If failed → refund wallet
    
Queue ensures:

No API blocking

Rate limit protection

Retry mechanism

**5.Queue Architecture (Redis + BullMQ)**

Queue Name: messageQueue

Worker:
- sendMessageJob
- retryFailedJob
- refundJob

Benefits:

Scalability

Background processing

Failure safety

**6. Multi-Tenant Security Model**

Each request must include:

client_id

role validation

Never allow direct access without tenant validation middleware.

**7. Admin Hierarchy Model**

Super Admin
   └── Admin
          └── Client
                 └── Sub User

Each level sees only allowed data.

**8.Deployment Architecture**
Docker Containers:
- api-service
- worker-service
- webhook-service
- postgres
- redis
- nginx

Production Setup:

Separate worker from API

Enable autoscaling

Use environment configs

**9.Scaling Strategy**

At 100+ clients:

Separate queue worker server

Introduce read replica DB

Add rate-limit middleware

Add caching for pricing

At 1,000+ clients:

Microservice split:

Messaging Service

Wallet Service

Analytics Service

**10 Enterprise-Ready Additions**

Future expansion:

Reseller module

Margin override per client

Subscription plans

Campaign scheduling

CRM tagging

AI auto-reply

-----------------------------------------------------

**Exact ER diagram**

production-ready ER Diagram structure for your Jio BSP Multi-Tenant SaaS system.

This is designed for:

Multi-client isolation

Wallet deduction safety

Pricing flexibility

Full audit logging

Scalable reporting

**ENTITY RELATIONSHIP DIAGRAM (Textual Structure)**

Break it into logical domains.

**1. User & Role Domain**
ROLES
-----
id (PK)
name (super_admin | admin | client | sub_user)
description
created_at

USERS
-----
id (PK)
role_id (FK → roles.id)
client_id (FK → clients.id, nullable for super_admin)
name
email
password_hash
status
created_at
updated_at


Relationships:

1 Role → Many Users

1 Client → Many Users

**2.Client (Multi-Tenant Core)**

CLIENTS
-------
id (PK)
company_name
contact_email
contact_phone
status (active/suspended)
jio_api_key
jio_secret_key
webhook_token
pricing_plan_id (FK → pricing_plans.id)
created_at
updated_at

***Relationships:***

1 Client → Many Users

1 Client → 1 Wallet

1 Client → Many Messages

1 Client → Many Wallet Transactions

1 Client → 1 Pricing Plan


**3.Wallet & Financial Domain (Critical)**
WALLETS
-------
id (PK)
client_id (FK → clients.id)
balance
currency
created_at
updated_at

WALLET_TRANSACTIONS
-------------------
id (PK)
client_id (FK → clients.id)
wallet_id (FK → wallets.id)
type (credit | debit | refund)
amount
reference_type (message | manual | topup)
reference_id (nullable)
description
created_at

Relationships:

1 Client → 1 Wallet

1 Wallet → Many Transactions

1 Message → 1 Debit Transaction

Failed Message → 1 Refund Transaction

**4.Pricing Domain**
PRICING_PLANS
-------------
id (PK)
name
marketing_price
utility_price
authentication_price
created_at
updated_at

Optional (advanced margin control):

CLIENT_PRICING_OVERRIDES
------------------------
id (PK)
client_id (FK → clients.id)
category (marketing/utility/auth)
custom_price
created_at

Relationships:

1 Pricing Plan → Many Clients

1 Client → Optional Custom Pricing

**5. Messaging Domain (Core Engine)**
MESSAGES
--------
id (PK)
client_id (FK → clients.id)
template_id (FK → templates.id)
recipient_number
category (marketing | utility | auth)
meta_cost
client_price
status (queued | sent | delivered | failed | read)
jio_message_id
created_at
sent_at
updated_at

MESSAGE_STATUS_LOGS
-------------------
id (PK)
message_id (FK → messages.id)
status
raw_response
created_at

Relationships:

1 Client → Many Messages

1 Message → Many Status Logs

1 Message → 1 Debit Transaction

**6. emplate Domain**
TEMPLATES
---------
id (PK)
client_id (FK → clients.id)
template_name
category
language
status (approved/rejected/pending)
jio_template_id
created_at
updated_at

Relationships:

1 Client → Many Templates

1 Template → Many Messages

**7.Webhook Domain**
WEBHOOK_LOGS
------------
id (PK)
client_id (FK → clients.id)
payload
signature_verified (boolean)
processed (boolean)
created_at

**8.Audit & Admin Monitoring**

AUDIT_LOGS
----------
id (PK)
user_id (FK → users.id)
action
entity_type
entity_id
ip_address
created_at

**RELATIONSHIP SUMMARY (Visual Logic)**

ROLE 1 ───────< USERS >────── 1 CLIENT

CLIENT 1 ───────< USERS
CLIENT 1 ─────── 1 WALLET
CLIENT 1 ───────< MESSAGES
CLIENT 1 ───────< WALLET_TRANSACTIONS
CLIENT 1 ───────< TEMPLATES

WALLET 1 ───────< WALLET_TRANSACTIONS

PRICING_PLAN 1 ───────< CLIENTS

TEMPLATE 1 ───────< MESSAGES

MESSAGE 1 ───────< MESSAGE_STATUS_LOGS
MESSAGE 1 ─────── 1 WALLET_TRANSACTION

***Message Financial Flow in ER Terms***

When sending message:

Fetch client pricing

Create MESSAGE (status=queued)

Create WALLET_TRANSACTION (type=debit)

Update WALLET balance

Send to Jio

On failure → create WALLET_TRANSACTION (refund)

This ensures full financial traceability.

**Advanced Add-On (Reseller Model)**

Add:

RESELLERS
---------
id (PK)
name
margin_percentage

Then:

Reseller → Many Clients
Reseller gets override margin.

**This ER Structure Supports:**

10 clients easily

500 clients safely

2000+ clients with indexing


