# AWS Startup Architecture Notes

Status: Approved conceptually.

AWS service mapping:

- DNS: Route 53
- CDN: CloudFront
- Marketing website: S3 static website
- Authentication: Amazon Cognito
- Business dashboard: Amplify Hosting
- Admin dashboard: Amplify Hosting
- Application API / BFF: API Gateway or direct backend API, depending on cost/complexity
- Business services: ECS Fargate
- Background jobs: SQS
- Database: RDS PostgreSQL
- File storage: S3
- AI services: Amazon Bedrock
- Notifications: SNS or external email provider
- Secrets: AWS Secrets Manager
- Monitoring: CloudWatch
- AWS account activity: CloudTrail

Startup exclusions:

- VPC/subnet diagram
- NAT Gateway
- WAF
- EKS
- EC2 fleets
- Load balancers
- Multi-region
