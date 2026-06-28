# Railway + External Services Startup Architecture Notes

Status: Candidate for approval.

Railway is treated as a developer platform, not a full cloud provider replacement.

Service mapping:

- DNS: Custom DNS
- CDN: Optional external CDN, such as Cloudflare
- Marketing website: Railway hosted app
- Authentication: External Auth such as Clerk, Auth0, or Supabase Auth
- Business dashboard: Railway hosted app
- Admin dashboard: Railway hosted app
- Application API / BFF: Railway service
- Business services: Railway service
- Background jobs: Railway worker or cron service
- Database: Railway PostgreSQL
- File storage: External object storage such as Cloudflare R2, Amazon S3, or Backblaze B2
- Application audit logs: Railway PostgreSQL
- Monitoring: Railway logs and metrics
- Secrets: Railway variables
- External services: Stripe, Postmark, Lulu, RunPod

Important decision:
Railway should not be modeled as owning all infrastructure. It is best represented as Railway + external services.
