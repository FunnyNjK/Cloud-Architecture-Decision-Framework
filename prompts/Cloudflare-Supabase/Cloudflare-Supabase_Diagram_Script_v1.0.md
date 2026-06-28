# CLOUDFLARE + SUPABASE STARTUP ARCHITECTURE — Diagram Script

Status: Candidate v1.0

Use `prompts/MASTER_Diagram_Specification_v1.0.md` as the source of truth.

## Title

CLOUDFLARE + SUPABASE STARTUP ARCHITECTURE

Subtitle: Simple split-topology implementation

## Layer 1 — User Access

Boxes left to right:

1. Users
2. Cloudflare DNS
3. Cloudflare CDN
4. Cloudflare Pages — Marketing Website
5. Supabase Auth

Arrows:

- Users → Cloudflare DNS labeled `DNS lookup`
- Cloudflare DNS → Cloudflare CDN labeled `Routes traffic`
- Cloudflare CDN → Cloudflare Pages — Marketing Website labeled `Serves site`
- Cloudflare Pages — Marketing Website → Supabase Auth labeled `Authenticates`

## Layer 2 — Application

Boxes left to right:

1. Cloudflare Pages — Business Dashboard
2. Application API / BFF — Cloudflare Workers
3. Cloudflare Pages — Admin Dashboard

Arrows:

- Supabase Auth → Cloudflare Pages — Business Dashboard labeled `Auth`
- Supabase Auth → Cloudflare Pages — Admin Dashboard labeled `Auth`
- Cloudflare Pages — Business Dashboard → Application API / BFF — Cloudflare Workers labeled `API request`
- Cloudflare Pages — Admin Dashboard → Application API / BFF — Cloudflare Workers labeled `API request`

Do not connect Business Dashboard directly to Admin Dashboard.

## Layer 3 — Backend

Boxes left to right:

1. Cloudflare Workers / Supabase Edge Functions
2. Supabase Jobs / Queues

Arrows:

- Application API / BFF — Cloudflare Workers → Cloudflare Workers / Supabase Edge Functions labeled `Forwards request`
- Cloudflare Workers / Supabase Edge Functions → Supabase Jobs / Queues labeled `Sends job`
- Supabase Jobs / Queues → Cloudflare Workers / Supabase Edge Functions labeled `Processes job` using dashed line

## Layer 4 — Data

Boxes left to right:

1. Supabase Postgres
2. Supabase Storage
3. Application Audit Logs — Supabase Postgres

Arrows:

- Cloudflare Workers / Supabase Edge Functions → Supabase Postgres labeled `Reads/Writes`
- Cloudflare Workers / Supabase Edge Functions → Supabase Storage labeled `Reads/Writes`
- Cloudflare Workers / Supabase Edge Functions → Application Audit Logs — Supabase Postgres labeled `Writes logs`

## Layer 5 — External Services

Single wide box:

Third-Party APIs / External Services  
Stripe • Postmark • Lulu • RunPod

Arrow:

- Cloudflare Workers / Supabase Edge Functions → Third-Party APIs / External Services labeled `Calls external services`

Do not create separate hosted API boxes for Stripe, Postmark, Lulu, or RunPod.

## Layer 6 — Operations

Boxes left to right:

1. Cloudflare Analytics + Supabase Logs
2. Cloudflare Worker Secrets / Supabase Secrets

Arrows:

- Cloudflare Workers / Supabase Edge Functions → Cloudflare Worker Secrets / Supabase Secrets labeled `Retrieves secrets`
- Application API / BFF — Cloudflare Workers → Cloudflare Analytics + Supabase Logs labeled `Monitoring feeds` using dashed line
- Cloudflare Workers / Supabase Edge Functions → Cloudflare Analytics + Supabase Logs labeled `Monitoring feeds` using dashed line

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
