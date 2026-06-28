# MASTER Diagram Specification v1.0

Status: Approved layout standard.

This document is the source of truth for all startup architecture diagrams in the Cloud Architecture Decision Framework.

All provider diagrams must follow this exact layout. Only the provider-specific service names change.

## Fixed Diagram Layers

Every diagram must contain exactly six horizontal layers:

1. User Access
2. Application
3. Backend
4. Data
5. External Services
6. Operations

Do not add side panels, scorecards, assumptions boxes, cost summaries, mini diagrams, notes sections, or repository information to the architecture image.

## Fixed Component Positions

### Layer 1 — User Access

Left to right:

1. Users
2. DNS
3. CDN
4. Marketing Website
5. Authentication

### Layer 2 — Application

Left to right:

1. Business Dashboard
2. Application API / BFF
3. Admin Dashboard

### Layer 3 — Backend

Left to right:

1. Business Services
2. Background Jobs

### Layer 4 — Data

Left to right:

1. Relational Database / PostgreSQL
2. Object/File Storage
3. Application Audit Logs

### Layer 5 — External Services

One wide box:

- Third-Party APIs / External Services
- Stripe
- Postmark
- Lulu
- RunPod

Do not create separate hosted API boxes for Stripe, Postmark, Lulu, or RunPod.

### Layer 6 — Operations

Left to right:

1. Monitoring
2. Secrets Management

Do not add extra operations services in startup diagrams unless explicitly approved.

## Standard Arrows

Use solid arrows for normal application flow.

Use dashed arrows for:
- monitoring feeds
- async job processing
- non-primary operational flow

Use elbow connectors with 90-degree turns.

Avoid:
- diagonal lines
- curved lines
- overlapping lines
- arrows through boxes
- arrows covering labels

## Required Flow

### User Access

Users → DNS  
label: DNS lookup

DNS → CDN  
label: Routes traffic

CDN → Marketing Website  
label: Serves site

Marketing Website → Authentication  
label: Authenticates

### Authentication to Apps

Authentication → Business Dashboard  
label: Auth

Authentication → Admin Dashboard  
label: Auth

### Application to API

Business Dashboard → Application API / BFF  
label: API request

Admin Dashboard → Application API / BFF  
label: API request

Do not connect Business Dashboard directly to Admin Dashboard.

### API to Backend

Application API / BFF → Business Services  
label: Forwards request

### Backend Jobs

Business Services → Background Jobs  
label: Sends job

Background Jobs → Business Services  
label: Processes job  
line type: dashed

### Backend to Data

Business Services → Relational Database  
label: Reads/Writes

Business Services → Object/File Storage  
label: Reads/Writes

Business Services → Application Audit Logs  
label: Writes logs

### Backend to External Services

Business Services → Third-Party APIs / External Services  
label: Calls external services

### Backend to Operations

Business Services → Secrets Management  
label: Retrieves secrets

Application API / BFF → Monitoring  
label: Monitoring feeds  
line type: dashed

Business Services → Monitoring  
label: Monitoring feeds  
line type: dashed

## Standard Logical Names

Always show the logical component name first, then the provider implementation as a subtitle.

Examples:

Application API / BFF  
(AWS API Gateway)

Application API / BFF  
(Azure Container Apps)

Application API / BFF  
(Google Cloud Run)

Application API / BFF  
(Cloudflare Workers)

Application API / BFF  
(Railway Service)

## Startup Diagram Exclusions

Do not include:

- VPC
- VNet
- subnets
- NAT Gateway
- WAF
- load balancers
- Kubernetes
- EKS
- AKS
- GKE
- private endpoints
- service mesh
- multi-region design
- disaster recovery topology
- enterprise SIEM/SOC services
- backup services
- cloud account activity services
- separate IAM boxes
- cost tables

These belong in future production or enterprise diagrams.

## Approved Diagram Status

- Base Architecture v1.0: Approved
- AWS Startup Architecture v1.0: Approved
- Azure Startup Architecture v1.0: Candidate until regenerated/reviewed from this spec
- Google Cloud Startup Architecture v1.0: Candidate until regenerated/reviewed from this spec
- Cloudflare + Supabase Startup Architecture v1.0: Candidate until regenerated/reviewed from this spec
- Railway + External Services Startup Architecture v1.0: Candidate until regenerated/reviewed from this spec
