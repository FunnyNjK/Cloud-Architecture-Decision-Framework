# AWS STARTUP ARCHITECTURE — Service Map

Status: Approved v1.0

Simple and cost-conscious AWS implementation

| Logical Component | Provider Implementation |
|---|---|
| DNS | Route 53 |
| CDN | CloudFront |
| Marketing Website | S3 Marketing Website |
| Authentication | Amazon Cognito |
| Business Dashboard | Amplify Hosting — Business Dashboard |
| Application API / BFF | Application API / BFF — AWS API Gateway |
| Admin Dashboard | Amplify Hosting — Admin Dashboard |
| Business Services | ECS Fargate |
| Background Jobs | SQS |
| Relational Database | RDS PostgreSQL |
| Object Storage | S3 File Storage |
| Application Audit Logs | Application Audit Logs — RDS or S3 |
| Monitoring | CloudWatch |
| Secrets Management | Secrets Manager |
