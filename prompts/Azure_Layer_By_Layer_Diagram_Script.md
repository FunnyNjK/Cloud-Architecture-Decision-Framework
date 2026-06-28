# AZURE STARTUP ARCHITECTURE — Layer-by-Layer Diagram Script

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
2. Azure DNS
3. Azure Front Door / CDN
4. Azure Static Web Apps - Marketing Website
5. Microsoft Entra External ID

Arrows:
- Users → Azure DNS labeled "DNS lookup"
- Azure DNS → Azure Front Door / CDN labeled "Routes traffic"
- Azure Front Door / CDN → Azure Static Web Apps - Marketing Website labeled "Serves site"
- Azure Static Web Apps - Marketing Website → Microsoft Entra External ID labeled "Authenticates"

## Part 2 — Layer 2: Application

Create Layer 2 named "2. APPLICATION".

Boxes in order from left to right:
1. Azure Static Web Apps - Business Dashboard
2. Azure Container Apps - Application API / BFF
3. Azure Static Web Apps - Admin Dashboard

Arrows:
- Microsoft Entra External ID → Azure Static Web Apps - Business Dashboard labeled "Auth"
- Microsoft Entra External ID → Azure Static Web Apps - Admin Dashboard labeled "Auth"
- Azure Static Web Apps - Business Dashboard → Azure Container Apps - Application API / BFF labeled "API request"
- Azure Static Web Apps - Admin Dashboard → Azure Container Apps - Application API / BFF labeled "API request"

Do not connect Business Dashboard directly to Admin Dashboard.

## Part 3 — Layer 3: Backend

Create Layer 3 named "3. BACKEND".

Boxes:
1. Azure Container Apps - Business Services
2. Azure Service Bus

Arrows:
- Azure Container Apps - Application API / BFF → Azure Container Apps - Business Services labeled "Forwards request"
- Azure Container Apps - Business Services → Azure Service Bus labeled "Sends job"
- Azure Service Bus → Azure Container Apps - Business Services labeled "Processes job" using dashed line

## Part 4 — Layer 4: Data

Create Layer 4 named "4. DATA".

Boxes:
1. Azure Database for PostgreSQL
2. Azure Blob Storage
3. Application Audit Logs in PostgreSQL or Blob

Arrows:
- Azure Container Apps - Business Services → Azure Database for PostgreSQL labeled "Reads/Writes"
- Azure Container Apps - Business Services → Azure Blob Storage labeled "Reads/Writes"
- Azure Container Apps - Business Services → Application Audit Logs in PostgreSQL or Blob labeled "Writes logs"

## Part 5 — Layer 5: External Services

Create Layer 5 named "5. EXTERNAL SERVICES".

Single wide box:
- Third-Party APIs / External Services
  - Stripe
  - Postmark
  - Lulu
  - RunPod

Arrow:
- Azure Container Apps - Business Services → Third-Party APIs / External Services labeled "Calls external services"

Do not create separate hosted API boxes for Stripe, Postmark, Lulu, or RunPod.

## Part 6 — Layer 6: Operations

Create Layer 6 named "6. OPERATIONS".

Boxes:
1. Azure Monitor / Application Insights
2. Azure Key Vault

Arrows:
- Azure Container Apps - Business Services → Azure Key Vault labeled "Retrieves secrets"
- Azure Container Apps - Application API / BFF → Azure Monitor / Application Insights labeled "Monitoring feeds" using dashed line
- Azure Container Apps - Business Services → Azure Monitor / Application Insights labeled "Monitoring feeds" using dashed line

Do not add extra operations services unless explicitly requested.
