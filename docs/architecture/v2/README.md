# Production high-level design

Version 2.0 | 24 December 2026 | KAN-11 | Status: design review, not deployed.

## Change history

| Version | Date | Change | Decisions |
| --- | --- | --- | --- |
| 1 (S2-02) | 24 December 2026 | Approved logical HLD, application and customer stores; no cloud runtime selected. | [Original decisions](../../../decisions.md) |
| 2.0 | 24 December 2026 | Retain the logical baseline; map it onto a production AWS design and on-demand profiles. Add a dedicated AI trust boundary, explicit data classification, workload identities, network tiers and lifecycle controls. | [ADR-01–16](decision-records.md) |

The v1 [HLD](../../04-architecture.md) and [DFD](../data-flow-diagram.md) remain available. This design does not authorise coding, cloud provisioning, a release or acceptance of residual risk.

## Scope and design drivers

Citadel Operations is a fictional geospatial intelligence platform. The most important business flow is authorised evidence review, findings and source-linked reporting. The worst day is one customer accessing another customer's records or files through any channel. The two fictional customers have independent RDS PostgreSQL instances and independent private S3 storage; one application codebase is deployed on Amazon EKS. The original Python/FastAPI, Jinja2 web interface, PostgreSQL and Docker Compose local choices are retained. The approved partner API stays scoped and remains gated by its contract. The Bedrock chatbot is **design only** at this stage, not a feature claim.

Design principle: designed for production, built by me, deployed on demand for demonstration. Production is documented, not run; demo is created only for an individually authorised run; showcase is a static public site and walkthrough; local is free on a laptop. All active protected features require the same security policy and fail closed. Local service adapters verify application policy but cannot establish AWS control effectiveness. See [deployment profiles](deployment-profiles.md).

## Runtime architecture

![Production runtime network and trust boundaries](diagrams/runtime-v2.png)

[Editable draw.io source](diagrams/runtime-v2.drawio). See [classified DFDs](data-flow-diagrams.md) for individual flows and [entity catalogue](data-entity-catalogue.md) for data owners.

Production uses a workload account and separate log-archive account in eu-west-2, with a VPC spanning at least two availability zones. Public subnets contain internet-facing ALB and the proposed controlled egress path; no public IPs on EKS workers, databases or file processing. WAF and TLS (ACM) protect ALB entry. The private tier hosts EKS with a private Kubernetes API, managed EC2 node groups, AWS VPC CNI network policies and separate service accounts. Use a restricted operator access path through approved short-lived AWS identity and a VPC-connected runner; no public Kubernetes endpoint or standing administrator credential. The isolated tier has no route to the internet; each customer database, platform metadata database and Keycloak logical database are reached only from explicitly permitted service identities/security groups. The Keycloak database is in the independent platform RDS instance, with separate database and credentials from routing metadata. A cluster/namespace is not by itself a security boundary: network policy, restrictive RBAC, pod identity, DB permissions, routing and separate storage must be proven.

Within EKS the single FastAPI codebase has workload-specific deployment units: public/customer application, restricted staff routes, partner gateway, customer-scoped data handlers and the later chat service. Shared edge/routing units have **no direct credentials to customer content**. A request dispatches to exactly one owning customer handler via an integrity-protected internal assertion derived from the verified caller and authoritative membership, with audience, operation, customer, expiry and correlation reference; the receiving handler verifies it and reauthorises object/action. Never accept caller-supplied routing or a general account-wide content role. Staff routing changes are audited; platform staff are not analyst users. Each customer's handler, Lambda worker, vector ingestion and chat worker (later) has its own Kubernetes service account/IAM role and database credentials, only its own RDS/S3/queue. Network policy denies cross-customer traffic and uncontrolled egress by default; app-layer and database-level ownership checks apply even inside a customer's independent store.

Keycloak is the proposed OIDC issuer (approved identity platform). Mandatory MFA applies to every human user, including users with multiple roles, recovery and initial enrolment. Token signature/issuer/audience/expiry and completed MFA are verified by established libraries; current membership, suspension, session and privilege state are rechecked every protected request to meet LP-05. Session material stays server-side with protected browser cookies; state-changing browser requests need CSRF checks. Service/partner credentials are not human MFA exemptions; use short-lived workload identity, individually scoped partner tokens and an approved partner contract. Privileged break-glass recovery and operator access require a separately defined, tested strong-factor process.

S3 buckets and queues are per customer, encrypted and private. Intake records pending state, then a constrained Lambda worker validates format, size, content, parser and malware risk before promotion. It uses idempotent jobs and a bounded retry/DLQ policy; no unvalidated source enters analysis or AI ingestion. Separate pending and available prefixes with distinct IAM permissions. S3 bucket policy blocks public access, restricts relevant private endpoints and service roles; RDS is encrypted, private, uses distinct roles and same-customer constraints. Use VPC endpoints wherever supported for Bedrock Runtime, Secrets Manager, ECR (API and Docker), S3, SQS, STS, CloudWatch Logs, EC2 and EKS/EKS Auth as needed. Endpoint security groups and policies are narrowly scoped; private endpoint DNS and service dependencies are an implementation gate. Permit narrowly allowlisted, monitored egress for unavoidable approved update/control-plane paths from management only. No application arbitrary internet egress.

