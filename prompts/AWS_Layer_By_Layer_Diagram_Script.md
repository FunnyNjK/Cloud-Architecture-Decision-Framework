# AWS STARTUP ARCHITECTURE — Layer-by-Layer Diagram Script

## Global Diagram Rules

Use the same exact six-layer layout for every provider:

1. User Access
2. Application
3. Backend
4. Data
5. External Services
6. Operations

Arrow rules:
- Solid arrows = normal application flow.
- Dashed arrows = monitoring, async job processing, or non-primary flow.
- Use elbow connectors with 90-degree turns.
- Avoid diagonal lines.
- Avoid curved lines.
- Avoid overlapping arrows.
- Do not draw arrows through boxes.
- Keep arrows labeled.
- Use the same box positions across all provider diagrams.
- Do not add side panels, mini comparison diagrams, notes boxes, assumptions boxes, or extra services.
- Do not add enterprise networking such as VPCs, VNets, subnets, WAF, NAT, Kubernetes, service mesh, private endpoints, or multi-region.


## Part 1 — Layer 1: User Access

Create Layer 1 named "1. USER ACCESS".

Boxes in order from left to right:
1. Users
2. Route 53
3. CloudFront
4. S3 Marketing Website
5. Amazon Cognito

Arrows:
- Users → Route 53 labeled "DNS lookup"
- Route 53 → CloudFront labeled "Routes traffic"
- CloudFront → S3 Marketing Website labeled "Serves site"
- S3 Marketing Website → Amazon Cognito labeled "Authenticates"

## Part 2 — Layer 2: Application

Create Layer 2 named "2. APPLICATION".

Boxes in order from left to right:
1. Amplify Hosting - Business Dashboard
2. API / BFF, API Gateway optional
3. Amplify Hosting - Admin Dashboard

Arrows:
- Amazon Cognito → Amplify Hosting - Business Dashboard labeled "Auth"
- Amazon Cognito → Amplify Hosting - Admin Dashboard labeled "Auth"
- Amplify Hosting - Business Dashboard → API / BFF, API Gateway optional labeled "API request"
- Amplify Hosting - Admin Dashboard → API / BFF, API Gateway optional labeled "API request"

Do not connect Business Dashboard directly to Admin Dashboard.

## Part 3 — Layer 3: Backend

Create Layer 3 named "3. BACKEND".

Boxes:
1. ECS Fargate
2. SQS

Arrows:
- API / BFF, API Gateway optional → ECS Fargate labeled "Forwards request"
- ECS Fargate → SQS labeled "Sends job"
- SQS → ECS Fargate labeled "Processes job" using dashed line

## Part 4 — Layer 4: Data

Create Layer 4 named "4. DATA".

Boxes:
1. RDS PostgreSQL
2. S3 File Storage
3. Application Audit Logs in RDS or S3

Arrows:
- ECS Fargate → RDS PostgreSQL labeled "Reads/Writes"
- ECS Fargate → S3 File Storage labeled "Reads/Writes"
- ECS Fargate → Application Audit Logs in RDS or S3 labeled "Writes logs"

## Part 5 — Layer 5: External Services

Create Layer 5 named "5. EXTERNAL SERVICES".

Single wide box:
- Third-Party APIs / External Services
  - Stripe
  - Postmark
  - Lulu
  - RunPod

Arrow:
- ECS Fargate → Third-Party APIs / External Services labeled "Calls external services"

Do not create separate hosted API boxes for Stripe, Postmark, Lulu, or RunPod.

## Part 6 — Layer 6: Operations

Create Layer 6 named "6. OPERATIONS".

Boxes:
1. CloudWatch
2. Secrets Manager

Arrows:
- ECS Fargate → Secrets Manager labeled "Retrieves secrets"
- API / BFF, API Gateway optional → CloudWatch labeled "Monitoring feeds" using dashed line
- ECS Fargate → CloudWatch labeled "Monitoring feeds" using dashed line

Do not add extra operations services unless explicitly requested.
