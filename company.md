# Citadel Operations — shared company context

Fictional company for training purposes. Reconciled from confirmed company records
and the founder's instructions; 24 December 2026. No application is implemented.

- Company: Citadel Operations, a founder-led geospatial intelligence learning
  company based in Belfast, Northern Ireland. Legal entity status is not claimed.
- Mission: combine satellite/drone information and AI-assisted analysis to support
  monitoring, operational assessment and reporting for defence and energy customers.
- Customers: fictional Sentinel Defence Systems and Northstar Oil & Gas.
- Agreed architecture: one shared application with separate customer databases
  and file storage. Enforce separation across screens, APIs, files and AI retrieval.
- AI provider: AWS Bedrock. Do not reopen this as an Azure comparison.
- Roles: Customer Analyst, Customer Administrator, Citadel Platform Administrator.
  Approved local grants are in LP-01–15; platform administration does not imply customer-content access.
- Overall product: public website/login, customer application, separate admin
  portal, application API, private structured/unstructured data and upload handling;
  approved MVP AI assistance and controlled partner API. An outbound integration has
  not been identified and must not be invented to fill a diagram.
- Session baseline: the supplied nine-step Requirements and design checklist.
  Its numbering is separate from the earlier 19-part worked transcript.
- Security verification reference: OWASP ASVS 5.0, as required by the supplied
  lesson; use applicable OWASP LLM guidance for proposed chatbot capabilities.
  No certification or achieved verification level is claimed.
- Security events: the lesson requires structured JSON. The new consolidated
  baseline includes NFR-17 for an explicit event schema/check.
- Phase: requirements/design planning. No application code without a linked,
  approved Jira story and attached security acceptance (ready-to-build gate).
- Canonical working requirements: docs/03-requirements.md. Earlier v1/v2 remain
  unchanged as historical product baselines. The consolidated planning baseline
  and LP-01–15 are approved; implementation and release verification remain pending.
  Approved scope/stack decisions are recorded in decisions.md.
- Product/flows/architecture: docs/01-product.md, docs/02-user-flows.md,
  docs/04-architecture.md (HLD), docs/architecture/data-flow-diagram.md (DFD).
  Confirmed decisions and stack rationale: decisions.md.
- Sources: approved Confluence framework page 6062081, company story 458754,
  product overview 524289, decisions 491555, the saved v2 and specialist reviews.
- Jira: KAN (Citadel Base). Confluence: CIT. Site:
  https://citadeloperations42.atlassian.net. Repository:
  https://github.com/ApacheSBC/CitadelOperations42.
- Boundaries: fictional/synthetic data and the founder's authorised accounts only;
  no autonomous drone control, targeting or automatic operational decisions.
- Confirmed 24 December 2026: evidence-to-report core; Bedrock and partner API included in MVP; FastAPI/PostgreSQL/simple frontend/Docker Compose.
- Deferred by founder: numerical cloud budget and outbound integration.
- Approved local permissions/targets: LP-01–15 in docs/03-requirements.md.
- Open implementation decisions: identity provider, Bedrock model, cloud hosting
  and region, physical database deployment and partner contract. Budget and
  outbound integration are deferred. The MVP scope, local profile and risk
  appetite are already approved; residual release risks still need acceptance.
- Role sequence: Product Owner defines requirements; Architect explains how to
  build them and needed changes; Security Engineer specifies how to secure the
  design and needed changes. Product Owner records agreed specialist changes.
  The founder is the sole human decision-maker and accountable Security Engineer.

## Approved worst day and risk appetite — 24 December 2026

Worst day: one customer accesses another customer's records or files through any channel.

Approved risk appetite: do not release with known cross-customer access paths,
exposed credentials or untested privileged access; the founder must confirm
acceptable residual risks before release. Founder approval recorded in decisions.md
and Confluence Company story/Decisions log. Implementation/testing remains separate.
