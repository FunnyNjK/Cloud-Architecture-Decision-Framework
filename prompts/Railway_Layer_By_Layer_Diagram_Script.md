# RAILWAY + EXTERNAL SERVICES STARTUP ARCHITECTURE — Layer-by-Layer Diagram Script

## Global Diagram Rules

Use the same exact six-layer layout for every provider:

1. User Access
2. Application
3. Backend
4. Data
5. External Services
6. Operations

Arrow rules:
- Solid arrows = normal application flow.
- Dashed arrows = monitoring, async job processing, or non-primary flow.
- Use elbow connectors with 90-degree turns.
- Avoid diagonal lines.
- Avoid curved lines.
- Avoid overlapping arrows.
- Do not draw arrows through boxes.
- Keep arrows labeled.
- Use the same box positions across all provider diagrams.
- Do not add side panels, mini comparison diagrams, notes boxes, assumptions boxes, or extra services.
- Do not add enterprise networking such as VPCs, VNets, subnets, WAF, NAT, Kubernetes, service mesh, private endpoints, or multi-region.


## Part 1 — Layer 1: User Access

Create Layer 1 named "1. USER ACCESS".

Boxes in order from left to right:
1. Users
2. Custom DNS
3. Optional external CDN such as Cloudflare
4. Railway App - Marketing Website
5. External Auth: Clerk, Auth0, or Supabase Auth

Arrows:
- Users → Custom DNS labeled "DNS lookup"
- Custom DNS → Optional external CDN such as Cloudflare labeled "Routes traffic"
- Optional external CDN such as Cloudflare → Railway App - Marketing Website labeled "Serves site"
- Railway App - Marketing Website → External Auth: Clerk, Auth0, or Supabase Auth labeled "Authenticates"

## Part 2 — Layer 2: Application

Create Layer 2 named "2. APPLICATION".

Boxes in order from left to right:
1. Railway App - Business Dashboard
2. Railway Service - Application API / BFF
3. Railway App - Admin Dashboard

Arrows:
- External Auth: Clerk, Auth0, or Supabase Auth → Railway App - Business Dashboard labeled "Auth"
- External Auth: Clerk, Auth0, or Supabase Auth → Railway App - Admin Dashboard labeled "Auth"
- Railway App - Business Dashboard → Railway Service - Application API / BFF labeled "API request"
- Railway App - Admin Dashboard → Railway Service - Application API / BFF labeled "API request"

Do not connect Business Dashboard directly to Admin Dashboard.

## Part 3 — Layer 3: Backend

Create Layer 3 named "3. BACKEND".

Boxes:
1. Railway Service - Business Services
2. Railway Worker / Cron

Arrows:
- Railway Service - Application API / BFF → Railway Service - Business Services labeled "Forwards request"
- Railway Service - Business Services → Railway Worker / Cron labeled "Sends job"
- Railway Worker / Cron → Railway Service - Business Services labeled "Processes job" using dashed line

## Part 4 — Layer 4: Data

Create Layer 4 named "4. DATA".

Boxes:
1. Railway PostgreSQL
2. External Object Storage: Cloudflare R2, Amazon S3, or Backblaze B2
3. Application Audit Logs in PostgreSQL

Arrows:
- Railway Service - Business Services → Railway PostgreSQL labeled "Reads/Writes"
- Railway Service - Business Services → External Object Storage: Cloudflare R2, Amazon S3, or Backblaze B2 labeled "Reads/Writes"
- Railway Service - Business Services → Application Audit Logs in PostgreSQL labeled "Writes logs"

## Part 5 — Layer 5: External Services

Create Layer 5 named "5. EXTERNAL SERVICES".

Single wide box:
- Third-Party APIs / External Services
  - Stripe
  - Postmark
  - Lulu
  - RunPod

Arrow:
- Railway Service - Business Services → Third-Party APIs / External Services labeled "Calls external services"

Do not create separate hosted API boxes for Stripe, Postmark, Lulu, or RunPod.

## Part 6 — Layer 6: Operations

Create Layer 6 named "6. OPERATIONS".

Boxes:
1. Railway Logs / Metrics
2. Railway Variables

Arrows:
- Railway Service - Business Services → Railway Variables labeled "Retrieves secrets"
- Railway Service - Application API / BFF → Railway Logs / Metrics labeled "Monitoring feeds" using dashed line
- Railway Service - Business Services → Railway Logs / Metrics labeled "Monitoring feeds" using dashed line

Do not add extra operations services unless explicitly requested.
