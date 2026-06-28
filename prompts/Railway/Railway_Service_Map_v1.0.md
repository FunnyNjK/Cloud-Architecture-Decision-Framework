# RAILWAY + EXTERNAL SERVICES STARTUP ARCHITECTURE — Service Map

Status: Candidate v1.0

Simple Railway-centered implementation with external auth and object storage

| Logical Component | Provider Implementation |
|---|---|
| DNS | Custom DNS |
| CDN | Optional External CDN — Cloudflare or similar |
| Marketing Website | Railway App — Marketing Website |
| Authentication | External Auth — Clerk / Auth0 / Supabase Auth |
| Business Dashboard | Railway App — Business Dashboard |
| Application API / BFF | Application API / BFF — Railway Service |
| Admin Dashboard | Railway App — Admin Dashboard |
| Business Services | Railway Service — Business Services |
| Background Jobs | Railway Worker / Cron |
| Relational Database | Railway PostgreSQL |
| Object Storage | External Object Storage — Cloudflare R2 / Amazon S3 / Backblaze B2 |
| Application Audit Logs | Application Audit Logs — PostgreSQL |
| Monitoring | Railway Logs / Metrics |
| Secrets Management | Railway Variables |
