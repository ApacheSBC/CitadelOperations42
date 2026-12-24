# Citadel Operations — Enterprise Architect response to Requirements v2

Fictional company for training purposes.
Date: 24 December 2026. Status: proposed logical design for founder review.
Input: product-requirements-v2.md, SHA-256
41f8d87a01ad7671a6763b8425d1e70099ba85ea751069024d2e737c7b74350d.

## Role and purpose

Product Owner requirements describe what Citadel must do. This Architect response
explains how to build those capabilities and the changes needed. The Security
Engineer then specifies how to secure this design and any necessary revisions.
The Product Owner records agreed requirement changes; it does not choose technical
architecture or decide security controls. The founder retains decision authority.

The earlier requirements challenge was useful but was not a complete response
about how to build Citadel. This document supplies that missing logical response.
It does not claim that provider products, exact grants, release scope, targets,
costs or a detailed deployable design have been approved. No application is built.

## Confirmed foundation

Use one shared application with separate customer databases and file storage for
Sentinel Defence Systems and Northstar Oil & Gas. AWS Bedrock is the agreed AI
provider. Human operational decisions remain with users. No autonomous drone
control or targeting is included. This response does not reopen those decisions.

## Proposed logical solution

### AR-01 — Customer identity and membership service

Provide sign-in/session integration plus trusted account, customer-membership and
role information. Account activation/recovery/removal and role changes are explicit
operations. Maintain a controlled customer-resource registry so services can resolve
the correct customer database/storage without accepting a client-selected route.
The logical responsibility need not be a new microservice; it can be a module in
the shared application. Identity provider and membership cardinality remain Open.

Requirements: FR-01/07/11–15, DR-01, INF-01; RC-02/03/06.
Security handover: authentication strength, recovery, effective revocation and
privilege checks require Security Engineer recommendations, SR-01–05/10.

### AR-02 — Shared application API and customer data access

Place protected operations behind trusted application services. Resolve caller
membership, action and target object before selecting a customer resource. Keep
customer routing/data access centralised rather than repeated ad hoc in every
screen. Invalid routing or authority does not fall back to another customer.
Screens display results; hiding a screen is not authorisation. Exact API technology
and database engine remain design choices, not requirements inferred from this plan.

Requirements: FR-02/11/12/14, NFR-01/02, INF-02/04; RC-06.
Security handover: object/action/field access, service privileges, safe inputs,
queries and browser/request boundaries, SR-03–08/10.

### AR-03 — Customer records and source relationships

Within each customer database, model the record types the approved release needs:
observations linked to relevant locations/assets; source/file references; analyst
findings; reports and report revisions. Give customer-owned records stable identity,
customer ownership and relevant source/time relationships. Keep shared account/
routing metadata distinct from customer content. Use the v2 DR definitions to
complete the data dictionary before selecting detailed types/indexes.

Georeferencing and live feed ingestion are not assumed. Observation and imagery
fixtures can be supplied manually. The physical separate-store choice remains intact.

Requirements: FR-02–05, DR-01–04, NFR-06/13, INF-02; RC-04.
Security handover: trusted provenance fields, data minimisation and protection of
record/history changes, SR-05/07/11–13/23.

### AR-04 — Private file intake and processing

Store each customer's files in its separate private storage. Track ownership,
source reference and processing state in the customer's metadata. Where validation
or transformation is required, use a pending stage and bounded processing before
marking content available. Keep failed/rejected files out of analysis and retrieval.
All download/preview paths use the selected authorised delivery mechanism; temporary
links are only an option, not a decision. Processing can be a module/job, not an
assumed always-on queue or separate platform. Formats/limits remain Open.

Requirements: FR-06/18, DR-03, INF-03/09; RC-07.
Security handover: private staging, content checks, constrained parser privileges,
access-grant lifetime and workload bounds, SR-06/09/10/15.

### AR-05 — Findings, report revisions and conflicting edits

Use a findings/report module that links saved report revisions to the relevant
source/finding revisions. Apply version-aware updates so conflicting changes do
not silently overwrite one another. Show amendment/source-deletion states according
to the approved lifecycle policy; do not silently relink an old report to different
evidence. Formal approval, permanent retention, locks and export formats are not
automatically required. Exact behaviour follows the approved business workflow.

Requirements: FR-04/05/16/17/19, DR-03/04, NFR-03/09; RC-05/09.
Security handover: protect author/source fields and amendment history, enforce
permissions on every revision and keep included rendered/exported output safe,
SR-05/07/13/18/23.

### AR-06 — Customer and platform administration

Provide approved own-customer membership operations and a distinct platform admin
surface. The same application API may support both through separately authorised
operations; a second infrastructure stack is not implied. Platform configuration/
onboarding rights are separate from customer-content privileges. Expose only the
operations required by the agreed role matrix. Keep role/membership/routing changes
consistent and auditable. Last-admin transfer/removal needs an explicit rule.

