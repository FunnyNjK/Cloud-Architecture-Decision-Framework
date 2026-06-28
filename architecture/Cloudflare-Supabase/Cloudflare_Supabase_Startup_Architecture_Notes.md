# Cloudflare + Supabase Startup Architecture Notes

Status: Candidate for approval.

Service mapping:

- DNS: Cloudflare DNS
- CDN: Cloudflare CDN
- Marketing website: Cloudflare Pages
- Authentication: Supabase Auth
- Business dashboard: Cloudflare Pages
- Admin dashboard: Cloudflare Pages
- Application API / BFF: Cloudflare Workers
- Business services: Cloudflare Workers or Supabase Edge Functions
- Background jobs: Supabase jobs/queues or scheduled functions
- Database: Supabase Postgres
- File storage: Supabase Storage
- Application audit logs: Supabase Postgres
- Monitoring: Cloudflare Analytics + Supabase Logs
- Secrets: Cloudflare Worker secrets and Supabase secrets
- External services: Stripe, Postmark, Lulu, RunPod
