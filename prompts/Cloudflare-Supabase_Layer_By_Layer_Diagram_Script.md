# CLOUDFLARE + SUPABASE STARTUP ARCHITECTURE — Layer-by-Layer Diagram Script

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
2. Cloudflare DNS
3. Cloudflare CDN
4. Cloudflare Pages - Marketing Website
5. Supabase Auth

Arrows:
- Users → Cloudflare DNS labeled "DNS lookup"
- Cloudflare DNS → Cloudflare CDN labeled "Routes traffic"
- Cloudflare CDN → Cloudflare Pages - Marketing Website labeled "Serves site"
- Cloudflare Pages - Marketing Website → Supabase Auth labeled "Authenticates"

## Part 2 — Layer 2: Application

Create Layer 2 named "2. APPLICATION".

Boxes in order from left to right:
1. Cloudflare Pages - Business Dashboard
2. Cloudflare Workers - Application API / BFF
3. Cloudflare Pages - Admin Dashboard

Arrows:
- Supabase Auth → Cloudflare Pages - Business Dashboard labeled "Auth"
- Supabase Auth → Cloudflare Pages - Admin Dashboard labeled "Auth"
- Cloudflare Pages - Business Dashboard → Cloudflare Workers - Application API / BFF labeled "API request"
- Cloudflare Pages - Admin Dashboard → Cloudflare Workers - Application API / BFF labeled "API request"

Do not connect Business Dashboard directly to Admin Dashboard.

## Part 3 — Layer 3: Backend

Create Layer 3 named "3. BACKEND".

Boxes:
1. Cloudflare Workers / Supabase Edge Functions
2. Supabase Jobs / Queues

Arrows:
- Cloudflare Workers - Application API / BFF → Cloudflare Workers / Supabase Edge Functions labeled "Forwards request"
- Cloudflare Workers / Supabase Edge Functions → Supabase Jobs / Queues labeled "Sends job"
- Supabase Jobs / Queues → Cloudflare Workers / Supabase Edge Functions labeled "Processes job" using dashed line

## Part 4 — Layer 4: Data

Create Layer 4 named "4. DATA".

Boxes:
1. Supabase Postgres
2. Supabase Storage
3. Application Audit Logs in Supabase Postgres

Arrows:
- Cloudflare Workers / Supabase Edge Functions → Supabase Postgres labeled "Reads/Writes"
- Cloudflare Workers / Supabase Edge Functions → Supabase Storage labeled "Reads/Writes"
- Cloudflare Workers / Supabase Edge Functions → Application Audit Logs in Supabase Postgres labeled "Writes logs"

## Part 5 — Layer 5: External Services

Create Layer 5 named "5. EXTERNAL SERVICES".

Single wide box:
- Third-Party APIs / External Services
  - Stripe
  - Postmark
  - Lulu
  - RunPod

Arrow:
- Cloudflare Workers / Supabase Edge Functions → Third-Party APIs / External Services labeled "Calls external services"

Do not create separate hosted API boxes for Stripe, Postmark, Lulu, or RunPod.

## Part 6 — Layer 6: Operations

Create Layer 6 named "6. OPERATIONS".

Boxes:
1. Cloudflare Analytics + Supabase Logs
2. Cloudflare Worker Secrets / Supabase Secrets

Arrows:
- Cloudflare Workers / Supabase Edge Functions → Cloudflare Worker Secrets / Supabase Secrets labeled "Retrieves secrets"
- Cloudflare Workers - Application API / BFF → Cloudflare Analytics + Supabase Logs labeled "Monitoring feeds" using dashed line
- Cloudflare Workers / Supabase Edge Functions → Cloudflare Analytics + Supabase Logs labeled "Monitoring feeds" using dashed line

Do not add extra operations services unless explicitly requested.
