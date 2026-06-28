# Architecture Decisions

| ID | Decision | Reason | Status |
|---|---|---|---|
| ADR-001 | Use a vendor-neutral base architecture | Keeps provider comparisons fair and reusable | Approved |
| ADR-002 | Use PostgreSQL as the default relational database | Portable across all major providers | Approved |
| ADR-003 | Treat API Gateway as optional in startup architecture | Some providers make API gateways costly or unnecessary for small apps | Approved |
| ADR-004 | Include secrets management even in startup diagrams | Basic security requirement, not enterprise bloat | Approved |
| ADR-005 | Do not estimate costs before architecture approval | Prevents pricing the wrong design | Approved |
| ADR-006 | Exclude advanced networking from startup diagrams | Keeps early architecture simpler and cheaper | Approved |

| ADR-007 | Use identical six-layer layout for every provider diagram | Keeps comparisons consistent and prevents diagram drift | Approved |

| ADR-008 | Railway is modeled as Railway + External Services | Railway is best used for app hosting, PostgreSQL, workers, and env vars while auth and object storage are better externalized | Approved |
| ADR-009 | Maintain layer-by-layer diagram scripts for every platform | Prevents diagram drift and keeps provider diagrams consistent | Approved |
| ADR-011 | Diagram prompts are generated from a master specification plus provider service maps | Prevents prompt drift and keeps every provider diagram aligned | Approved |
