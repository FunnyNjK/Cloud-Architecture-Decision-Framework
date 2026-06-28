# BASE STARTUP ARCHITECTURE — Layer-by-Layer Diagram Script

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
2. DNS Service
3. CDN
4. Marketing Website
5. Authentication

Arrows:
- Users → DNS Service labeled "DNS lookup"
- DNS Service → CDN labeled "Routes traffic"
- CDN → Marketing Website labeled "Serves site"
- Marketing Website → Authentication labeled "Authenticates"

## Part 2 — Layer 2: Application

Create Layer 2 named "2. APPLICATION".

Boxes in order from left to right:
1. Business Dashboard
2. Application API / BFF
3. Admin Dashboard

Arrows:
- Authentication → Business Dashboard labeled "Auth"
- Authentication → Admin Dashboard labeled "Auth"
- Business Dashboard → Application API / BFF labeled "API request"
- Admin Dashboard → Application API / BFF labeled "API request"

Do not connect Business Dashboard directly to Admin Dashboard.

## Part 3 — Layer 3: Backend

Create Layer 3 named "3. BACKEND".

Boxes:
1. Business Services
2. Job Queue

Arrows:
- Application API / BFF → Business Services labeled "Forwards request"
- Business Services → Job Queue labeled "Sends job"
- Job Queue → Business Services labeled "Processes job" using dashed line

## Part 4 — Layer 4: Data

Create Layer 4 named "4. DATA".

Boxes:
1. Relational Database / PostgreSQL
2. Object Storage
3. Application Audit Logs

Arrows:
- Business Services → Relational Database / PostgreSQL labeled "Reads/Writes"
- Business Services → Object Storage labeled "Reads/Writes"
- Business Services → Application Audit Logs labeled "Writes logs"

## Part 5 — Layer 5: External Services

Create Layer 5 named "5. EXTERNAL SERVICES".

Single wide box:
- Third-Party APIs / External Services
  - Stripe
  - Postmark
  - Lulu
  - RunPod

Arrow:
- Business Services → Third-Party APIs / External Services labeled "Calls external services"

Do not create separate hosted API boxes for Stripe, Postmark, Lulu, or RunPod.

## Part 6 — Layer 6: Operations

Create Layer 6 named "6. OPERATIONS".

Boxes:
1. Monitoring
2. Secrets Management

Arrows:
- Business Services → Secrets Management labeled "Retrieves secrets"
- Application API / BFF → Monitoring labeled "Monitoring feeds" using dashed line
- Business Services → Monitoring labeled "Monitoring feeds" using dashed line

Do not add extra operations services unless explicitly requested.
