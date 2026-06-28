# AWS STARTUP ARCHITECTURE — Diagram Script

Status: Approved v1.0

Use `prompts/MASTER_Diagram_Specification_v1.0.md` as the source of truth.

## Title

AWS STARTUP ARCHITECTURE

Subtitle: Simple and cost-conscious AWS implementation

## Layer 1 — User Access

Boxes left to right:

1. Users
2. Route 53
3. CloudFront
4. S3 Marketing Website
5. Amazon Cognito

Arrows:

- Users → Route 53 labeled `DNS lookup`
- Route 53 → CloudFront labeled `Routes traffic`
- CloudFront → S3 Marketing Website labeled `Serves site`
- S3 Marketing Website → Amazon Cognito labeled `Authenticates`

## Layer 2 — Application

Boxes left to right:

1. Amplify Hosting — Business Dashboard
2. Application API / BFF — AWS API Gateway
3. Amplify Hosting — Admin Dashboard

Arrows:

- Amazon Cognito → Amplify Hosting — Business Dashboard labeled `Auth`
- Amazon Cognito → Amplify Hosting — Admin Dashboard labeled `Auth`
- Amplify Hosting — Business Dashboard → Application API / BFF — AWS API Gateway labeled `API request`
- Amplify Hosting — Admin Dashboard → Application API / BFF — AWS API Gateway labeled `API request`

Do not connect Business Dashboard directly to Admin Dashboard.

## Layer 3 — Backend

Boxes left to right:

1. ECS Fargate
2. SQS

Arrows:

- Application API / BFF — AWS API Gateway → ECS Fargate labeled `Forwards request`
- ECS Fargate → SQS labeled `Sends job`
- SQS → ECS Fargate labeled `Processes job` using dashed line

## Layer 4 — Data

Boxes left to right:

1. RDS PostgreSQL
2. S3 File Storage
3. Application Audit Logs — RDS or S3

Arrows:

- ECS Fargate → RDS PostgreSQL labeled `Reads/Writes`
- ECS Fargate → S3 File Storage labeled `Reads/Writes`
- ECS Fargate → Application Audit Logs — RDS or S3 labeled `Writes logs`

## Layer 5 — External Services

Single wide box:

Third-Party APIs / External Services  
Stripe • Postmark • Lulu • RunPod

Arrow:

- ECS Fargate → Third-Party APIs / External Services labeled `Calls external services`

Do not create separate hosted API boxes for Stripe, Postmark, Lulu, or RunPod.

## Layer 6 — Operations

Boxes left to right:

1. CloudWatch
2. Secrets Manager

Arrows:

- ECS Fargate → Secrets Manager labeled `Retrieves secrets`
- Application API / BFF — AWS API Gateway → CloudWatch labeled `Monitoring feeds` using dashed line
- ECS Fargate → CloudWatch labeled `Monitoring feeds` using dashed line

## Required Exclusions

Do not add:

- VPC/VNet
- subnets
- NAT Gateway
- WAF
- load balancers
- Kubernetes
- private endpoints
- service mesh
- multi-region
- disaster recovery
- account activity services
- backup services
- scorecards
- side panels
- cost summaries

## Ensure

- All resources are inside the correct panels
- All resources in each panel are spread out to use all the width of the panels
