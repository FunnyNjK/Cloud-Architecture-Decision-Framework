# AZURE STARTUP ARCHITECTURE — Cost-Conscious Implementation Diagram

Status: Candidate v1.0

Create a clean layered architecture diagram titled:

**AZURE STARTUP ARCHITECTURE**

Subtitle:

**Simple and cost-conscious Azure implementation**

Use a clear left-to-right flow within each layer. Resources must be placed inside their correct layer panels. Spread the resources in each panel across the full available width so the diagram feels balanced and uncluttered.

The diagram should show a practical Azure startup architecture using managed services, minimal infrastructure complexity, and no enterprise-scale networking additions.

---

## Architecture Overview (Condensed Intent)

Construct a 6-layer architecture:

- **Layer 1 (User Access)**: Users -> Azure DNS -> Azure Front Door/CDN -> Azure Static Web Apps (Marketing) -> Microsoft Entra External ID
- **Layer 2 (Application)**: Entra External ID authenticates Business and Admin dashboards -> both call Azure Container Apps (API/BFF)
- **Layer 3 (Backend)**: API/BFF -> Azure Container Apps Business Services -> Azure Service Bus with asynchronous dashed return
- **Layer 4 (Data)**: Business Services -> Azure Database for PostgreSQL, Azure Blob Storage, and Audit Logs
- **Layer 5 (External Services)**: Single grouped services box (Stripe, Postmark, Lulu, RunPod)
- **Layer 6 (Operations)**: Azure Monitor/Application Insights + Azure Key Vault with dashed monitoring feeds

Dashed lines must be used **only** for:
- Asynchronous job processing
- Monitoring feeds

---

## Layer 1 — User Access

Create a panel labeled:

**Layer 1 — User Access**

Place the following boxes from left to right:

1. **Users**
2. **Azure DNS**
3. **Azure Front Door / CDN**
4. **Azure Static Web Apps — Marketing Website**
5. **Microsoft Entra External ID**

Add these arrows:

- **Users → Azure DNS** labeled `DNS lookup`
- **Azure DNS → Azure Front Door / CDN** labeled `Routes traffic`
- **Azure Front Door / CDN → Azure Static Web Apps — Marketing Website** labeled `Serves site`
- **Azure Static Web Apps — Marketing Website → Microsoft Entra External ID** labeled `Authenticates`

---

## Layer 2 — Application

Create a panel labeled:

**Layer 2 — Application**

Place the following boxes from left to right:

1. **Azure Static Web Apps — Business Dashboard**
2. **Application API / BFF — Azure Container Apps**
3. **Azure Static Web Apps — Admin Dashboard**

Add these arrows:

- **Microsoft Entra External ID → Azure Static Web Apps — Business Dashboard** labeled `Auth`
- **Microsoft Entra External ID → Azure Static Web Apps — Admin Dashboard** labeled `Auth`
- **Azure Static Web Apps — Business Dashboard → Application API / BFF — Azure Container Apps** labeled `API request`
- **Azure Static Web Apps — Admin Dashboard → Application API / BFF — Azure Container Apps** labeled `API request`

Important:

- Do **not** connect the Business Dashboard directly to the Admin Dashboard.
- The Business Dashboard and Admin Dashboard should both connect independently to the API/BFF.

---

## Layer 3 — Backend

Create a panel labeled:

**Layer 3 — Backend**

Place the following boxes from left to right:

1. **Azure Container Apps — Business Services**
2. **Azure Service Bus**

Add these arrows:

- **Application API / BFF — Azure Container Apps → Azure Container Apps — Business Services** labeled `Forwards request`
- **Azure Container Apps — Business Services → Azure Service Bus** labeled `Sends job`
- **Azure Service Bus → Azure Container Apps — Business Services** labeled `Processes job`

Use a **dashed line** for the return processing path from Azure Service Bus to Azure Container Apps — Business Services.

---

## Layer 4 — Data

Create a panel labeled:

**Layer 4 — Data**

Place the following boxes from left to right:

1. **Azure Database for PostgreSQL**
2. **Azure Blob Storage**
3. **Application Audit Logs — PostgreSQL or Blob Storage**

Add these arrows:

- **Azure Container Apps — Business Services → Azure Database for PostgreSQL** labeled `Reads/Writes`
- **Azure Container Apps — Business Services → Azure Blob Storage** labeled `Reads/Writes`
- **Azure Container Apps — Business Services → Application Audit Logs — PostgreSQL or Blob Storage** labeled `Writes logs`

The audit logs should remain a separate logical box, but they may visually indicate that logs can be stored in PostgreSQL or Blob Storage.

---

## Layer 5 — External Services

Create a panel labeled:

**Layer 5 — External Services**

Create one single wide box labeled:

**Third-Party APIs / External Services**  
Stripe • Postmark • Lulu • RunPod

Add this arrow:

- **Azure Container Apps — Business Services → Third-Party APIs / External Services** labeled `Calls external services`

Important:

- Do **not** create separate hosted API boxes for Stripe, Postmark, Lulu, or RunPod.
- These should appear only as names inside the single third-party services box.

---

## Layer 6 — Operations

Create a panel labeled:

**Layer 6 — Operations**

Place the following boxes from left to right:

1. **Azure Monitor / Application Insights**
2. **Azure Key Vault**

Add these arrows:

- **Azure Container Apps — Business Services → Azure Key Vault** labeled `Retrieves secrets`
- **Application API / BFF — Azure Container Apps → Azure Monitor / Application Insights** labeled `Monitoring feeds`
- **Azure Container Apps — Business Services → Azure Monitor / Application Insights** labeled `Monitoring feeds`

Use **dashed lines** for all monitoring feed arrows.

---

## Required Exclusions

Do **not** add any of the following:

- VPC
- VNet
- Subnets
- NAT Gateway
- WAF
- Load balancers
- Kubernetes
- AKS
- Private endpoints
- Service mesh
- Multi-region architecture
- Disaster recovery architecture
- Account activity services
- Backup services
- Scorecards
- Side panels
- Cost summaries
- Extra security appliances
- Extra orchestration layers

---

## Diagram Style Requirements

Use a clean cloud architecture style.

Ensure:

- Each layer is visually distinct.
- All resources are inside the correct panels.
- Resources in each panel are spread out across the available width.
- Arrows are clearly labeled.
- Dashed arrows are used only where specified.
- The diagram remains simple, startup-friendly, and cost-conscious.
- Do not add implied enterprise infrastructure unless explicitly requested.
- Do not add resources that are not listed in this prompt.

---

## Architecture Intent Summary

This diagram represents a cost-conscious Azure startup implementation:

- Static Web Apps host the marketing site and dashboard frontends.
- Microsoft Entra External ID handles user authentication.
- Azure Container Apps hosts the API/BFF and business services.
- Azure Service Bus supports asynchronous background processing.
- PostgreSQL and Blob Storage handle structured and file/object data.
- Audit logs are stored in PostgreSQL or Blob Storage.
- External providers such as Stripe, Postmark, Lulu, and RunPod are represented as third-party services.
- Azure Monitor/Application Insights provides observability.
- Azure Key Vault stores secrets.

The final diagram should emphasize simplicity, managed services, low operational overhead, and avoidance of unnecessary enterprise networking complexity.
