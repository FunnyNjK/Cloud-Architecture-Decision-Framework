# GOOGLE CLOUD STARTUP ARCHITECTURE — Diagram

Status: Candidate v1.0

Create a clean layered architecture diagram titled:

**GOOGLE CLOUD STARTUP ARCHITECTURE**

Subtitle:

**Simple and cost-conscious Google Cloud implementation**

The diagram should show a practical Google Cloud startup architecture using managed services, minimal infrastructure complexity, and no enterprise-scale networking additions.

Use a clear left-to-right flow within each layer. Resources must be placed inside their correct layer panels. Spread the resources in each panel across the full available width so the diagram feels balanced and uncluttered.

---

## Architecture Overview (Condensed Intent)

Construct a 6-layer architecture:

- **Layer 1 (User Access)**: Users → Cloud DNS → Cloud CDN → Firebase Hosting (Marketing) → Identity Platform  
- **Layer 2 (Application)**: Identity Platform → Business & Admin Dashboards → Cloud Run (BFF)  
- **Layer 3 (Backend)**: Cloud Run → Business Services → Pub/Sub with asynchronous dashed return  
- **Layer 4 (Data)**: Business Services → PostgreSQL, Cloud Storage, and Audit Logs  
- **Layer 5 (External Services)**: Single grouped services box (Stripe, Postmark, Lulu, RunPod)  
- **Layer 6 (Operations)**: Monitoring/Logging + Secret Manager with dashed monitoring feeds  

Every arrow listed in this prompt must be rendered as a visible connector line between the named resources. Do not omit connector lines.

Dashed lines must be used **only** for:
- Asynchronous job processing  
- Monitoring feeds  

---

## Layer 1 — User Access

Create a panel labeled:

**Layer 1 — User Access**

Place the following boxes from left to right:

1. **Users**  
2. **Cloud DNS**  
3. **Cloud CDN**  
4. **Firebase Hosting — Marketing Website**  
5. **Identity Platform**

Add these arrows:

- **Users → Cloud DNS** labeled `DNS lookup`
- **Cloud DNS → Cloud CDN** labeled `Routes traffic`
- **Cloud CDN → Firebase Hosting — Marketing Website** labeled `Serves site`
- **Firebase Hosting — Marketing Website → Identity Platform** labeled `Authenticates`

---

## Layer 2 — Application

Create a panel labeled:

**Layer 2 — Application**

Place the following boxes from left to right:

1. **Firebase Hosting — Business Dashboard**  
2. **Application API / BFF — Cloud Run**  
3. **Firebase Hosting — Admin Dashboard**

Add these arrows:

- **Identity Platform → Firebase Hosting — Business Dashboard** labeled `Auth`
- **Identity Platform → Firebase Hosting — Admin Dashboard** labeled `Auth`
- **Firebase Hosting — Business Dashboard → Application API / BFF — Cloud Run** labeled `API request`
- **Firebase Hosting — Admin Dashboard → Application API / BFF — Cloud Run** labeled `API request`

Important:

- Do **not** connect Business Dashboard directly to Admin Dashboard  
- Both dashboards must connect independently to the API/BFF  

---

## Layer 3 — Backend

Create a panel labeled:

**Layer 3 — Backend**

Place the following boxes from left to right:

1. **Cloud Run — Business Services**  
2. **Pub/Sub**

Add these arrows:

- **Application API / BFF — Cloud Run → Cloud Run — Business Services** labeled `Forwards request`
- **Cloud Run — Business Services → Pub/Sub** labeled `Sends job`
- **Pub/Sub → Cloud Run — Business Services** labeled `Processes job`

Use a **dashed line** for the return processing path from Pub/Sub to Cloud Run — Business Services.

---

## Layer 4 — Data

Create a panel labeled:

**Layer 4 — Data**

Place the following boxes from left to right:

1. **Cloud SQL for PostgreSQL**  
2. **Cloud Storage**  
3. **Application Audit Logs — Cloud SQL or Cloud Storage**

Add these arrows:

- **Cloud Run — Business Services → Cloud SQL for PostgreSQL** labeled `Reads/Writes`
- **Cloud Run — Business Services → Cloud Storage** labeled `Reads/Writes`
- **Cloud Run — Business Services → Application Audit Logs — Cloud SQL or Cloud Storage** labeled `Writes logs`

Important:

- Audit logs should remain a separate logical box, but they may visually indicate that logs can be stored in Cloud SQL or Cloud Storage.

---

## Layer 5 — External Services

Create a panel labeled:

**Layer 5 — External Services**

Create one single wide box labeled:

**Third-Party APIs / External Services**  
Stripe • Postmark • Lulu • RunPod

Add this arrow:

- **Cloud Run — Business Services → Third-Party APIs / External Services** labeled `Calls external services`

Important:

- Do **not** create separate boxes for Stripe, Postmark, Lulu, or RunPod  
- These should appear only as names inside the single third-party services box  

---

## Layer 6 — Operations

Create a panel labeled:

**Layer 6 — Operations**

Place the following boxes from left to right:

1. **Cloud Monitoring / Cloud Logging**  
2. **Secret Manager**

Add these arrows:

- **Cloud Run — Business Services → Secret Manager** labeled `Retrieves secrets`
- **Application API / BFF — Cloud Run → Cloud Monitoring / Cloud Logging** labeled `Monitoring feeds`
- **Cloud Run — Business Services → Cloud Monitoring / Cloud Logging** labeled `Monitoring feeds`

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
- GKE  
- Private endpoints  
- Service mesh  
- Multi-region architecture  
- Disaster recovery architecture  
- Backup services  
- Account activity services  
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
- Every listed arrow is drawn as a visible connector line between resources.
- Arrows are clearly labeled.
- Dashed arrows are used only where specified.
- The diagram remains simple, startup-friendly, and cost-conscious.
- Do not add implied enterprise infrastructure unless explicitly requested.
- Do not add resources that are not listed in this prompt.

---

## Architecture Intent Summary

This diagram represents a cost-conscious Google Cloud startup architecture:

- Users access the system via Cloud DNS and Cloud CDN  
- Static content is served via Firebase Hosting  
- Identity Platform manages authentication across the application  
- Business and Admin dashboards operate independently via Cloud Run (BFF)  
- Backend logic is handled by Cloud Run services  
- Pub/Sub enables asynchronous job processing  
- Data is stored in Cloud SQL (PostgreSQL) and Cloud Storage  
- Audit logs are captured separately in Cloud SQL or Cloud Storage  
- External services are grouped into a single integration layer  
- Cloud Monitoring and Logging provide observability  
- Secret Manager secures application secrets  

The design emphasizes:

- Managed services  
- Low operational overhead  
- Clear separation of concerns  
- Simplicity and cost efficiency  
