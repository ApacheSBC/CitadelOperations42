# Citadel Operations — decision log and stack rationale

Revision S3-02 (24 December 2026). Change history: S3-02 records the confirmed audit and AI policy decisions; S3-01 added Session 3 founder selections and ADR links. Earlier decisions/candidate stacks retained as history.

## Session 3 confirmed decisions

- One production design and on-demand profiles; no cloud execution or deletion without approval per run.
- Amazon EKS (Kubernetes) only for long-running container services; existing FastAPI/Jinja2/PostgreSQL and local Compose retained. The candidate single EC2 cloud host is superseded by ADR-02.
- Dedicated RDS PostgreSQL instance per customer (cost review before provisioning).
- Keycloak; mandatory MFA for all human users, superseding admin-only wording in LP-04 and SR-01.
- AWS Bedrock architecture and customer-local pgvector knowledge bases, London-only; chat is design only for now. Exact model remains an implementation gate.
- Add services only for justified requirements; no stream/live connection service without new requirement.

See [ADR-01–16](docs/architecture/v2/decision-records.md) for statuses, options, consequences and requirement mapping. Numerical spending cap and partner/outbound details remain open. No risk or cloud run authorised.

Fictional company for training purposes. Updated 24 December 2026.
Confirmed decisions are separate from recommendations; latest review first.

## Current baseline — 24 December 2026

Session 1, Session 2 and the between-session homework are complete. PR #4
was merged into `main` on 24 December 2026 at 13:53 UTC (merge commit
`a8950bd80946c58f0983388d259711a4b02b347a`). Earlier approval and
publication records below describe their respective points in time, not the
current PR status. This merge records the planning baseline, not implementation.



## 24 December 2026 — original App register post verified

Founder-supplied screenshot confirms Aaron Doran’s Citadel Operations company
summary was posted on 9 November and received community feedback on 11 November.
The earlier agent assumption that it was unposted was incorrect. KAN-15 and the
Session 1 company-planning epic KAN-4 are Done. No new/duplicate post was sent.
Existing security implementation/verification tickets remain open for later work.

## 24 December 2026 — founder approval of risk appetite and completed planning

Founder instruction: “Approve it all! I want shit done.” The founder approved the
existing company story, stated risk appetite, completed planning/setup records
and the previously prepared between-session homework for publication.

Worst day: one customer accesses another customer's records or files through any channel.

Approved risk appetite: do not release with known cross-customer access paths,
exposed credentials or untested privileged access; the founder must confirm
acceptable residual risks before release.

This supersedes the earlier proposal-only risk-appetite and local-drafts-only
homework decisions. It approves the logical homework model/flows and reviewed
Jira housekeeping, with no new tickets. It does not merge PR #4 or authorise
application coding, cloud resources, external community posting or blanket
acceptance of individual risks. Budget and outbound integration remain deferred.

## 24 December 2026 — final review approval

Founder approved LP-01–15, seven MVP epics, 23 FR stories, updates to KAN-16–22
and correction of KAN-5; also approved a KAN-5-prefixed commit, branch push and PR.
No merge, application build or cloud changes. Founder explicitly chose to keep
the repository PUBLIC as a recorded exception to the lesson's private-repo rule.
Numerical cloud/AI budget and outbound integration remain DEFERRED.
The local-learning profile resolves its stated grants/targets only; remaining
identity/model/hosting/region/partner implementation contracts stay gated.

## 24 December 2026 — founder decisions during Session 2 close-out

- Approved core: own-customer evidence review, findings and source-linked reports.
- Approved MVP also includes website/login, private uploads, own-customer
  administration, separate staff portal, JSON security events, AWS Bedrock and
  the controlled partner API. The founder selected the second scope choice.
- Selected Stack 1: Python/FastAPI, PostgreSQL, simple web front end and Docker
  Compose. The founder selected the first stack choice. This does not select
  AWS hosting services, an identity provider, region, versions or a Bedrock model.
- Numerical AWS/AI spending cap and outbound integration: DEFERRED by the founder
  ("Decide later"). No invented spending limit, recipient or live egress path.
  Cloud provisioning and that integration remain blocked until resolved.
- Exact role grants, measurable service targets and remaining security policies
  are still proposals/open items. Scope selection does not accept security risks.

## 24 December 2026 — Session 2 reconciliation (authorised documentation work)

The founder authorised aligning existing work to the supplied nine-step lesson.
Use docs/01-product.md, docs/02-user-flows.md, docs/03-requirements.md and
docs/04-architecture.md. Preserve v1/v2 and review history. This does not approve
MVP, numerical targets, cloud expenditure, stack selection, Jira changes or publication.
Role sequence: Product Owner requirements → Architect how to build/needed changes →
Security Engineer how to secure/needed changes; founder retains sign-off.

