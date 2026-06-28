# CLOUDFLARE + SUPABASE STARTUP ARCHITECTURE — Diagram

Status: Candidate v1.0

Create a clean layered architecture diagram titled:

**CLOUDFLARE + SUPABASE STARTUP ARCHITECTURE**

Subtitle:

**Simple split-topology implementation**

The diagram should show a practical Cloudflare + Supabase startup architecture using Cloudflare for edge/frontend capabilities and Supabase for backend/data services, with minimal infrastructure complexity and strong reliance on managed services.

Use a clear left-to-right flow within each layer. Resources must be placed inside their correct layer panels. Spread the resources in each panel across the full available width so the diagram feels balanced and uncluttered.

---

## Architecture Overview (Condensed Intent)

Construct a 6-layer architecture:

- **Layer 1 (User Access)**: Users → Cloudflare DNS → Cloudflare CDN → Cloudflare Pages (Marketing) → Supabase Auth  
- **Layer 2 (Application)**: Supabase Auth → Business & Admin Dashboards → Cloudflare Workers (BFF)  
- **Layer 3 (Backend)**: Workers → Edge Functions → Jobs/Queues with asynchronous dashed return  
- **Layer 4 (Data)**: Edge Functions → Postgres, Storage, and Audit Logs  
- **Layer 5 (External Services)**: Single grouped services box (Stripe, Postmark, Lulu, RunPod)  
- **Layer 6 (Operations)**: Analytics/Logs + Secrets with dashed monitoring feeds  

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
2. **Cloudflare DNS**  
3. **Cloudflare CDN**  
4. **Cloudflare Pages — Marketing Website**  
5. **Supabase Auth**

Add these arrows:

- **Users → Cloudflare DNS** labeled `DNS lookup`
- **Cloudflare DNS → Cloudflare CDN** labeled `Routes traffic`
- **Cloudflare CDN → Cloudflare Pages — Marketing Website** labeled `Serves site`
- **Cloudflare Pages — Marketing Website → Supabase Auth** labeled `Authenticates`

---

## Layer 2 — Application

Create a panel labeled:

**Layer 2 — Application**

Place the following boxes from left to right:

1. **Cloudflare Pages — Business Dashboard**  
2. **Application API / BFF — Cloudflare Workers**  
3. **Cloudflare Pages — Admin Dashboard**

Add these arrows:

- **Supabase Auth → Cloudflare Pages — Business Dashboard** labeled `Auth`
- **Supabase Auth → Cloudflare Pages — Admin Dashboard** labeled `Auth`
- **Cloudflare Pages — Business Dashboard → Application API / BFF — Cloudflare Workers** labeled `API request`
- **Cloudflare Pages — Admin Dashboard → Application API / BFF — Cloudflare Workers** labeled `API request`

Important:

- Do **not** connect Business Dashboard directly to Admin Dashboard  
- Both dashboards must connect independently to the API/BFF  

---

## Layer 3 — Backend

Create a panel labeled:

**Layer 3 — Backend**

Place the following boxes from left to right:

1. **Cloudflare Workers / Supabase Edge Functions**  
2. **Supabase Jobs / Queues**

Add these arrows:

- **Application API / BFF — Cloudflare Workers → Cloudflare Workers / Supabase Edge Functions** labeled `Forwards request`
- **Cloudflare Workers / Supabase Edge Functions → Supabase Jobs / Queues** labeled `Sends job`
- **Supabase Jobs / Queues → Cloudflare Workers / Supabase Edge Functions** labeled `Processes job`

Use a **dashed line** for the return processing path from Supabase Jobs / Queues to Cloudflare Workers / Supabase Edge Functions.

---

## Layer 4 — Data

Create a panel labeled:

**Layer 4 — Data**

Place the following boxes from left to right:

1. **Supabase Postgres**  
2. **Supabase Storage**  
3. **Application Audit Logs — Supabase Postgres**

Add these arrows:

- **Cloudflare Workers / Supabase Edge Functions → Supabase Postgres** labeled `Reads/Writes`
- **Cloudflare Workers / Supabase Edge Functions → Supabase Storage** labeled `Reads/Writes`
- **Cloudflare Workers / Supabase Edge Functions → Application Audit Logs — Supabase Postgres** labeled `Writes logs`

Important:

- Audit logs should remain a separate logical box.

---

## Layer 5 — External Services

Create a panel labeled:

**Layer 5 — External Services**

Create one single wide box labeled:

**Third-Party APIs / External Services**  
Stripe • Postmark • Lulu • RunPod

Add this arrow:

- **Cloudflare Workers / Supabase Edge Functions → Third-Party APIs / External Services** labeled `Calls external services`

Important:

- Do **not** create separate boxes for Stripe, Postmark, Lulu, or RunPod  
- These should appear only as names inside the single third-party services box  

---

## Layer 6 — Operations

Create a panel labeled:

**Layer 6 — Operations**

Place the following boxes from left to right:

1. **Cloudflare Analytics + Supabase Logs**  
2. **Cloudflare Worker Secrets / Supabase Secrets**

Add these arrows:

- **Cloudflare Workers / Supabase Edge Functions → Cloudflare Worker Secrets / Supabase Secrets** labeled `Retrieves secrets`
- **Application API / BFF — Cloudflare Workers → Cloudflare Analytics + Supabase Logs** labeled `Monitoring feeds`
- **Cloudflare Workers / Supabase Edge Functions → Cloudflare Analytics + Supabase Logs** labeled `Monitoring feeds`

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
- Private endpoints  
- Service mesh  
- Multi-region architecture  
- Disaster recovery  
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
- The diagram remains clean, minimal, and startup-friendly.
- Do not add implied enterprise infrastructure unless explicitly requested.
- Do not add resources that are not listed in this prompt.

---

## Architecture Intent Summary

This diagram represents a split Cloudflare + Supabase architecture:

- Cloudflare handles DNS, CDN, static hosting, and edge execution  
- Supabase handles authentication, database, storage, and logging  
- Business and Admin dashboards are served via Cloudflare Pages  
- A centralized Workers-based BFF handles API routing  
- Backend logic runs via Workers and/or Supabase Edge Functions  
- Supabase jobs/queues enable asynchronous processing  
- Data is stored in Postgres and object storage  
- Audit logs are stored in Postgres  
- External services are grouped into a single integration layer  
- Analytics/logs provide observability across both platforms  
- Secrets are managed across Cloudflare and Supabase environments  

The design emphasizes:

- Edge-first architecture  
- Minimal backend infrastructure  
- Managed services  
- Simplicity and cost efficiency  
