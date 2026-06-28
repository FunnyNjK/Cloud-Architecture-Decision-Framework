# Base Architecture Notes

The base architecture is vendor-neutral and describes what the application does, not where it runs.

Core flow:

Customer → Marketing Website → Login / Register → Business Dashboard → Application API / BFF → Business Services → Data

Supporting services:

- Admin dashboard
- Background jobs
- File storage
- Application audit logs
- AI services
- Notifications
- Third-party integrations
- Monitoring
- Secrets/configuration management

The base architecture should not mention AWS, Azure, Google Cloud, Cloudflare, Supabase, Railway, VPCs, VNets, subnets, Kubernetes, or provider-specific services.