Security events use minimised JSON (actor/customer references, action, result, UTC time, correlation). Application writes that require audit capture fail closed if durable capture fails. CloudWatch Logs and CloudTrail feed a restricted customer-content-free S3 log archive with independent access, integrity protection and defined lifecycle. The archive is inaccessible to app/customer roles; production places it in a separate account. AWS control-plane events and diagnostics must be redacted/minimised; no bodies, raw prompts, credentials, or shared customer-sensitive reports. Backups and keys are separate from routine deletion permissions; isolated restore must reapply current access, routing and expiry. No retention or DR production targets assumed.

## Component and service catalogue

Each entry is a design responsibility, not an implemented control. ADRs in [decision records](decision-records.md) identify alternatives and consequences.

| Component | Purpose, boundary and technology | Requirement IDs | ADR |
| --- | --- | --- | --- |
| C01 public ingress | ALB / WAF / ACM TLS; only approved public pages and authenticated entry points; rate controls | FR-01, FR-23, NFR-11, NFR-12, SR-08, SR-11, SR-15 | ADR-03 |
| C02 customer and public web | FastAPI / Jinja2 on EKS; public fictional information, own-customer UI, safe rendering | FR-01–06, FR-11, FR-16–18, FR-22–23, NFR-05–07, NFR-11–13, SR-07–08, SR-23 | ADR-01, ADR-02 |
| C03 staff and customer admin | Separate access surfaces; customer administration, platform onboarding and permitted support without content; no generic database admin | FR-07–08, FR-11–15, FR-17, DR-01, SR-01–05, SR-13 | ADR-01, ADR-04 |
| C04 identity | Keycloak OIDC, mandatory MFA, recovery/throttling, current sessions/membership, private identity persistence | FR-01, FR-07–08, FR-11–15, NFR-02, DR-01, SR-01–04, SR-08, SNFR-01–02 | ADR-04 |
| C05 scoped routing and data handlers | Verified identity + authoritative registry routes to one customer service; independently authorises object/action/field; audit deny and fail closed | FR-02–05, FR-11–12, FR-14, NFR-01–02, DR-01–04, SR-03–07, SR-10, SR-23 | ADR-01, ADR-05 |
| C06 partner gateway | Same application codebase; partner read-only entitlement for approved report IDs/fields, no direct data store | FR-09, FR-21, SR-05, SR-10, SR-15 | ADR-01, ADR-13 |
| C07 data | Separate encrypted RDS PostgreSQL instance and role per customer; independent platform RDS instance, separate logical DBs for Keycloak and registry | FR-02–05, FR-12, FR-16–19, NFR-01, NFR-08–10, DR-01–05, SR-05, SR-10–12, SR-18, SR-23, SNFR-03 | ADR-05 |
| C08 private file stores | S3 customer buckets; pending/available prefixes, owner checks, versioned source references | FR-06, FR-18–19, DR-03–04, SR-06, SR-09, SR-11–12, SR-18 | ADR-06 |
| C09 async intake | Customer-specific SQS queues/DLQs and Lambda validation; no streaming or push updates | FR-06, FR-18, FR-22, NFR-06–07, SR-09–10, SR-14–15 | ADR-07, ADR-08 |
| C10 AI chat UI and orchestration | Later EKS chat deployment units; token verification, caller-scoped context, bounded memory, deny path, guarded untrusted outputs and approved read-only tools | FR-10, FR-14, FR-19–20, SR-19–22, SNFR-06 | ADR-09 |
| C11 AI retrieval/embedding | Later pgvector per customer in their existing RDS; server-owned customer/permission filter per query; approved source revisions only | FR-10, FR-18–20, DR-03/05, SR-05, SR-19–22 | ADR-10 |
| C12 model | Later Bedrock Runtime in London; Nova Lite candidate, Titan Embeddings V2 candidate, Classic safeguards in/out; no cross-region inference, no tool execution | FR-10, FR-20, NFR-08, SR-19–22 | ADR-11 |
| C13 network and workload identity | VPC tiers, private endpoints, private EKS API, EC2 worker nodes, IAM roles per service/pod, network policy and secrets/key lifecycle | NFR-01–02, NFR-08, SR-05, SR-10–12, SNFR-03 | ADR-02, ADR-03, ADR-12 |
| C14 protected audit and recovery | CloudWatch Logs, CloudTrail, S3 log archive, protected RDS/S3 backups; separate access and incident response | FR-19, FR-22, NFR-03/09/10/14/17, DR-05, SR-13–14, SR-18, SNFR-05 | ADR-14 |
| C15 delivery, profile controls | One codebase, ECR, Terraform, reviewed CI; GitHub OIDC for scoped deploy identities, scan/test gates, budget alerts/tags, authorised teardown | NFR-04/07/15/16, SR-15–17, SR-24, SNFR-04–06 | ADR-15, ADR-16 |

Exact production sizing, availability, recovery and retention are open. Proposed layout uses multiple AZs and separately scoped identities/roles, not an availability or production compliance claim. Each service needs a published acceptance test and verified configuration before release; handover starts with the AI path.

## Further design records

- [Data flow diagrams and trust boundary crossings](data-flow-diagrams.md)
- [Data entity catalogue and lifecycle](data-entity-catalogue.md)
- [Deployment profiles, cost, teardown and demo plan](deployment-profiles.md)
- [Architecture decision records](decision-records.md)
- [Traceability, gap review and security handover](traceability-and-handover.md)