## Confirmed foundation carried forward

- AWS Bedrock is the agreed AI provider.
- One shared application uses separate customer databases and file storage.
- Human operational decisions remain with users; no autonomous drone control/targeting.
- Fictional/synthetic data only. Project site: citadeloperations42.atlassian.net,
  Jira KAN, Confluence CIT; repository ApacheSBC/CitadelOperations42.
- Requirements v2 superseded v1; both originals remain unchanged. The new numbered
  table is the approved consolidated planning baseline, not implementation sign-off.

## Stack comparison — Stack 1 selected on 24 December 2026

Both proposals meet the intended component types in principle, subject to final
scope, permissions, service targets, region, budget and security review. Neither
is deployed. The founder subsequently chose Stack 1. Both retain separate customer databases/storage and AWS Bedrock.

| Area | Stack 1 — recommended learning baseline | Stack 2 — fuller framework and managed hosting |
| --- | --- | --- |
| Language/framework | Python / FastAPI | Python / Django, with API interface support selected for the required partner operations |
| Front end | Simple server-rendered Jinja2 HTML/CSS with limited JavaScript; distinct customer/admin surfaces | Django templates/forms and a deliberately scoped staff admin surface; not unrestricted framework-admin data access |
| Structured data | PostgreSQL, separate database per customer | PostgreSQL, separate database per customer |
| Local running | Docker Compose when implementation is authorised | Docker Compose when implementation is authorised |
| AWS proposal | Learning deployment on an appropriately secured EC2 host; PostgreSQL hosting choice requires budget/recovery assessment; private S3 storage per customer | ECS/Fargate application and RDS PostgreSQL with separate customer databases; private S3 storage per customer |
| AI | Application-owned Bedrock adapter with caller-scoped retrieval | Application-owned Bedrock adapter with caller-scoped retrieval |
| Security advantages | Explicit API/data boundaries; small UI dependency footprint; straightforward local inspection | Integrated framework authentication/forms/admin building blocks; managed host/database options reduce some maintenance tasks |
| Security/operational trade-offs | Account/session, CSRF, administration and recovery contracts need deliberate integration; a single learning host is not high availability and needs patching/recovery ownership | Framework admin defaults do not prove customer isolation; database routing still needs review. More deployment/IAM components and budget assessment are required |

Architect recommendation: Stack 1 for the learning baseline because it matches the
course's FastAPI/Postgres/simple-front-end approach and permits a small inspectable
implementation. The founder accepted this stack recommendation on 24 December 2026. This is not a claim that
FastAPI is inherently more secure. Revisit hosted services if required availability,
operations or budget justify them. Do not reuse a single-host learning proposal
as a production availability promise.

No prices, region or framework/database versions are selected here. A real cost
estimate must use the chosen region, sizes, runtime and AI usage before any AWS
change. Both proposals are for the founder's own authorised AWS account; no resources
or credentials are created or changed by this document.

Primary technical references checked: FastAPI templates
https://fastapi.tiangolo.com/advanced/templates/ ; Django documentation
https://docs.djangoproject.com/en/stable/ ; PostgreSQL
https://www.postgresql.org/docs/current/ ; AWS Fargate
https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html ; RDS
https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_PostgreSQL.html .
These describe capabilities, not verified compatibility, pricing or conformance
for an implemented Citadel stack. No feature or component is approved by citation.

## Pending founder decisions

Identity/session provider; hosting choices and region; physical database deployment;
Bedrock model and settings; actual partner business/credential contract; and
production-specific service/recovery and security contracts beyond LP-01–15.
Numerical cloud/AI budget and outbound integration purpose/destination/data are
explicitly deferred. LP-01–15 local grants, limits and targets, MVP scope and the
stated risk appetite are approved; remaining residual release risk acceptance is
not implied.


## 24 December 2026 — Session 3 security scope confirmations

The founder approved Architecture v2 for production design and on-demand demo (PR 6), and confirmed ADR-09 and ADR-14 policy details:

- Demo minimised audit evidence survives workload teardown for no more than 30 days; no customer content. Production retention is still open.
- Separate production log-archive account. The demo's single-account compromise risk remains open and must be decided for an individually authorised run; no residual-risk acceptance now.
- Future assistant: no stored conversations, reauthorised read-only lookup, fail closed when any mandatory security check is unavailable. No actual model call or chatbot implementation authorised.

The [threat model](docs/security/2026-12-24_threat-model_v1.md) proposes additional controls and hand-backs; the founder alone approves security requirements and risks. Previous decisions remain recorded.
