# AWS STARTUP ARCHITECTURE — Cost-Conscious Diagram

Status: Approved v1.0

Create a clean layered architecture diagram titled:

**AWS STARTUP ARCHITECTURE**

Subtitle:

**Simple and cost-conscious AWS implementation**

This diagram represents a startup-friendly AWS architecture using managed services, minimal infrastructure complexity, and avoiding unnecessary enterprise patterns.

Use a **left-to-right flow within each layer**. All resources must be placed within their correct panels and distributed evenly across the width for visual clarity.

---

## Architecture Overview (Condensed Intent)

Construct a 6-layer architecture:

- **Layer 1 (User Access)**: Users → Route 53 → CloudFront → S3 Marketing Website → Amazon Cognito  
- **Layer 2 (Application)**: Cognito authenticates Business and Admin dashboards → both call API Gateway (BFF)  
- **Layer 3 (Backend)**: API Gateway → ECS Fargate → SQS with asynchronous dashed return  
- **Layer 4 (Data)**: Fargate → RDS PostgreSQL, S3 File Storage, and Audit Logs (RDS or S3)  
- **Layer 5 (External Services)**: Single grouped services box (Stripe, Postmark, Lulu, RunPod)  
- **Layer 6 (Operations)**: Secrets Manager + CloudWatch monitoring (dashed lines)  

Dashed lines must be used **only** for:
- Asynchronous job processing  
- Monitoring feeds  

---

## Layer 1 — User Access

Create a panel labeled:

**Layer 1 — User Access**

Place boxes left to right:

1. **Users**  
2. **Route 53**  
3. **CloudFront**  
4. **S3 Marketing Website**  
5. **Amazon Cognito**

Add arrows:

- **Users → Route 53** labeled `DNS lookup`
- **Route 53 → CloudFront** labeled `Routes traffic`
- **CloudFront → S3 Marketing Website** labeled `Serves site`
- **S3 Marketing Website → Amazon Cognito** labeled `Authenticates`

---

## Layer 2 — Application

Create a panel labeled:

**Layer 2 — Application**

Place boxes left to right:

1. **Amplify Hosting — Business Dashboard**  
2. **Application API / BFF — AWS API Gateway**  
3. **Amplify Hosting — Admin Dashboard**

Add arrows:

- **Amazon Cognito → Amplify Hosting — Business Dashboard** labeled `Auth`
- **Amazon Cognito → Amplify Hosting — Admin Dashboard** labeled `Auth`
- **Amplify Hosting — Business Dashboard → Application API / BFF — AWS API Gateway** labeled `API request`
- **Amplify Hosting — Admin Dashboard → Application API / BFF — AWS API Gateway** labeled `API request`

Constraints:

- Do **not** connect Business Dashboard directly to Admin Dashboard  
- Both dashboards must connect independently to API Gateway  

---

## Layer 3 — Backend

Create a panel labeled:

**Layer 3 — Backend**

Place boxes left to right:

1. **ECS Fargate**  
2. **SQS**

Add arrows:

- **Application API / BFF — AWS API Gateway → ECS Fargate** labeled `Forwards request`
- **ECS Fargate → SQS** labeled `Sends job`
- **SQS → ECS Fargate** labeled `Processes job`

Use a **dashed line** for the return path from SQS to ECS Fargate to indicate asynchronous processing.

---

## Layer 4 — Data

Create a panel labeled:

**Layer 4 — Data**

Place boxes left to right:

1. **RDS PostgreSQL**  
2. **S3 File Storage**  
3. **Application Audit Logs — RDS or S3**

Add arrows:

- **ECS Fargate → RDS PostgreSQL** labeled `Reads/Writes`
- **ECS Fargate → S3 File Storage** labeled `Reads/Writes`
- **ECS Fargate → Application Audit Logs — RDS or S3** labeled `Writes logs`

Important:

- Audit logs must remain a **separate logical component**

---

## Layer 5 — External Services

Create a panel labeled:

**Layer 5 — External Services**

Create a **single wide box** labeled:

**Third-Party APIs / External Services**  
Stripe • Postmark • Lulu • RunPod

Add this arrow:

- **ECS Fargate → Third-Party APIs / External Services** labeled `Calls external services`

Constraints:

- Do **not** create separate boxes for Stripe, Postmark, Lulu, or RunPod  
- These must remain grouped inside one container  

---

## Layer 6 — Operations

Create a panel labeled:

**Layer 6 — Operations**

Place boxes left to right:

1. **CloudWatch**  
2. **Secrets Manager**

Add arrows:

- **ECS Fargate → Secrets Manager** labeled `Retrieves secrets`
- **Application API / BFF — AWS API Gateway → CloudWatch** labeled `Monitoring feeds`
- **ECS Fargate → CloudWatch** labeled `Monitoring feeds`

Use **dashed lines** for all monitoring feed arrows.

---

## Required Exclusions

Do **not** include:

- VPC / VNet  
- Subnets  
- NAT Gateway  
- WAF  
- Load balancers  
- Kubernetes / EKS  
- Private endpoints  
- Service mesh  
- Multi-region architecture  
- Disaster recovery  
- Backup services  
- Account activity services  
- Scorecards  
- Side panels  
- Cost summaries  
- Any additional infrastructure not explicitly defined  

---

## Diagram Style Requirements

Ensure the diagram:

- Uses clearly separated layer panels  
- Maintains left-to-right logical flow  
- Distributes components evenly within each layer  
- Uses clearly labeled arrows  
- Uses dashed lines **only where explicitly specified**  
- Remains simple, clean, and startup-friendly  
- Does **not introduce inferred infrastructure or components**  

---

## Architecture Intent Summary

This diagram represents a cost-conscious AWS startup architecture:

- Users access the system via Route 53 and CloudFront  
- Static content is served from S3  
- Cognito handles authentication for all application entry points  
- Business and Admin dashboards operate independently through API Gateway  
- Backend logic runs on ECS Fargate  
- SQS enables asynchronous job processing  
- Data is stored in RDS PostgreSQL and S3  
- Audit logs are separated and stored in RDS or S3  
- External services are grouped into a single integration layer  
- CloudWatch provides monitoring visibility  
- Secrets Manager secures sensitive configurations  

The design emphasizes:

- Managed services  
- Low operational overhead  
- Clear separation of concerns  
- Simplicity and cost efficiency  