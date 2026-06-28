# Google Cloud Startup Architecture Notes

Status: Candidate for approval.

Google Cloud service mapping:

- DNS: Cloud DNS
- CDN: Cloud CDN
- Marketing website: Firebase Hosting
- Authentication: Identity Platform
- Business dashboard: Firebase Hosting
- Admin dashboard: Firebase Hosting
- Application API / BFF: Cloud Run
- Business services: Cloud Run
- Background jobs: Pub/Sub
- Database: Cloud SQL for PostgreSQL
- File storage: Cloud Storage
- Application audit logs: Cloud SQL or Cloud Storage
- Monitoring: Cloud Monitoring / Cloud Logging
- Secrets: Secret Manager
- External services: Stripe, Postmark, Lulu, RunPod

Startup exclusions:
- VPC diagrams
- Cloud NAT
- Kubernetes / GKE
- Load balancers
- Private Service Connect
- WAF / Cloud Armor
- Multi-region
