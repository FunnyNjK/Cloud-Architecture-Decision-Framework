# GOOGLE CLOUD STARTUP ARCHITECTURE — Service Map

Status: Candidate v1.0

Simple and cost-conscious Google Cloud implementation

| Logical Component | Provider Implementation |
|---|---|
| DNS | Cloud DNS |
| CDN | Cloud CDN |
| Marketing Website | Firebase Hosting — Marketing Website |
| Authentication | Identity Platform |
| Business Dashboard | Firebase Hosting — Business Dashboard |
| Application API / BFF | Application API / BFF — Cloud Run |
| Admin Dashboard | Firebase Hosting — Admin Dashboard |
| Business Services | Cloud Run — Business Services |
| Background Jobs | Pub/Sub |
| Relational Database | Cloud SQL for PostgreSQL |
| Object Storage | Cloud Storage |
| Application Audit Logs | Application Audit Logs — Cloud SQL or Cloud Storage |
| Monitoring | Cloud Monitoring / Cloud Logging |
| Secrets Management | Secret Manager |
