# AZURE STARTUP ARCHITECTURE — Diagram Script

Status: Candidate v1.0

Use `prompts/MASTER_Diagram_Specification_v1.0.md` as the source of truth.

## Title

AZURE STARTUP ARCHITECTURE

Subtitle: Simple and cost-conscious Azure implementation

## Layer 1 — User Access

Boxes left to right:

1. Users
2. Azure DNS
3. Azure Front Door / CDN
4. Azure Static Web Apps — Marketing Website
5. Microsoft Entra External ID

Arrows:

- Users → Azure DNS labeled `DNS lookup`
- Azure DNS → Azure Front Door / CDN labeled `Routes traffic`
- Azure Front Door / CDN → Azure Static Web Apps — Marketing Website labeled `Serves site`
- Azure Static Web Apps — Marketing Website → Microsoft Entra External ID labeled `Authenticates`

## Layer 2 — Application

Boxes left to right:

1. Azure Static Web Apps — Business Dashboard
2. Application API / BFF — Azure Container Apps
3. Azure Static Web Apps — Admin Dashboard

Arrows:

- Microsoft Entra External ID → Azure Static Web Apps — Business Dashboard labeled `Auth`
- Microsoft Entra External ID → Azure Static Web Apps — Admin Dashboard labeled `Auth`
- Azure Static Web Apps — Business Dashboard → Application API / BFF — Azure Container Apps labeled `API request`
- Azure Static Web Apps — Admin Dashboard → Application API / BFF — Azure Container Apps labeled `API request`

Do not connect Business Dashboard directly to Admin Dashboard.

## Layer 3 — Backend

Boxes left to right:

1. Azure Container Apps — Business Services
2. Azure Service Bus

Arrows:

- Application API / BFF — Azure Container Apps → Azure Container Apps — Business Services labeled `Forwards request`
- Azure Container Apps — Business Services → Azure Service Bus labeled `Sends job`
- Azure Service Bus → Azure Container Apps — Business Services labeled `Processes job` using dashed line

## Layer 4 — Data

Boxes left to right:

1. Azure Database for PostgreSQL
2. Azure Blob Storage
3. Application Audit Logs — PostgreSQL or Blob Storage

Arrows:

- Azure Container Apps — Business Services → Azure Database for PostgreSQL labeled `Reads/Writes`
- Azure Container Apps — Business Services → Azure Blob Storage labeled `Reads/Writes`
- Azure Container Apps — Business Services → Application Audit Logs — PostgreSQL or Blob Storage labeled `Writes logs`

## Layer 5 — External Services

Single wide box:

Third-Party APIs / External Services  
Stripe • Postmark • Lulu • RunPod

Arrow:

- Azure Container Apps — Business Services → Third-Party APIs / External Services labeled `Calls external services`

Do not create separate hosted API boxes for Stripe, Postmark, Lulu, or RunPod.

## Layer 6 — Operations

Boxes left to right:

1. Azure Monitor / Application Insights
2. Azure Key Vault

Arrows:

- Azure Container Apps — Business Services → Azure Key Vault labeled `Retrieves secrets`
- Application API / BFF — Azure Container Apps → Azure Monitor / Application Insights labeled `Monitoring feeds` using dashed line
- Azure Container Apps — Business Services → Azure Monitor / Application Insights labeled `Monitoring feeds` using dashed line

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
