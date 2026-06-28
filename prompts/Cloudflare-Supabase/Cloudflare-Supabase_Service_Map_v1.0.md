# CLOUDFLARE + SUPABASE STARTUP ARCHITECTURE — Service Map

Status: Candidate v1.0

Simple split-topology implementation

| Logical Component | Provider Implementation |
|---|---|
| DNS | Cloudflare DNS |
| CDN | Cloudflare CDN |
| Marketing Website | Cloudflare Pages — Marketing Website |
| Authentication | Supabase Auth |
| Business Dashboard | Cloudflare Pages — Business Dashboard |
| Application API / BFF | Application API / BFF — Cloudflare Workers |
| Admin Dashboard | Cloudflare Pages — Admin Dashboard |
| Business Services | Cloudflare Workers / Supabase Edge Functions |
| Background Jobs | Supabase Jobs / Queues |
| Relational Database | Supabase Postgres |
| Object Storage | Supabase Storage |
| Application Audit Logs | Application Audit Logs — Supabase Postgres |
| Monitoring | Cloudflare Analytics + Supabase Logs |
| Secrets Management | Cloudflare Worker Secrets / Supabase Secrets |
