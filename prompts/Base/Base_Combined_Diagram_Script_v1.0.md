# BASE STARTUP ARCHITECTURE — Vendor-Neutral SaaS Diagram

Status: Approved v1.0

Create a clean layered architecture diagram titled:

**BASE STARTUP ARCHITECTURE**

Subtitle:

**Vendor-neutral logical SaaS application architecture**

Use a clear left-to-right flow within each layer. All resources must be placed in their correct panels and spread across the full width to maintain balance and readability.

This diagram represents a simple, vendor-neutral SaaS architecture using common platform-agnostic components with minimal infrastructure complexity.

---

## Architecture Overview (Condensed Intent)

Construct a 6-layer architecture:

- **Layer 1 (User Access)**: Users -> DNS Service -> CDN -> Marketing Website -> Authentication
- **Layer 2 (Application)**: Authentication feeds Business and Admin dashboards -> both call Application API/BFF
- **Layer 3 (Backend)**: API/BFF -> Business Services -> Job Queue with asynchronous dashed return
- **Layer 4 (Data)**: Business Services -> Relational Database/PostgreSQL, Object Storage, and Application Audit Logs
- **Layer 5 (External Services)**: Single grouped services box (Stripe, Postmark, Lulu, RunPod)
- **Layer 6 (Operations)**: Monitoring + Secrets Management with dashed monitoring feeds

Dashed lines must be used **only** for:
- Asynchronous job processing
- Monitoring feeds

---

## Layer 1 — User Access

Create a panel labeled:

**Layer 1 — User Access**

Place the following boxes from left to right:

1. **Users**
2. **DNS Service**
3. **CDN**
4. **Marketing Website**
5. **Authentication**

Add these arrows:

- **Users → DNS Service** labeled `DNS lookup`
- **DNS Service → CDN** labeled `Routes traffic`
- **CDN → Marketing Website** labeled `Serves site`
- **Marketing Website → Authentication** labeled `Authenticates`

---

## Layer 2 — Application

Create a panel labeled:

**Layer 2 — Application**

Place the following boxes from left to right:

1. **Business Dashboard**
2. **Application API / BFF**
3. **Admin Dashboard**

Add these arrows:

- **Authentication → Business Dashboard** labeled `Auth`
- **Authentication → Admin Dashboard** labeled `Auth`
- **Business Dashboard → Application API / BFF** labeled `API request`
- **Admin Dashboard → Application API / BFF** labeled `API request`

Important:

- Do **not** connect the Business Dashboard directly to the Admin Dashboard.
- Both dashboards must independently connect to the API/BFF.

---

## Layer 3 — Backend

Create a panel labeled:

**Layer 3 — Backend**

Place the following boxes from left to right:

1. **Business Services**
2. **Job Queue**

Add these arrows:

- **Application API / BFF → Business Services** labeled `Forwards request`
- **Business Services → Job Queue** labeled `Sends job`
- **Job Queue → Business Services** labeled `Processes job`

Use a **dashed line** for the return path from Job Queue to Business Services to indicate asynchronous processing.

---

## Layer 4 — Data

Create a panel labeled:

**Layer 4 — Data**

Place the following boxes from left to right:

1. **Relational Database / PostgreSQL**
2. **Object Storage**
3. **Application Audit Logs**

Add these arrows:

- **Business Services → Relational Database / PostgreSQL** labeled `Reads/Writes`
- **Business Services → Object Storage** labeled `Reads/Writes`
- **Business Services → Application Audit Logs** labeled `Writes logs`

The audit logs should appear as a separate logical component.

---

## Layer 5 — External Services

Create a panel labeled:

**Layer 5 — External Services**

Create one single wide box labeled:

**Third-Party APIs / External Services**  
Stripe • Postmark • Lulu • RunPod

Add this arrow:

- **Business Services → Third-Party APIs / External Services** labeled `Calls external services`

Important:

- Do **not** create separate hosted API boxes for Stripe, Postmark, Lulu, or RunPod.
- These services must appear only inside the single grouped box.

---

## Layer 6 — Operations

Create a panel labeled:

**Layer 6 — Operations**

Place the following boxes from left to right:

1. **Monitoring**
2. **Secrets Management**

Add these arrows:

- **Business Services → Secrets Management** labeled `Retrieves secrets`
- **Application API / BFF → Monitoring** labeled `Monitoring feeds`
- **Business Services → Monitoring** labeled `Monitoring feeds`

Use **dashed lines** for all monitoring feed arrows.

---

## Required Exclusions

Do **not** add any of the following:

- VPC / VNet
- Subnets
- NAT Gateway
- WAF
- Load balancers
- Kubernetes
- Private endpoints
- Service mesh
- Multi-region architecture
- Disaster recovery
- Account activity services
- Backup services
- Scorecards
- Side panels
- Cost summaries
- Additional infrastructure layers not explicitly listed

---

## Diagram Style Requirements

Use a clean, modern cloud architecture style.

Ensure:

- Each layer is visually distinct.
- All resources stay within their respective panels.
- Elements are evenly distributed across each layer.
- Arrows are clearly labeled.
- Dashed arrows are used only where specified.
- The diagram remains simple, clean, and vendor-neutral.
- No additional components are introduced.

---

## Architecture Intent Summary

This diagram represents a vendor-neutral SaaS architecture:

- Users access the system via DNS and a CDN, which serves a marketing website.
- Authentication is handled separately and feeds into application dashboards.
- Business and Admin dashboards independently interact with a central API/BFF.
- Business logic is handled in backend services.
- A job queue enables asynchronous processing.
- Data is stored in a relational database and object storage.
- Audit logs are captured in a dedicated logging component.
- External services such as Stripe, Postmark, Lulu, and RunPod are grouped as third-party dependencies.
- Monitoring provides observability, and secrets management secures sensitive information.

The overall design emphasizes simplicity, portability, and minimal assumptions about cloud provider implementations.
