# RAILWAY + EXTERNAL SERVICES STARTUP ARCHITECTURE — Diagram Script

Status: Candidate v1.0

Use `prompts/MASTER_Diagram_Specification_v1.0.md` as the source of truth.

## Title

RAILWAY + EXTERNAL SERVICES STARTUP ARCHITECTURE

Subtitle: Simple Railway-centered implementation with external auth and object storage

## Layer 1 — User Access

Boxes left to right:

1. Users
2. Custom DNS
3. Optional External CDN — Cloudflare or similar
4. Railway App — Marketing Website
5. External Auth — Clerk / Auth0 / Supabase Auth

Arrows:

- Users → Custom DNS labeled `DNS lookup`
- Custom DNS → Optional External CDN — Cloudflare or similar labeled `Routes traffic`
- Optional External CDN — Cloudflare or similar → Railway App — Marketing Website labeled `Serves site`
- Railway App — Marketing Website → External Auth — Clerk / Auth0 / Supabase Auth labeled `Authenticates`

## Layer 2 — Application

Boxes left to right:

1. Railway App — Business Dashboard
2. Application API / BFF — Railway Service
3. Railway App — Admin Dashboard

Arrows:

- External Auth — Clerk / Auth0 / Supabase Auth → Railway App — Business Dashboard labeled `Auth`
- External Auth — Clerk / Auth0 / Supabase Auth → Railway App — Admin Dashboard labeled `Auth`
- Railway App — Business Dashboard → Application API / BFF — Railway Service labeled `API request`
- Railway App — Admin Dashboard → Application API / BFF — Railway Service labeled `API request`

Do not connect Business Dashboard directly to Admin Dashboard.

## Layer 3 — Backend

Boxes left to right:

1. Railway Service — Business Services
2. Railway Worker / Cron

Arrows:

- Application API / BFF — Railway Service → Railway Service — Business Services labeled `Forwards request`
- Railway Service — Business Services → Railway Worker / Cron labeled `Sends job`
- Railway Worker / Cron → Railway Service — Business Services labeled `Processes job` using dashed line

## Layer 4 — Data

Boxes left to right:

1. Railway PostgreSQL
2. External Object Storage — Cloudflare R2 / Amazon S3 / Backblaze B2
3. Application Audit Logs — PostgreSQL

Arrows:

- Railway Service — Business Services → Railway PostgreSQL labeled `Reads/Writes`
- Railway Service — Business Services → External Object Storage — Cloudflare R2 / Amazon S3 / Backblaze B2 labeled `Reads/Writes`
- Railway Service — Business Services → Application Audit Logs — PostgreSQL labeled `Writes logs`

## Layer 5 — External Services

Single wide box:

Third-Party APIs / External Services  
Stripe • Postmark • Lulu • RunPod

Arrow:

- Railway Service — Business Services → Third-Party APIs / External Services labeled `Calls external services`

Do not create separate hosted API boxes for Stripe, Postmark, Lulu, or RunPod.

## Layer 6 — Operations

Boxes left to right:

1. Railway Logs / Metrics
2. Railway Variables

Arrows:

- Railway Service — Business Services → Railway Variables labeled `Retrieves secrets`
- Application API / BFF — Railway Service → Railway Logs / Metrics labeled `Monitoring feeds` using dashed line
- Railway Service — Business Services → Railway Logs / Metrics labeled `Monitoring feeds` using dashed line

## Required Exclusions

Do not add:

- VPC/VNet
- subnets
- NAT Gateway
- WAF
- load balancers
- Kubernetes
- private endpoints
- service mesh
- multi-region
- disaster recovery
- account activity services
- backup services
- scorecards
- side panels
- cost summaries

## Ensure

- All resources are inside the correct panels
- All resources in each panel are spread out to use all the width of the panels
