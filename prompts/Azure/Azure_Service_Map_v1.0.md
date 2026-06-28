# AZURE STARTUP ARCHITECTURE — Service Map

Status: Candidate v1.0

Simple and cost-conscious Azure implementation

| Logical Component | Provider Implementation |
|---|---|
| DNS | Azure DNS |
| CDN | Azure Front Door / CDN |
| Marketing Website | Azure Static Web Apps — Marketing Website |
| Authentication | Microsoft Entra External ID |
| Business Dashboard | Azure Static Web Apps — Business Dashboard |
| Application API / BFF | Application API / BFF — Azure Container Apps |
| Admin Dashboard | Azure Static Web Apps — Admin Dashboard |
| Business Services | Azure Container Apps — Business Services |
| Background Jobs | Azure Service Bus |
| Relational Database | Azure Database for PostgreSQL |
| Object Storage | Azure Blob Storage |
| Application Audit Logs | Application Audit Logs — PostgreSQL or Blob Storage |
| Monitoring | Azure Monitor / Application Insights |
| Secrets Management | Azure Key Vault |
