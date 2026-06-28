# Project Charter v1.0

## Project Name

Cloud Architecture Decision Framework

## Purpose

Build a reusable cloud architecture and cost decision framework for modern SaaS business applications.

This framework starts with a vendor-neutral base architecture and then creates provider-specific implementations for AWS, Azure, Google Cloud, Cloudflare + Supabase, and Railway.

The goal is to make cloud decisions based on clear architecture, documented assumptions, cost transparency, hidden-cost awareness, and practical startup needs.

## Primary Goals

- Create a clean vendor-neutral base architecture.
- Create equivalent provider-specific startup architectures.
- Keep every provider implementation aligned to the same base architecture.
- Avoid unnecessary enterprise complexity in startup diagrams.
- Estimate costs only after a provider architecture is approved.
- Document hidden costs and scaling risks.
- Create a reusable workbook and decision guide.
- Preserve all artifacts in a GitHub-ready repository structure.

## Design Principles

1. Cloud agnostic first.
2. Simple before complex.
3. Cost conscious by default.
4. Security by design.
5. Portable data.
6. Approved before priced.
7. Document every decision.

## Architecture Scope

### Included in Startup Architecture

- Marketing website
- Authentication
- Business dashboard
- Admin dashboard
- Application API / BFF
- Backend business services
- Background jobs
- PostgreSQL database
- File/object storage
- Application audit logs
- AI services
- Notifications
- Third-party integrations
- Monitoring
- Secrets management

### Excluded from Startup Architecture

- VPC/VNet diagrams
- Subnet design
- NAT gateways
- Kubernetes
- Service mesh
- WAF
- Private endpoints
- Multi-region deployment
- Disaster recovery topology
- Enterprise SIEM/SOC tooling

These can be added later in production or enterprise architecture versions.

## Milestones

### Milestone 1 — Architecture Foundation

- Base architecture
- AWS startup architecture
- Azure startup architecture
- Google Cloud startup architecture
- Cloudflare + Supabase startup architecture
- Railway startup architecture

### Milestone 2 — Cost Workbook

- Assumptions
- Usage profiles
- Provider service mapping
- Cost estimates
- Hidden costs
- AI costs
- Scaling costs

### Milestone 3 — Provider Scorecards

- Cost score
- Simplicity score
- Security score
- AI readiness score
- Scalability score
- Startup fit score
- Technical fit score

### Milestone 4 — Production / Enterprise Architecture

- Advanced networking
- WAF
- private endpoints
- multi-AZ / multi-region
- disaster recovery
- enterprise monitoring
- compliance considerations

## Approval Workflow

Each architecture moves through:

1. Draft
2. Review
3. Revision
4. Approval
5. Frozen for pricing

If the base architecture changes, provider diagrams must be reviewed again before costs are updated.

## Current Status

- Base Architecture: Draft
- AWS Startup Architecture: Approved conceptually, pending final artifact capture
- Azure Startup Architecture: Not Started
- Google Cloud Startup Architecture: Not Started
- Cloudflare + Supabase Architecture: Not Started
- Railway Architecture: Not Started
- Cost Workbook: Started
