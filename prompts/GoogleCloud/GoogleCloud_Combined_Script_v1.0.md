# GOOGLE CLOUD STARTUP ARCHITECTURE — Diagram

Status: Candidate v1.0

Create a clean layered architecture diagram titled:

**GOOGLE CLOUD STARTUP ARCHITECTURE**

Subtitle:

**Simple and cost-conscious Google Cloud implementation**

This diagram represents a startup-friendly Google Cloud architecture using managed services, minimal infrastructure complexity, and avoiding unnecessary enterprise patterns.

Use a **left-to-right flow within each layer**. All resources must be placed within their correct panels and evenly distributed across the width.

---

## Architecture Overview (Condensed Intent)

Construct a 6-layer architecture:

- **Layer 1 (User Access)**: Users → Cloud DNS → Cloud CDN → Firebase Hosting (Marketing) → Identity Platform  
- **Layer 2 (Application)**: Identity Platform → Business & Admin Dashboards → Cloud Run (BFF)  
- **Layer 3 (Backend)**: Cloud Run → Business Services → Pub/Sub with asynchronous dashed return  
- **Layer 4 (Data)**: Business Services → PostgreSQL, Cloud Storage, and Audit Logs  
- **Layer 5 (External Services)**: Single grouped services box (Stripe, Postmark, Lulu, RunPod)  
- **Layer 6 (Operations)**: Monitoring/Logging + Secret Manager with dashed monitoring feeds  

Dashed lines must be used **only** for:
- Asynchronous job processing  
- Monitoring feeds  

---

## Layer 1 — User Access

Create a panel labeled:

**Layer 1 — User Access**

Place boxes left to right:

1. **Users**  
2. **Cloud DNS**  
3. **Cloud CDN**  
4. **Firebase Hosting — Marketing Website**  
5. **Identity Platform**

Add arrows:

- **Users → Cloud DNS** labeled `DNS lookup`
- **Cloud DNS → Cloud CDN** labeled `Routes traffic`
- **Cloud CDN → Firebase Hosting — Marketing Website** labeled `Serves site`
- **Firebase Hosting — Marketing Website → Identity Platform** labeled `Authenticates`

---

## Layer 2 — Application

Create a panel labeled:

**Layer 2 — Application**

Place boxes left to right:

1. **Firebase Hosting — Business Dashboard**  
2. **Application API / BFF — Cloud Run**  
3. **Firebase Hosting — Admin Dashboard**

Add arrows:

- **Identity Platform → Firebase Hosting — Business Dashboard** labeled `Auth`
- **Identity Platform → Firebase Hosting — Admin Dashboard** labeled `Auth`
- **Firebase Hosting — Business Dashboard → Application API / BFF — Cloud Run** labeled `API request`
- **Firebase Hosting — Admin Dashboard → Application API / BFF — Cloud Run** labeled `API request`

Constraints:

- Do **not** connect Business Dashboard directly to Admin Dashboard  
- Both dashboards must connect independently to Cloud Run (BFF)  

---

## Layer 3 — Backend

Create a panel labeled:

**Layer 3 — Backend**

Place boxes left to right:

1. **Cloud Run — Business Services**  
2. **Pub/Sub**

Add arrows:

- **Application API / BFF — Cloud Run → Cloud Run — Business Services** labeled `Forwards request`
- **Cloud Run — Business Services → Pub/Sub** labeled `Sends job`
- **Pub/Sub → Cloud Run — Business Services** labeled `Processes job`

Use a **dashed line** for the return path to indicate asynchronous processing.

---

## Layer 4 — Data

Create a panel labeled:

**Layer 4 — Data**

Place boxes left to right:

1. **Cloud SQL for PostgreSQL**  
2. **Cloud Storage**  
3. **Application Audit Logs — Cloud SQL or Cloud Storage**

Add arrows:

- **Cloud Run — Business Services → Cloud SQL for PostgreSQL** labeled `Reads/Writes`
- **Cloud Run — Business Services → Cloud Storage** labeled `Reads/Writes`
- **Cloud Run — Business Services → Application Audit Logs — Cloud SQL or Cloud Storage** labeled `Writes logs`

Important:

- Audit logs must remain a **separate logical component**

---

## Layer 5 — External Services

Create a panel labeled:

**Layer 5 — External Services**

Create a **single wide box** labeled:

**Third-Party APIs / External Services**  
Stripe • Postmark • Lulu • RunPod

Add this arrow:

- **Cloud Run — Business Services → Third-Party APIs / External Services** labeled `Calls external services`

Constraints:

- Do **not** create separate boxes for Stripe, Postmark, Lulu, or RunPod  
- These must remain grouped in a single container  

---

## Layer 6 — Operations

Create a panel labeled:

**Layer 6 — Operations**

Place boxes left to right:

1. **Cloud Monitoring / Cloud Logging**  
2. **Secret Manager**

Add arrows:

- **Cloud Run — Business Services → Secret Manager** labeled `Retrieves secrets`
- **Application API / BFF — Cloud Run → Cloud Monitoring / Cloud Logging** labeled `Monitoring feeds`
- **Cloud Run — Business Services → Cloud Monitoring / Cloud Logging** labeled `Monitoring feeds`

Use **dashed lines** for all monitoring feed arrows.

---

## Required Exclusions

Do **not** include:

- VPC / VNet  
- Subnets  
- NAT Gateway  
- WAF  
- Load balancers  
- Kubernetes / GKE  
- Private endpoints  
- Service mesh  
- Multi-region architecture  
- Disaster recovery  
- Backup services  
- Account activity services  
- Scorecards  
- Side panels  
- Cost summaries  
- Any additional infrastructure not explicitly defined  

---

## Diagram Style Requirements

Ensure the diagram:

- Uses clearly separated layer panels  
- Maintains left-to-right logical flow  
- Distributes components evenly within each layer  
- Uses clearly labeled arrows  
- Uses dashed lines **only where explicitly specified**  
- Remains simple, clean, and startup-friendly  
- Does **not introduce inferred infrastructure or components**  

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