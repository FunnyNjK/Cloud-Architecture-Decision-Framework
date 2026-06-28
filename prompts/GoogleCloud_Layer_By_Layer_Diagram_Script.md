# GOOGLE CLOUD STARTUP ARCHITECTURE — Layer-by-Layer Diagram Script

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
2. Cloud DNS
3. Cloud CDN
4. Firebase Hosting - Marketing Website
5. Identity Platform

Arrows:
- Users → Cloud DNS labeled "DNS lookup"
- Cloud DNS → Cloud CDN labeled "Routes traffic"
- Cloud CDN → Firebase Hosting - Marketing Website labeled "Serves site"
- Firebase Hosting - Marketing Website → Identity Platform labeled "Authenticates"

## Part 2 — Layer 2: Application

Create Layer 2 named "2. APPLICATION".

Boxes in order from left to right:
1. Firebase Hosting - Business Dashboard
2. Cloud Run - Application API / BFF
3. Firebase Hosting - Admin Dashboard

Arrows:
- Identity Platform → Firebase Hosting - Business Dashboard labeled "Auth"
- Identity Platform → Firebase Hosting - Admin Dashboard labeled "Auth"
- Firebase Hosting - Business Dashboard → Cloud Run - Application API / BFF labeled "API request"
- Firebase Hosting - Admin Dashboard → Cloud Run - Application API / BFF labeled "API request"

Do not connect Business Dashboard directly to Admin Dashboard.

## Part 3 — Layer 3: Backend

Create Layer 3 named "3. BACKEND".

Boxes:
1. Cloud Run - Business Services
2. Pub/Sub

Arrows:
- Cloud Run - Application API / BFF → Cloud Run - Business Services labeled "Forwards request"
- Cloud Run - Business Services → Pub/Sub labeled "Sends job"
- Pub/Sub → Cloud Run - Business Services labeled "Processes job" using dashed line

## Part 4 — Layer 4: Data

Create Layer 4 named "4. DATA".

Boxes:
1. Cloud SQL for PostgreSQL
2. Cloud Storage
3. Application Audit Logs in Cloud SQL or Storage

Arrows:
- Cloud Run - Business Services → Cloud SQL for PostgreSQL labeled "Reads/Writes"
- Cloud Run - Business Services → Cloud Storage labeled "Reads/Writes"
- Cloud Run - Business Services → Application Audit Logs in Cloud SQL or Storage labeled "Writes logs"

## Part 5 — Layer 5: External Services

Create Layer 5 named "5. EXTERNAL SERVICES".

Single wide box:
- Third-Party APIs / External Services
  - Stripe
  - Postmark
  - Lulu
  - RunPod

Arrow:
- Cloud Run - Business Services → Third-Party APIs / External Services labeled "Calls external services"

Do not create separate hosted API boxes for Stripe, Postmark, Lulu, or RunPod.

## Part 6 — Layer 6: Operations

Create Layer 6 named "6. OPERATIONS".

Boxes:
1. Cloud Monitoring / Cloud Logging
2. Secret Manager

Arrows:
- Cloud Run - Business Services → Secret Manager labeled "Retrieves secrets"
- Cloud Run - Application API / BFF → Cloud Monitoring / Cloud Logging labeled "Monitoring feeds" using dashed line
- Cloud Run - Business Services → Cloud Monitoring / Cloud Logging labeled "Monitoring feeds" using dashed line

Do not add extra operations services unless explicitly requested.
