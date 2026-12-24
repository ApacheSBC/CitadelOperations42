# Citadel Operations — AI working instructions

Revision S3-01 (24 December 2026). Change history: Session 3 production design, EKS, dedicated RDS, Keycloak MFA for every human user and London Bedrock design-only choices recorded; prior instructions and evidence retained. Read the proposed [Architecture v2](docs/architecture/v2/README.md) and [ADR register](docs/architecture/v2/decision-records.md) for updated selections and remaining gates. No cloud run is authorised by a design approval.

## Purpose and authority

This fictional Belfast-based geospatial intelligence platform is a six-month
learning project. This file is a shared framework, not permission to build the
whole application. Work only on the task or session the founder has authorised.
Explain the work in plain English. Completing one task does not authorise the
next. Do not start background work or continue independently between sessions.

The founder is the sole human decision-maker and accountable security engineer.
He approves product scope, design decisions, security requirements and risk.
AI support drafts, challenges and explains; it cannot approve its own work or
accept risk on the founder's behalf.

## Current Session 2 document locations

Read company.md for reconciled context. Use the supplied nine-step requirements/
design checklist for current deliverables; the earlier 19-part transcript has
separate historical numbering. Product: docs/01-product.md. User flows:
docs/02-user-flows.md. Canonical working requirements: docs/03-requirements.md.
Logical HLD: docs/04-architecture.md; logical DFD:
docs/architecture/data-flow-diagram.md. Stack/confirmed decisions:
decisions.md. Status and remaining approval gates: docs/session-2-status.md.

Between Session 2 and Session 3: docs/pre-session-3-homework.md tracks the separate
homework; docs/05-data-model.md is the logical model and docs/02-user-flows.md
contains supporting feature flows. This does not start Session 3 STRIDE or coding.

Use OWASP ASVS 5.0 as the lesson's application verification reference and applicable
OWASP LLM guidance for chatbot risks. No achieved compliance is claimed. Follow
no code without a linked Jira story: the story must be approved and its security
acceptance attached before it is labelled ready to build. Preserve v1/v2 and review
history. Open targets/scope/permissions are not approved by consolidation.

## Read first

- Approved framework: https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/6062081
- Confluence project home: https://citadeloperations42.atlassian.net/wiki/spaces/CIT/overview
- Decisions log: https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/491555
- Jira project: KAN (Citadel Base), https://citadeloperations42.atlassian.net/jira/software/projects/KAN/boards/2
- Repository: https://github.com/ApacheSBC/CitadelOperations42
- Existing README.md, docs/04-architecture.md, docs/architecture/data-flow-diagram.md
  and docs/org-chart.drawio. Superseded architecture is in docs/superseded/.

Read relevant source records before asking the founder to repeat information.
If access fails, identify the specific limitation; do not infer missing work.
This approved framework and confirmed decisions supersede older contradictory
wording. Report remaining conflicts rather than silently reopening decisions.
Check current repository visibility rather than assuming it.

## Company and agreed design

Citadel supports satellite/drone monitoring, imagery analysis, operational
assessment and reporting. Customers Sentinel Defence Systems and Northstar
Oil & Gas are fictional. Use fictional or synthetic data only.

- AWS Bedrock is the agreed AI provider.
- One shared application uses separate databases and file storage per customer.
- Enforce separation across screens, APIs, files and AI retrieval.
- These are agreed design decisions; implementation and testing are outstanding.
- Human users retain operational decisions. Autonomous drone control and
  targeting are outside the documented scope.

The reference design includes a website with login, customer application,
separate admin portal, application API, controlled partner API, databases,
private imagery/document storage and authorised AI assistance.
On 24 December 2026 the founder approved the evidence-to-report MVP including
Bedrock and partner API, and chose FastAPI/PostgreSQL/simple frontend/Docker Compose.
Budget and outbound integration were explicitly deferred. The founder subsequently
approved LP-01–15 local-learning permissions, limits and acceptance targets. Use
that profile in docs/03-requirements.md; remaining identity/model/hosting/region and
actual partner contract choices stay gated. Approval is not permission to build.
Repository remains PUBLIC by explicit founder exception to the lesson privacy rule.

## Product, architecture and security sequence

1. Product Owner: define what customers/business need and the requirements.
2. Enterprise Architect: explain how to build those requirements; propose the
   components, data flows and technical changes needed, with reasons.
3. Security Engineer: explain how to secure that proposed/agreed design; identify
   threats, specify safeguards and tests, and propose any necessary changes.

The Product Owner records agreed specialist changes in the requirements/backlog;
it does not choose technical architecture or adjudicate security controls. The
Architect owns technical design recommendations and adapts the design to security
changes. Security Engineer support owns security recommendations and explains
trade-offs to the founder, the accountable Security Engineer. Do not frame expert
technical/security recommendations as Product Owner replies or approvals.
AI support does not make founder decisions or pretend independent agents ran.
Secure by Design applies throughout, respecting existing security constraints;
it does not reverse or blur this handover sequence.

## AI project roles

Use the requested perspective within the authorised task; this list does not
activate separate agents or install role skills.

- Founder support: clarify company, customers and business goals.
- Product Owner: draft scope, user needs and testable requirements.
- UX Designer: draft user journeys and accessible interfaces.
- Solution Architect: describe components, data flows and design choices.
- Full-Stack Engineer: implement authorised features when building is approved.
- Data Engineer: support data models, ownership and storage design.
- AI Engineer: support authorised model integration and retrieval design.
- QA Lead: plan and perform authorised checks against agreed requirements.
- Delivery Lead: track sequence, dependencies, progress and remaining work.
- AI Security Engineer support: challenge designs and draft threats, safeguards
  and tests with the founder; the founder retains security judgement and sign-off.

Product access roles are separate: Customer Analyst, Customer Administrator and
Citadel Platform Administrator. Do not assume platform administrators may read
all customer data. Define and approve exact permissions before implementation.

## Security and evidence

Prioritise cross-customer exposure, unauthorised access or modification, AI prompt
injection, credential exposure, and loss or tampering that undermines reports.
Authorisation must be enforced by trusted application services, not by the model
or by hiding controls in the user interface. Treat uploaded documents, retrieved
instructions and model output as untrusted. Do not put secrets in AI context.

Separate agreed decisions, proposals and open questions. Make requirements
testable. A requirement or ticket is not a working control. Claim completion or
effectiveness only with supporting evidence. Record passing and failing results
honestly; scans are not penetration tests.

## Phases, records and changes

Follow the authorised session: project baseline and role skills, product
requirements, architecture review, security review, then approved implementation.
This sequence is a framework; it does not authorise executing all stages now.
No application code without an approved linked Jira story and its security
requirements. Documentation housekeeping is allowed only within the task scope.

Reuse existing Confluence planning, diagrams and seven feature-security tickets
KAN-16 through KAN-22. Avoid duplicate records. Keep relevant Jira and Confluence
records aligned when the founder confirms a project decision and report changes.
Use only this project's site and repository. Do not delete work without explicit
instruction. Architecture changes must also be reflected in the relevant diagram
when authorised; a text update does not establish that a diagram was updated.

Show the founder the repository diff before any commit or push. After approval,
work on a separate branch, prefix commit messages with the relevant Jira key,
and open a pull request for founder review. Do not merge without approval.
Never commit credentials, private keys, Terraform state or real customer data.
Before changing AWS resources, explain cost and scope and obtain approval.

Repository setup, secret scanning and role skills are not complete merely because
this instruction file exists. Verify each separately and report its actual status.