Requirements: FR-07/08/11–15, P-02/03, INF-01/04; RC-02/03.
Security handover: MFA/step-up recommendations, sensitive-operation authorisation,
restricted service identities, audit and browser protections, SR-01–05/08/10/13/14.

### AR-07 — Conditional Bedrock assistance adapter

If AI assistance is included, use an application-owned adapter: establish caller
permissions, retrieve only authorised customer sources, prepare bounded context,
invoke the selected Bedrock model/configuration and handle the returned content
for display. Preserve source references where needed for the approved answer
contract. The model never chooses its customer route or grants access.

No state-changing tool or persistent conversation/memory store is approved. Do
not add those components merely to complete a template. Model, region/features,
actual retention and evaluation criteria remain Open. Deferred AI means this
adapter is a future interface, not a first-release implementation commitment.

Requirements: FR-10/20, NFR-08/09/15, INF-06; RC-10.
Security handover: scoped context/index/cache/history, poisoned sources/output,
provider handling, evaluation and resource controls, SR-19–22.

### AR-08 — Conditional partner API boundary

If an actual integration use case is approved, expose its permitted operations
through a controlled external interface using approved client/customer/operation
scopes and credential lifecycle. It can reuse authorised internal application
operations rather than maintaining an unscoped parallel data path. Credentials,
limits and exact integration operations remain Open; no read/write scope is assumed.

Requirements: FR-09/21, INF-05; RC-10.
Security handover: caller scope, revocation, schema validation and abuse bounds,
SR-03–05/07/10/12/15 plus existing FR-21 negative cases.

### AR-09 — Audit, safe failure and operational support

Use restricted event storage for the approved actions, actors, customer context,
times and results. Keep diagnostic content distinct from customer documents and
secrets. Define operation-specific outcomes when dependencies fail; a role change
and an ordinary read need not share one blanket audit-failure rule. Reuse the
existing incident runbook and define actual responsibility rather than inventing
staff or a SOC. Detailed event protection is a security design requirement.

Requirements: FR-22, NFR-03/14/16, DR-05, INF-07; RC-11.
Security handover: minimised/protected audit, detection signals, response and safe
failure controls, SR-12–14.

### AR-10 — Lifecycle, recovery and delivery

Design retention/deletion for actual customer records, files, revisions, derived
copies and any AI data. Recovery restores a coherent customer dataset with correct
ownership/source history and deletion handling. Use only the development/hosted
environments actually needed, keeping credentials and deployment authority separate.
Select scheduling/background processing only when approved workload justifies it.
Propose stack/hosting choices against approved service and budget targets later.

Requirements: FR-19/22, NFR-04–10/15/16, INF-08/09; RC-08/09.
Security handover: encryption/keys, recovery privilege protection, reviewed build
inputs, maintenance and regression checks, SR-10–18/24.

## Main request flows for security review

1. Sign-in: browser/identity service establishes a verified caller; trusted membership
   resolves approved customer context. Recovery and privilege changes have distinct
   authority checks, not a bypass through the ordinary sign-in flow.
2. Record access: interface → application operation → membership/permission and
   customer-resource resolution → correct customer database → authorised response.
3. File intake: interface → permitted upload → correct customer pending storage/
   metadata → required processing → available/rejected state. A failed stage never
   makes unvalidated content available to analysis or AI.
4. Reporting: authorised sources → findings → version-aware report save → preserved
   source-revision links → authorised retrieval/view or approved export.
5. Administration: distinct admin operation → privilege/customer checks → consistent
   membership/routing/configuration change → required evidence and revocation effects.
6. AI, conditional: permitted request → authorised customer retrieval → bounded
   Bedrock invocation → controlled answer/source output. No automatic tool action.
7. Recovery: authorised recovery operation → correct customer's recovery copies →
   coherent restore → ownership/history/deletion reconciliation before access resumes.

These are logical proposed flows, not a complete rendered DFD or working connections.
The Security Engineer must identify protections at the boundaries and any necessary
changes; the later diagram must show the actual components, stores and data labels.

## Requirement changes and decisions

V2 already records RC-01–13 treatments as Draft/Open requirements. The Architect
recommends those technical clarifications for the reasons in the original review;
Product Owner replies in that historical generated dialogue were not specialist
approval. Do not remove valid requirements to correct the role labels.

The founder still decides release outcome, exact business permission grants,
service targets, regions, budget and unresolved policy. The Architect recommends
technical implementation and integration; the Security Engineer recommends
security policy/controls and raises design changes. Product Owner records their
agreed impact on requirements. No new product choice is approved by this response.

## What has changed and what has not

Added the missing Architect explanation of how requirements can be built, with
AR-01–10 mapped to FR/DR/NFR/INF and the Security Engineer's control IDs. Corrected
handover: requirements → Architect design/needed changes → securing approach.

V1/v2 and existing diagrams remain unchanged. The stale diagram provider label
and unclear customer stores still need reconciliation before it can serve as the
approved current drawing. The proposed logical response is useful security-review
input, but not a claim of final design, implementation or deployment readiness.
