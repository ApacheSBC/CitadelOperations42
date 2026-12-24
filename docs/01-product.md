# Citadel Operations — product and MVP scope

Fictional company for training purposes. Revision S3-01, 24 December 2026.
Change history: record Session 3 architecture selection, all-human MFA and chatbot design-only timing; original MVP and IDs retained.
Status: founder-approved MVP and LP-01–15 learning profile; implementation gates retained. Source: company.md, Requirements v2,
Architect response, Security Engineer review and supplied nine-step Session 2 lesson.

## What the app does

Citadel Operations is a shared geospatial information platform for two fictional
customers, Sentinel Defence Systems and Northstar Oil & Gas. It lets authorised
users review supplied satellite/drone observations and imagery, record findings
and prepare assessments/reports while each customer's records and files remain
separate. Customer and staff administration have distinct permitted operations.
The overall course specification also includes a Bedrock assistant, partner API,
uploads and JSON security events; the founder included both Bedrock and the partner API in MVP on 24 December 2026.

## Roles and permissions

Mandatory MFA applies to every human user. Use founder-approved LP-01–15 in 03-requirements.md for the precise learning-profile
permissions and limits. It supersedes the earlier Open grants in this summary;
any action not granted there is denied. No production or coding sign-off is implied.

| Role | Can see | Can do | Can never do |
| --- | --- | --- | --- |
| Customer Analyst | Own-customer observations, imagery, findings and reports | Validated uploads; create findings/reports; amend own work with revisions/conflict checks (LP-01/06/07) | Cross-customer access, account/platform administration or history erasure |
| Customer Administrator | Own membership/permission metadata; content only with a separate Analyst grant | Own-customer invitations, activation, disablement and Analyst/Customer Administrator assignment; protect final administrator (LP-02/05) | Grant platform privilege, change customer ownership or access content by admin title |
| Citadel Platform Administrator — staff admin portal | Approved operational, routing and account-support metadata | Onboard customers, administer trusted routing and approved suspension/support operations (LP-03) | Read customer content or perform analyst work by platform authority |
| Partner client — included in MVP | Explicitly allowed own-customer report IDs under an approved client contract | Read-only scoped report retrieval; no implementation until credential/purpose contract accepted (LP-14) | Cross-customer discovery, data writes, memberships or direct database access |
| AI service actor — included in MVP | Caller-authorised source excerpts only | Bounded read-only assistance with source references and insufficient-evidence fallback (LP-13) | Widen access, invoke state-changing tools or make operational decisions |

## Features and release classification

| Feature | Who uses it | MVP / later / out of scope | Basis / remaining question |
| --- | --- | --- | --- |
| Public website and secure login | Visitors and permitted users | MVP — founder approved 24 December 2026 | Lesson required; public informational capability added explicitly as FR-23 |
| Authorised observation/imagery workspace | Customer Analyst | MVP — founder approved 24 December 2026 | FR-02–04; fake/supplied records, no live feed assumed |
| Findings, assessments and reports | Customer Analyst | MVP — founder approved 24 December 2026 | FR-04/05/16/17; approved core workflow |
| Private file upload/retrieval | Permitted customer users | MVP — founder approved 24 December 2026 | Formats/limits follow approved LP-06; implementation checks remain |
| Own-customer user administration | Customer Administrator | MVP — founder approved 24 December 2026 | Grants/lifecycle follow approved LP-02/04/05 |
| Separate staff/platform admin portal | Citadel Platform Administrator | MVP — founder approved 24 December 2026 | No implied content-analysis permission |
| JSON security events | Relevant services; authorised security reviewer | MVP — founder approved; lesson requirement | NFR-17; approved LP-11/12; precise reader implementation gated |
| Bedrock assistant | Permitted Customer Analysts | Full design, implementation deferred by founder in Session 3 | Included in architecture and security modelling; no live chatbot at this stage |
| Controlled public partner API | Approved partner clients | MVP — founder approved 24 December 2026 | Required overall capability; purpose/operations/scopes Open |
| Outbound integration | Actor/destination unknown | Not specified; unresolved lesson item | Need purpose, recipient, data, trigger and consent/authority before drawing a real flow |
| Live feeds, automated imagery interpretation or AI tools | Not agreed | Not included by assumption | Separate decisions if needed |
| Autonomous drone control / targeting | None | Out of scope — confirmed | Human users retain operational decisions |

## Approved core feature and MVP scope

Confirmed core scope on 24 December 2026: review authorised observations/imagery → record findings → prepare a
source-linked report. The founder approved the core/MVP package with Bedrock and the partner API included. LP-01–15 permissions/limits were subsequently approved; remaining implementation gates are explicit.

## Assumptions and constraints

Use fictional/synthetic data and the founder's authorised accounts only. AWS
Bedrock and separate customer databases/file storage are confirmed. AWS deployment
in the founder's account is the course constraint; no resources are authorised by
this document. LP-01–15 supplies approved local service targets, formats/devices, lifecycle
and grants. Numerical cloud/AI budget and outbound integration remain deferred;
Keycloak, EKS, dedicated customer RDS and London are selected for the design; exact model, implementation contract and actual partner contract stay gated.

Proposed business outcome: a permitted analyst can produce an attributable report
from their customer's supplied evidence. No success metric or percentage is claimed
agreed. Existing AS-01–10 retain their meaning in the historical v2.

## Approved planning boundary and deferred decisions

Core/MVP and the FastAPI/PostgreSQL/simple-front-end/Docker Compose stack were
approved on 24 December 2026. The founder explicitly deferred the numerical budget
and outbound integration decision. Do not invent values or an external recipient.
LP-01–15 grants and local-learning targets were approved; model, implementation settings
and actual partner/outbound implementation contracts stay gated. Epics and stories
are now created and linked as recorded
in session-2-jira-proposals.md and the actual Jira receipt. These edits correct
superseded draft wording; they do not reopen the approved MVP.
