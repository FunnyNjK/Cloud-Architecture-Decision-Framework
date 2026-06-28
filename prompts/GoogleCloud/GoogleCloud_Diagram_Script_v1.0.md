# GOOGLE CLOUD STARTUP ARCHITECTURE — Diagram Script

Status: Candidate v1.0

Use `prompts/MASTER_Diagram_Specification_v1.0.md` as the source of truth.

## Title

GOOGLE CLOUD STARTUP ARCHITECTURE

Subtitle: Simple and cost-conscious Google Cloud implementation

## Layer 1 — User Access

Boxes left to right:

1. Users
2. Cloud DNS
3. Cloud CDN
4. Firebase Hosting — Marketing Website
5. Identity Platform

Arrows:

- Users → Cloud DNS labeled `DNS lookup`
- Cloud DNS → Cloud CDN labeled `Routes traffic`
- Cloud CDN → Firebase Hosting — Marketing Website labeled `Serves site`
- Firebase Hosting — Marketing Website → Identity Platform labeled `Authenticates`

## Layer 2 — Application

Boxes left to right:

1. Firebase Hosting — Business Dashboard
2. Application API / BFF — Cloud Run
3. Firebase Hosting — Admin Dashboard

Arrows:

- Identity Platform → Firebase Hosting — Business Dashboard labeled `Auth`
- Identity Platform → Firebase Hosting — Admin Dashboard labeled `Auth`
- Firebase Hosting — Business Dashboard → Application API / BFF — Cloud Run labeled `API request`
- Firebase Hosting — Admin Dashboard → Application API / BFF — Cloud Run labeled `API request`

Do not connect Business Dashboard directly to Admin Dashboard.

## Layer 3 — Backend

Boxes left to right:

1. Cloud Run — Business Services
2. Pub/Sub

Arrows:

- Application API / BFF — Cloud Run → Cloud Run — Business Services labeled `Forwards request`
- Cloud Run — Business Services → Pub/Sub labeled `Sends job`
- Pub/Sub → Cloud Run — Business Services labeled `Processes job` using dashed line

## Layer 4 — Data

Boxes left to right:

1. Cloud SQL for PostgreSQL
2. Cloud Storage
3. Application Audit Logs — Cloud SQL or Cloud Storage

Arrows:

- Cloud Run — Business Services → Cloud SQL for PostgreSQL labeled `Reads/Writes`
- Cloud Run — Business Services → Cloud Storage labeled `Reads/Writes`
- Cloud Run — Business Services → Application Audit Logs — Cloud SQL or Cloud Storage labeled `Writes logs`

## Layer 5 — External Services

Single wide box:

Third-Party APIs / External Services  
Stripe • Postmark • Lulu • RunPod

Arrow:

- Cloud Run — Business Services → Third-Party APIs / External Services labeled `Calls external services`

Do not create separate hosted API boxes for Stripe, Postmark, Lulu, or RunPod.

## Layer 6 — Operations

Boxes left to right:

1. Cloud Monitoring / Cloud Logging
2. Secret Manager

Arrows:

- Cloud Run — Business Services → Secret Manager labeled `Retrieves secrets`
- Application API / BFF — Cloud Run → Cloud Monitoring / Cloud Logging labeled `Monitoring feeds` using dashed line
- Cloud Run — Business Services → Cloud Monitoring / Cloud Logging labeled `Monitoring feeds` using dashed line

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