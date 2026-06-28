# BASE STARTUP ARCHITECTURE — Diagram Script

Status: Approved v1.0

Use `prompts/MASTER_Diagram_Specification_v1.0.md` as the source of truth.

## Title

BASE STARTUP ARCHITECTURE

Subtitle: Vendor-neutral logical SaaS application architecture

## Layer 1 — User Access

Boxes left to right:

1. Users
2. DNS Service
3. CDN
4. Marketing Website
5. Authentication

Arrows:

- Users → DNS Service labeled `DNS lookup`
- DNS Service → CDN labeled `Routes traffic`
- CDN → Marketing Website labeled `Serves site`
- Marketing Website → Authentication labeled `Authenticates`

## Layer 2 — Application

Boxes left to right:

1. Business Dashboard
2. Application API / BFF
3. Admin Dashboard

Arrows:

- Authentication → Business Dashboard labeled `Auth`
- Authentication → Admin Dashboard labeled `Auth`
- Business Dashboard → Application API / BFF labeled `API request`
- Admin Dashboard → Application API / BFF labeled `API request`

Do not connect Business Dashboard directly to Admin Dashboard.

## Layer 3 — Backend

Boxes left to right:

1. Business Services
2. Job Queue

Arrows:

- Application API / BFF → Business Services labeled `Forwards request`
- Business Services → Job Queue labeled `Sends job`
- Job Queue → Business Services labeled `Processes job` using dashed line

## Layer 4 — Data

Boxes left to right:

1. Relational Database / PostgreSQL
2. Object Storage
3. Application Audit Logs

Arrows:

- Business Services → Relational Database / PostgreSQL labeled `Reads/Writes`
- Business Services → Object Storage labeled `Reads/Writes`
- Business Services → Application Audit Logs labeled `Writes logs`

## Layer 5 — External Services

Single wide box:

Third-Party APIs / External Services  
Stripe • Postmark • Lulu • RunPod

Arrow:

- Business Services → Third-Party APIs / External Services labeled `Calls external services`

Do not create separate hosted API boxes for Stripe, Postmark, Lulu, or RunPod.

## Layer 6 — Operations

Boxes left to right:

1. Monitoring
2. Secrets Management

Arrows:

- Business Services → Secrets Management labeled `Retrieves secrets`
- Application API / BFF → Monitoring labeled `Monitoring feeds` using dashed line
- Business Services → Monitoring labeled `Monitoring feeds` using dashed line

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
