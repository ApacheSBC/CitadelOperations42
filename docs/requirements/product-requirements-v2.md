# Citadel Operations — product requirements v2

Fictional company for training purposes. Use fictional or synthetic data only.

Owner and approver: founder. Prepared by AI Product Owner support.
Date: 23 December 2026. Status: DRAFT — NOT SIGNED OFF.
Revision: Step 16 — v1 plus the Enterprise Architect review changes.
Current requirements version: v2. Supersedes product-requirements-v1.md.
V1 remains unchanged as the historical reference. The founder authorised this
revision and supersession; unresolved values and policy choices remain Open.
Authorisation to revise is not final requirements/security sign-off.
Scope: Session 2 product requirements, revised after the Step 15 Architect review;
detailed architecture and the later security review remain outstanding.
This document does not authorise implementation or establish release-one scope.

## Version history and review changes

Baseline: [product-requirements-v1.md](product-requirements-v1.md).
Review: [requirements-challenge-log.md](requirements-challenge-log.md), RC-01–13.
Every v1 requirement/story/decision/assumption ID is retained. Existing broad FRs
remain parent requirements; new FRs separate missing behaviours and acceptance
outcomes rather than renumbering history. New data requirements use DR-xx IDs.
All added/refined acceptance wording is Draft unless it directly records an
existing confirmed decision. All priorities are proposals, not release approval.

## Sources and interpretation

Reviewed: Company story (458754), Product overview (524289), Decisions log
(491555), Data inventory (557057), Architecture (589825), Security requirements
(589842), Threat models (491538), Team roles (131217), Org chart (491521),
Incident runbook (622593), approved working framework (6062081), and all returned
KAN Jira records (KAN-3 through KAN-22). The Jira response was the final page.
Source site: https://citadeloperations42.atlassian.net

The approved framework and current founder instructions supersede obsolete Jira
wording about starting application development in this session. Earlier limits
on adding skills were superseded by the founder's explicit skill approvals.
The old README/product records contain stale setup/status statements. Their
presence is not evidence that current setup or development is complete.
No company.md exists in this repository; approved Confluence company records
provide the company context. The Step 15 review read the existing architecture
XML and found an obsolete undecided-provider label and insufficiently explicit
customer-store separation/flow labels (RC-13). The confirmed decisions govern.
No diagram was redrawn or visually verified by this requirements revision.

Source abbreviations: RC = Step 15 Architect finding; CS = Company story; PO = Product overview; DI = Data
inventory; AR = Architecture; SR = Security requirements; TM = Threat models;
FW = approved working framework; DL = Decisions log. Page links use the IDs above
at /wiki/spaces/CIT/pages/{id}. Jira links use /browse/{key}.

Agreed means explicitly confirmed by the founder. Draft means proposed wording,
not approval. Open means a decision or measurable value is missing. Priorities
below are Product Owner proposals for the relevant feature if included; they do
not decide which features belong in release one. No passing tests are claimed.
Existing security tickets are planning inputs, not evidence of working controls.

## Confirmed decisions

- D-01: Citadel Operations is the fictional Belfast geospatial intelligence
  company serving Sentinel Defence Systems and Northstar Oil & Gas. Source: CS.
- D-02: AWS Bedrock is the agreed AI provider. Source: FW and founder confirmation.
- D-03: One shared application uses separate databases and file storage for each
  customer. Separation extends to screens, APIs, files and AI retrieval. Source: FW.
- D-04: The founder retains operational decisions, security judgement and sign-off.
  Autonomous drone control and targeting are excluded. Source: FW.
- D-05: Session 2 covers requirements, architecture review, security review and
  consolidation/backlog planning. No application coding. Source: founder instructions.

## Business context and open decisions

The documented need is to combine satellite/drone information for monitoring,
imagery analysis, operational assessment and reporting. CS establishes the broad
need, not a ranked set of customer jobs or a measurable commercial outcome.

- AS-01 (Open): first-version features and top-three customer-job ranking.
- AS-02 (Open): measurable success metric, baseline and target.
- AS-03 (Open): commercial model, payer, pricing, adoption/churn reasons and
  competitor comparison; no confirmed detailed records found in the reviewed set.
- AS-04 (Open): exact permissions, including customer-data access by platform admins.
- AS-05 (Open): service/load/freshness targets, supported devices and accessibility target.
- AS-06 (Open): data location, retention/deletion rules, recovery objectives and budget.
- AS-07 (Open): formal risk appetite and governing security framework. The founder
  previously kept the risk-appetite wording as a proposal; do not treat it as policy.
- AS-08 (Open): AI users, input types, capabilities, permitted actions and conversation retention.
- AS-09 (Open): upload formats/limits, approved data fields and dataset provenance.
- AS-10 (Open): partner use cases, access scopes, credential design and request limits.

## Personas and access boundaries

- P-01 Customer Analyst: reviews authorised observations, imagery findings and
  assessments and prepares reports. Must not access another customer's data.
  Exact create/edit/delete/export permissions remain AS-04. Sources: CS, PO.
- P-02 Customer Administrator: manages membership and permissions within their
  organisation. No cross-customer administration. Business-data access and limits
  on assigning roles remain AS-04. Sources: CS, PO.
- P-03 Citadel Platform Administrator: manages configuration and availability in
  the separate admin portal. Customer-content access is not implied. AS-04 applies.
  Sources: CS, PO, FW.
- P-04 Authorised partner/system: accesses only expressly permitted operations
  through the partner API. Detailed purpose and scope remain AS-10. Source: PO.
- P-05 AI service actor: assists an authorised caller using permitted customer
  information. Holds no independent operational authority. AS-08 applies. Source: FW.

## User stories

All story wording is Draft. Acceptance checks are planned, not passing results.
The Source/security work column refers to existing planning records; it does not
establish that a functional Jira story has been created. Where the source uses
shortened assumption references, they retain their original meaning (for example,
AS-05/09 means AS-05 and AS-09).

| ID | Feature | User story | Acceptance checks and unresolved details | Source/security work |
| --- | --- | --- | --- | --- |
| US-01 | authenticated customer access | As P-01/P-02, I want to sign in and out so I can use my permitted workspace. | Given a valid account, when sign-in succeeds, then only its permitted workspace is available. Given missing, expired or invalid credentials, protected requests return no customer records. Given logout, replaying the old session is rejected. Identity product and detailed session lifecycle remain architecture work. | Sources: PO, SR. Jira: KAN-16. |
| US-02 | customer workspace and record access | As P-01, I want to find and view authorised records so I can assess my organisation's information. | Given customer A's user, when requesting or searching A's permitted records, then those records are available. When requesting B's identifiers or altering customer fields, then access is denied and B's information is not returned or changed. | Sources: PO, DI. Jira: KAN-18, KAN-20. |
| US-03 | geospatial monitoring records | As P-01, I want to review observations associated with locations or assets so I can understand documented monitoring activity. | Given authorised fictional observations, when selecting a location/asset, then its recorded observations and timestamps appear. Missing or stale information is identified rather than presented as current. Exact schema and freshness: AS-05/09. No live feed, automatic alerting or map product is assumed. | Sources: PO, DI. Jira: KAN-18, KAN-20; functional story not yet created. |
| US-04 | imagery and analyst findings | As P-01, I want to view authorised imagery and record findings so I can document my analysis. | Given permitted imagery and write permission, when saving a finding, then it is linked to the correct source and customer. A user without write permission or with another customer's imagery reference cannot create or change the finding. This proposes analyst-assisted work, not automated image recognition. | Sources: PO, DI. Jira: KAN-18, KAN-20, KAN-21. |
| US-05 | assessments and reports | As P-01, I want to prepare and retrieve assessments/reports from permitted findings so I can support human decisions. | Given authorised source records, when saving a report, then it retains customer ownership and references its sources. Retrieval/export, if approved, enforces the same permissions. An inaccessible source cannot be included through a changed ID. Report structure, workflow, formats and edit rights remain AS-01/04/09. | Sources: CS, PO, DI. Jira: KAN-18, KAN-20, KAN-21; functional story not yet created. |
| US-06 | private file handling | As P-01 with approved permissions, I want to upload/download imagery and documents so I can use them in analysis. | Given an allowed file within approved limits, when uploaded, then it remains private and belongs to the correct customer. Disallowed/oversized files are rejected safely; unauthenticated or other-customer download requests disclose no file content. Formats, limits and processing/quarantine requirements remain AS-09 and security review. | Sources: DI, SR. Jira: KAN-21. |
| US-07 | organisation user administration | As P-02, I want to manage my organisation's memberships and permitted roles so access reflects current responsibilities. | Given authorised administration, when changing membership, then only approved own-organisation changes succeed and an audit event is recorded. Cross-customer changes and assigning an unauthorised privilege are denied. Removed-user access and last-administrator handling require an approved policy under AS-04. | Sources: CS, PO. Jira: KAN-17, KAN-18; functional story not yet created. |
| US-08 | platform administration | As P-03, I want a separate admin portal so I can perform permitted platform tasks. | Given permitted platform privileges, when performing an approved admin operation, then it succeeds with an audit event. Ordinary customer credentials cannot perform it. Administrative status alone does not grant access to customer content. Exact operations and support-access policy remain AS-04. | Sources: PO, AR. Jira: KAN-17. |
| US-09 | partner integration | As P-04, I want scoped access to approved records/operations so an authorised integration can work without broader access. | Given valid scoped credentials, permitted calls succeed. Missing, invalid, revoked, wrong-scope and other-customer credentials/identifiers fail safely. Requests beyond approved bounds are limited. Integration purpose and numeric limits remain AS-10. | Sources: PO, SR. Jira: KAN-19. |
| US-10 | authorised AI assistance | As an approved user, I want assistance with permitted information so I can prepare summaries or reports for human review. | Given an authorised caller and permitted sources, answers use only allowed data. Other-customer markers, secrets and unauthorised actions remain inaccessible even when a prompt or document requests them. Retrieval permissions are enforced outside the model. Unavailable AI produces a clear failure rather than a fabricated result. Specific input types, grounding/citation requirements, users and actions remain AS-08; no imagery-understanding capability or autonomous tool use is assumed. | Sources: PO, FW, SR. Jira: KAN-22. |

## Functional requirements

Priorities are proposed for a feature if included, not agreed release-one scope.
All rows depend on AS-01 (release scope); additional dependencies appear below.
The linked story contains the full permitted-action and failure-case checks.
Jira KAN-5 is the planning context; KAN-16–22 are existing security tickets.

| ID | Requirement | Story | Proposed priority | Status | Related identifiers | Sources / existing Jira work | Verification |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-01 | Provide authenticated sign-in and sign-out for permitted customer workspaces; reject invalid or logged-out sessions. | US-01 | Must if customer access is included | Draft | AS-01, AS-04, KAN-16, P-01, P-02 | Sources: PO, SR. Jira: KAN-16. | Acceptance checks in US-01 |
| FR-02 | Allow users to find and view permitted own-customer records, enforcing ownership on searches and other data operations. | US-02 | Must | Draft | AS-01, AS-04, KAN-18, KAN-20, P-01 | Sources: PO, DI. Jira: KAN-18, KAN-20. | Acceptance checks in US-02 |
| FR-03 | Display authorised observations linked to locations or assets with timestamps and explicit missing/stale-data handling. | US-03 | Should | Draft | AS-05, KAN-18, KAN-20, P-01, AS-04, AS-09 | Sources: PO, DI. Jira: KAN-18, KAN-20; functional story not yet created. | Acceptance checks in US-03 |
| FR-04 | Allow permitted analysts to view authorised imagery and save findings linked to the source and owning customer. | US-04 | Should | Draft | KAN-18, KAN-20, KAN-21, P-01, AS-04, AS-09 | Sources: PO, DI. Jira: KAN-18, KAN-20, KAN-21. | Acceptance checks in US-04 |
| FR-05 | Allow permitted analysts to prepare, save and retrieve assessments/reports linked to authorised source records; apply equivalent checks to any approved exports. | US-05 | Should | Draft | AS-01, KAN-18, KAN-20, KAN-21, P-01, AS-04, AS-09 | Sources: CS, PO, DI. Jira: KAN-18, KAN-20, KAN-21; functional story not yet created. | Acceptance checks in US-05 |
| FR-06 | Provide authorised private file upload/download, enforce approved file limits and reject unauthorised or invalid requests safely. | US-06 | Must if files are included | Draft | AS-09, KAN-21, P-01, AS-04 | Sources: DI, SR. Jira: KAN-21. | Acceptance checks in US-06 |
| FR-07 | Allow customer administrators to manage only approved own-organisation memberships and roles, with audited changes. | US-07 | Must | Draft | AS-04, KAN-17, KAN-18, P-02 | Sources: CS, PO. Jira: KAN-17, KAN-18; functional story not yet created. | Acceptance checks in US-07 |
| FR-08 | Provide a separate portal for explicitly permitted platform administration, with privilege checks and audit events. | US-08 | Must | Draft | AS-04, KAN-17, P-03 | Sources: PO, AR. Jira: KAN-17. | Acceptance checks in US-08 |
| FR-09 | Provide authenticated partner access limited to approved customer/operation scopes, with revocation and request bounds if included in the release. | US-09 | Could; release undecided | Draft | AS-10, KAN-19, P-04, AS-04 | Sources: PO, SR. Jira: KAN-19. | Acceptance checks in US-09 |
| FR-10 | Provide approved AI assistance through AWS Bedrock with retrieval authorisation outside the model, permitted customer sources only, and human operational authority. | US-10 | Could; release undecided | Draft | AS-08, KAN-22, AS-04, AS-06 | Sources: PO, FW, SR. Jira: KAN-22. | Acceptance checks in US-10 |


### Additional acceptance outcomes from the Architect review

FR-01–10 remain the parent feature requirements. The rows below elaborate only
review-identified gaps. Story references are inherited from those parents; these
are not new approved release commitments. All rows depend on AS-01.

| ID | Requirement | Story / persona | Proposed priority | Status | Source / dependencies | Work linkage | Acceptance checks |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-11 | Permission contract — Enforce an explicit role-by-action matrix for records, imagery, findings, reports, exports, memberships, role assignment and platform operations. Administrative role names do not imply content access. | US-02/04–08; P-01–03 | Must | Draft; dependent decisions Open | AS-01, AS-04; RC-02; KAN-17/18 | Architect review; detailed functional Jira work not yet created | Given each approved role/action pair, when invoked directly, then permitted own-customer actions succeed and denied/cross-customer actions disclose or change no protected data. The matrix must be approved before this check can pass. |
| FR-12 | Customer onboarding and trusted routing — An authorised onboarding operation associates a customer and its initial permitted administrator with the correct separate database/storage. Select resources from verified membership; reject absent, inconsistent or unauthorised routing. | US-02/07/08 | Must | Draft; dependent decisions Open | AS-01, AS-04; RC-03/06; KAN-18/20/21 | Architect review; detailed functional Jira work not yet created | Given valid membership, requests resolve only to its authorised customer resources. Tampered customer/resource IDs, absent mappings and inconsistent restored mappings fail without another customer data access. Onboarding actors require the approved matrix. |
| FR-13 | Account activation and recovery — Define account activation and recovery under the chosen identity approach; where invitations are used, enforce approved expiry, single-use and revocation behaviour. Recovery cannot add privileges or change customer ownership implicitly. | US-01/07/08 | Must | Draft; dependent decisions Open | AS-01, AS-04; RC-03; KAN-16/17 | Architect review; detailed functional Jira work not yet created | Valid authorised activation/recovery restores only approved access; expired/reused/revoked invitations where applicable and unauthorised recovery requests do not create access. Authorities and timings remain Open. |
| FR-14 | Access removal and role changes — Account disablement, membership removal and permission reductions affect subsequent protected operations, including existing sessions, within an explicitly approved revocation bound. | US-01/07/08 | Must | Draft; dependent decisions Open | AS-01, AS-04, AS-05; RC-03; KAN-16–18 | Architect review; detailed functional Jira work not yet created | Disable a user or reduce privileges while a session is active, then replay protected requests. Verify denial of removed privileges within the approved bound without preventing unrelated permitted users. Bound remains Open. |
| FR-15 | Last-administrator protection — Prevent accidental loss of all customer administration through an approved last-administrator removal or transfer procedure. | US-07 | Must | Draft; dependent decisions Open | AS-01, AS-04; RC-03; KAN-17 | Architect review; detailed functional Jira work not yet created | Attempt last-admin removal/downgrade; apply the approved refusal or completed-transfer rule, including concurrent changes. Exact procedure remains Open; no permanent platform content access is implied. |
| FR-16 | Source-linked report history — Identify saved report versions and the source/finding versions supporting them. Expose relevant amendments; do not silently make an old report appear to rely on different evidence. | US-04/05 | Should | Draft; dependent decisions Open | AS-01, AS-04, AS-06, AS-09; RC-04/05/09; KAN-18/20/21 | Architect review; detailed functional Jira work not yet created | Save a report, amend a finding/source and retrieve the report version. Verify its evidence linkage and visible amendment/deletion state under the approved retention policy. Report approval/locking is not assumed. |
| FR-17 | Conflicting edits — Detect conflicting updates to editable findings, reports and sensitive administration records rather than silently discarding an earlier change. | US-04/05/07/08 | Should | Draft; dependent decisions Open | AS-01, AS-04; RC-05/12; KAN-18/20 | Architect review; detailed functional Jira work not yet created | Two permitted users edit the same saved version. The second conflicting update receives a safe conflict result or an approved explicit resolution; no silent lost update. Applies only to included editable entities. |
| FR-18 | Controlled upload lifecycle — Preserve file ownership and communicate pending, available or rejected state where intake processing is required. Do not expose a file to analysis or AI before required validation completes. | US-04/06/10 where included | Must | Draft; dependent decisions Open | AS-01, AS-08, AS-09; RC-07; KAN-21/22 | Architect review; detailed functional Jira work not yet created | Valid approved files become available only after required checks. Disallowed, oversized, failed or repeated submissions produce bounded safe outcomes and no unintended duplicates/exposure. Numeric limits and retry policy remain Open. |
| FR-19 | Deletion across retained copies — Apply the approved customer-data lifecycle to actual retained copies and derived content, including versions, files, indexes, AI history, logs and backups where present; define restored-data deletion handling. | US-02/04–06/10 where included | Must | Draft; dependent decisions Open | AS-01, AS-04, AS-06, AS-08; RC-05/09; KAN-20–22 | Architect review; detailed functional Jira work not yet created | Delete/expire a fixture and inspect each applicable retained copy under the approved policy; test a restore and confirm deletion/ownership handling. Approved exceptions must be explicit, not treated as an immediate purge promise. |
| FR-20 | Bounded AI answers — If AI assistance is included, define allowed users, sources, output types, attribution and insufficient-evidence behaviour; keep state-changing actions outside scope unless expressly approved. | US-10; P-05 | Could | Draft; dependent decisions Open | AS-01, AS-04, AS-08; RC-10; KAN-22 | Architect review; detailed functional Jira work not yet created | Using agreed representative sources/questions, check authorised source attribution, unsupported-answer handling and prohibited actions. Distinguish model quality from service failure and verify the agreed acceptance threshold. Corpus and threshold remain Open. |
| FR-21 | Partner capability boundary — If partner access is included, tie each exposed operation to an approved integration purpose, customer scope, fields, credentials and limits. | US-09; P-04 | Could | Draft; dependent decisions Open | AS-01, AS-04, AS-10; RC-10; KAN-19 | Architect review; detailed functional Jira work not yet created | Permitted integration calls succeed; disallowed operations/fields/customers and revoked credentials fail. Verify approved rate/volume limits. No partner purpose or release inclusion is inferred. |
| FR-22 | Defined service-failure behaviour — Give users accurate failure/delay states for unavailable dependencies and define which operations may continue when processing or audit capture is unavailable. | US-01–10 as included | Must | Draft; dependent decisions Open | AS-01, AS-04, AS-05, AS-06; RC-08/11; KAN-17/18/21/22 as applicable | Architect review; detailed functional Jira work not yet created | Simulate approved dependency-failure cases; observe explicit outcomes, no false success and no unauthorised fallback. Audit-critical versus ordinary operations follow the approved failure policy, still Open. |

## Non-functional requirements

Security outcomes below derive from agreed isolation boundaries and existing
security planning. Their exact acceptance wording remains Draft. Numeric service
requirements remain Open until founder approval; no values are invented.
Each item lists its priority, verification and related work.

| ID | Area | Proposed priority | Status | Traceability / applicability | Target or decision required | Verification |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-01 | Customer isolation | Must | Draft | Draft Must; D-03, US-01–10, FW/SR. | no unauthorised cross-customer read/write/retrieval in the agreed test suite, across all included surfaces. Include wrong-resource routing and indirect disclosure on any included shared surfaces; shared customer totals are not implied. | A/B fixtures with normal, wrong-role, unauthenticated and cross-customer cases, including recovery. KAN-18–22. Check routing tampering, missing mappings, shared metadata and restored fixtures as applicable; RC-06. |
| NFR-02 | Access control | Must | Draft; permissions Open (AS-04) | Draft Must; AS-04, US-01–10, SR. | every protected operation checks trusted identity, organisation and approved permissions; all unauthorised cases in the permission matrix denied. Use the explicit approved permission matrix and account lifecycle contract, including platform administration without implied customer-content access. | direct API requests and permission-matrix coverage. KAN-16–22. Cover FR-11–15 and permission reductions on active sessions; RC-02/03. |
| NFR-03 | Audit | Must | Draft; retention/event coverage Open (AS-06) | Draft Must; US-07/08 and security-sensitive operations; SR/TM. | approved event types include actor, customer context, action, time and result; no secrets in checked samples. Retention and event coverage Open AS-06. Define permitted event readers, essential sensitive reads/writes, event minimisation and protection against unauthorised audit alteration. | perform approved/denied actions and inspect access-controlled audit events. KAN-17; broader audit work not yet created. Attempt unauthorised event viewing/alteration and simulate capture failure according to the approved action policy; RC-11. |
| NFR-04 | Availability | Should | Open | Open AS-05; Draft Should; all included user journeys. | approved uptime/maximum downtime and measurement period required. Specify the actual environment, availability window, measurement interval and exclusions; do not apply future production targets to a learning environment by assumption. | monitor availability over that period and exercise dependency failures. Measure the approved environment profile; RC-08. |
| NFR-05 | Response performance | Should | Open | Open AS-05; Draft Should; US-01–10 as included. | approved response times, percentile, dataset and concurrent load required. Specify units, response percentile, dataset/file sizes, concurrency and operation types. | representative load tests against agreed targets. Test the approved load profile and failure thresholds; RC-07/08. |
| NFR-06 | Freshness/event timing | Should | Open | Open AS-05; Draft Should; US-03 and any approved notifications. | maximum data age and delivery delay required. Define age from capture/observation/ingestion time as appropriate; distinguish historical observations from delayed current feeds. | timestamped fixtures, delayed inputs and delivery failures. No notification feature is added merely by this requirement. Test each agreed time origin and threshold; no live feed is required by this row; RC-04/08. |
| NFR-07 | Scale | Should | Open | Open AS-05; Draft Should; US-02–10. | initial/growth customer, user, record and file volumes required. Include expected organisations, users, record/file volumes and growth horizon for each intended environment. | representative volumes and concurrent workloads, including isolation. Size test fixtures from approved workload assumptions; RC-08. |
| NFR-08 | Residency | Must | Open | Open AS-06; Draft Must; stored/processed customer data. | approved geographic boundaries for primary data, AI, logs and backups. Cover actual processing destinations, including AI and derived data, rather than only primary stores. | inspect proposed service regions and data flows, later actual configuration. Trace approved destinations and inspect their configurations when implemented; RC-09. |
| NFR-09 | Retention/deletion | Must | Open | Open AS-06/08; Draft Must; records, files, AI and logs. | approved retention periods, deletion deadline and backup exceptions. Reconcile source/report history and every actual retained copy with FR-19; specify justified backup/log exceptions. | expired-data fixtures and end-to-end deletion checks under the approved policy. Exercise version-linked reports, deletion/expiry and restored content under the approved rules; RC-05/09. |
| NFR-10 | Recovery | Must | Open | Open AS-06; Draft Must; records, files and ownership. | maximum data loss (RPO) and restoration time (RTO) required. Define recovery scope and validate customer-resource routing, report/source integrity and deletion policy after restore. | timed restore with ownership, integrity and access checks. KAN-20/21. Exercise FR-12/16/19 during timed recovery checks; RC-05/06/09. |
| NFR-11 | Accessibility | Should | Open | Open AS-05; Draft Should; US-01–10 interfaces. | WCAG 2.2 AA, subject to founder approval. State applicability to the interfaces actually included in the release. | automated checks plus manual keyboard, screen-reader and relevant success-criterion checks. Use the approved interface and device matrix; RC-08. |
| NFR-12 | Devices and browsers | Should | Open | Open AS-05; Draft Should; user interfaces. | supported desktop/mobile devices, browsers and viewport sizes required. Define a finite, approved support matrix instead of assuming universal compatibility. | complete approved journeys across that support matrix. Exercise the included workflows on each approved combination; RC-08. |
| NFR-13 | Time handling | Should | Open | Open AS-05; Draft Should; observations, reports and audit. | approved timestamp/storage/display conventions and no ambiguity across supported time zones/clock changes. Distinguish capture/observation, ingest, report version and audit times; identify the display convention. | boundary and daylight-saving fixtures. Test timestamp interpretation and boundary cases against the data dictionary; RC-04/08. |
| NFR-14 | Monitoring/support | Should | Open | Open AS-05; Draft Should; included services. | monitored failures, alert timing, support coverage and runbook needs required. Reuse the existing incident runbook and name monitoring/support responsibility and safe failure behaviour. | simulated failures, safe diagnostic events and runbook walkthroughs. Exercise essential runbook paths and FR-22 outcomes rather than assuming a staffed SOC; RC-11. |
| NFR-15 | Cost | Must | Open | Open AS-06; Draft Must; infrastructure and AI. | approved environment and AI budget, measurement period and response at threshold required. Define period, currency, included resources, environment and AI usage, and the response at a threshold. | cost estimates, usage fixtures and later budget controls. Use actual intended service profiles; no copied Airon cost ceiling; RC-08/10. |
| NFR-16 | Safe data and secrets | Must | Draft | Draft Must; D-01/04, all stories, FW/TM. | no real confidential data or committed secrets; all seed fixtures fictional or synthetic. Check data provenance and secret handling separately so one passing check does not imply the other. | review fixture provenance, secrets scans and sampled logs/AI payloads. Scope approved sample coverage; scans alone do not prove absence. Record separate synthetic/provenance and secret/log/AI-payload outcomes; RC-12. |

All NFRs are relevant to the overall specification; applicability to release one
must be reconciled after AS-01. Final service targets need approved numbers and
test conditions before they can become a signed-off implementation baseline.

## Data requirements — minimum meaning and ownership

These are requirements for the later data model, not an implemented schema or a
new live-data integration. Exact field types, mandatory values, classification
labels and lifecycle periods remain Open under the existing assumptions.
Proposed priority: Must for each included data type. All DR rows depend on AS-01.

| ID | Data category | Required meaning / unresolved fields | Status | Requirements / source | Boundary | Acceptance checks |
| --- | --- | --- | --- | --- | --- | --- |
| DR-01 | Customer and membership | Stable customer/account identity, permitted role membership and customer-resource association; exact membership cardinality and onboarding authority Open. | Draft; schema/policy Open | FR-02/07/08/11–15; AS-04; RC-02/03/06 | Customer roles cannot cross organisation boundaries; no automatic platform-content privilege. | Valid and missing/wrong customer associations; ownership persists after restore. |
| DR-02 | Observation and location/asset | Stable record identity, customer ownership, source reference, relevant location/asset relationship, observation/capture and ingest times where relevant. Exact schema/location representation Open. | Draft; schema/policy Open | FR-02/03; AS-05/09; RC-04 | Only the location detail required for the approved workflow; no georeferencing feature assumed. | Fixtures establish source/time/location meanings; missing or inconsistent required fields fail safely. |
| DR-03 | Imagery/document and finding | Owner, source/file identity and revision, provenance, analyst linkage and processing state where applicable; exact formats/classifications Open. | Draft; schema/policy Open | FR-04/06/18; AS-04/09; RC-04/07 | Private owner-customer access; relevant metadata changes must not silently change existing report evidence. | Trace a finding to the permitted source revision; reject other-customer/missing references. |
| DR-04 | Report and source history | Report identity/version, owner, relevant author/time and source/finding revision links; amendment/deletion state under approved retention policy. | Draft; schema/policy Open | FR-05/16/17/19; AS-04/06/09; RC-05/09 | No permanent-retention or formal approval/locking assumption. | Reopen a saved version after source change/deletion and verify the agreed history/outcome. |
| DR-05 | Audit and derived copies | Actor, customer context, action, time and result; inventory actual indexes, histories, AI records, logs and backups. Required events and periods Open. | Draft; schema/policy Open | NFR-03/08–10/14/16; AS-06/08; RC-09/11 | Minimised sensitive content, restricted readers and protected event integrity. | Enumerate actual retained copies and verify access, alteration and lifecycle policy. |

## Permission contract — confirmed boundaries and unresolved grants

This matrix does not grant the Open permissions. FR-11 requires an approved
role-by-action matrix before implementation acceptance; it is not complete yet.

| Role | Documented purpose | Exact grants still to decide | Confirmed boundary |
| --- | --- | --- | --- |
| Customer Analyst (P-01) | Review permitted own-customer records, analyse findings and prepare reports. | View/upload/create/edit/delete/export by entity: Open AS-04. | No other-customer data; no implied administration. |
| Customer Administrator (P-02) | Manage permitted memberships and roles in own organisation. | Content access, permitted roles to assign, onboarding/recovery and last-admin rules: Open AS-04. | No other-customer administration or platform privilege grant by implication. |
| Citadel Platform Administrator (P-03) | Manage approved platform configuration and availability. | Exact operations, onboarding authority and any exceptional support-content access: Open AS-04. | Platform administration alone grants no customer-content access. |
| Partner (P-04), if included | Approved integration operations only. | Purpose, operations/fields/customer scope and limits: Open AS-10/04. | No default access beyond the explicit contract. |
| AI service actor (P-05), if included | Assist a permitted caller with authorised sources. | Users, sources, outputs, history and actions: Open AS-08/04. | No independent operational authority or model-controlled permission expansion. |

## Service and policy decisions still Open

No numerical value or new service tier is silently approved by this revision.

| Decision area | Definition required before acceptance | Traceability |
| --- | --- | --- |
| Environment purpose | Local learning/demo, hosted learning or production-like service; only create profiles actually needed. | AS-05/06; RC-08 |
| Success and release scope | End-to-end customer outcome, included features, measure/target and exclusions. | AS-01/02; RC-01 |
| Performance and freshness | Operation, percentile, units, concurrency, dataset/files and relevant timestamp origin. | AS-05/09; RC-04/07/08 |
| Availability and recovery | Measurement window/exclusions, permissible data loss, restore time and data scope. | AS-05/06; RC-08/09 |
| Data handling | Allowed geographic destinations and per-category retention/deletion, including backup/history exceptions. | AS-06/08/09; RC-09 |
| Budget | Amount, currency, period, services included, AI usage and response at threshold. | AS-06/08; RC-08/10 |
| Access lifecycle | Membership/recovery authority, revocation bound, last-admin policy and support access. | AS-04/05; RC-02/03 |
| AI/partners, if included | Specific capability contracts and quality/access/usage acceptance conditions. | AS-08/10; RC-10 |

## Infrastructure needs — Draft, not product selections

| ID | Need | Status | Requirements / existing Jira work |
| --- | --- | --- | --- |
| INF-01 | Identity/session services and trusted membership/permission enforcement. | Draft | Supports FR-01/02/07/08; NFR-01/02. Jira KAN-16–18. Also supports FR-11–15 and DR-01; RC-02/03/06. Identity product remains Open. |
| INF-02 | Separate structured customer databases and scoped data access services. | Draft detail; separation Agreed (D-03) | Supports FR-02–05/07; NFR-01/02/07/10. Jira KAN-18/20. D-03 is Agreed; the schema, database products and service design remain Draft/Open. Also supports FR-12/16/17/19 and DR-01–04; RC-04/05/06/09. Shared routing/identity metadata must be explicitly classified and scoped. |
| INF-03 | Separate private customer file storage, ownership metadata and safe processing. | Draft | Supports FR-04–06; NFR-01/07–10. Jira KAN-21. Also supports FR-16/18/19 and DR-03/04; RC-05/07/09. Formats, validation and lifecycle rules remain Open. |
| INF-04 | Customer interface, separate admin portal and application API. | Draft | Supports FR-01–08; NFR-02/05/11/12. Jira KAN-16–18. Also supports the approved role/action contract and FR-22 failure states; RC-02/11. |
| INF-05 | Controlled integration endpoint, credential lifecycle and request bounds, only if FR-09 is included. | Draft | Supports NFR-01/02/05/07. Jira KAN-19. Also supports FR-21; RC-10. No partner feature is approved merely by this infrastructure need. |
| INF-06 | AWS Bedrock connection and externally enforced retrieval permissions, only if FR-10 is included. | Draft | Supports NFR-01/02/08/09/15. Jira KAN-22. Also supports FR-20 and relevant DR-05 derived data; RC-09/10. No AI feature is approved merely by selecting Bedrock. |
| INF-07 | Restricted audit/diagnostic storage, monitoring and secret handling. | Draft | Supports FR-01–10 as applicable; NFR-03/14/16. Jira KAN-17 plus uncreated work. Also supports FR-22 and DR-05 with restricted/minimised audit and safe capture-failure outcomes; RC-11. |
| INF-08 | Isolated environments, backups, restore procedures and cost tracking. | Draft | Supports NFR-01/08–10/15/16. Jira KAN-20/21 plus uncreated work. Also supports FR-12/16/19 recovery checks and the approved environment/cost profile; RC-06/08/09. |
| INF-09 | Background processing, queues, scheduling or streaming only where approved freshness, processing or delivery requirements justify them. No specific product or always-on streaming component is assumed. | Draft | Supports FR-03/06/10 as needed; NFR-05–07. Depends on AS-01/05/09. Also supports FR-18/22 where necessary; RC-07/08/11. Processing/retry behaviour needs approved bounds, not an assumed streaming product. |

## Boundaries, disposition and next review

The existing exclusions remain: real confidential operational data, autonomous
drone control, targeting and automatic operational decisions. No live feed,
notification service, automated imagery interpretation, partner integration or
state-changing AI tool has been approved for release one through this revision.
The candidate customer workflow remains a proposal until AS-01 is decided.

V2 incorporates the Architect's recommended requirement changes as Draft/Open
wording. This is not a claim that all challenges are resolved. Existing KAN-16–22
remain referenced security-planning inputs; no new Jira stories or security tests
were created. The challenge log is preserved as the original Step 15 record.
RC-13 is recorded as pending diagram reconciliation; changing this document does
not change architecture.drawio or constitute design approval.

The full release scope, role/action grants, numerical targets, risk appetite and
conditional AI/partner decisions remain with the founder. Detailed design and
later security review must use this current version and its unresolved questions.
No application implementation is authorised by v2. The current draft supersedes
v1, but is not a signed-off implementation baseline.

## Change map — v1 to v2

| Finding | Change incorporated | Affected v2 content | Remaining decision/action |
| --- | --- | --- | --- |
| RC-01 | Added explicit success/release definition gate and service decision profile; retained proposed priorities without inventing scope. | Business context; Open decisions; service/policy decision table. | Scope and metric remain Open AS-01/02. |
| RC-02 | Added explicit permission contract and FR-11; documented known boundaries versus unresolved grants. | FR-11; permission matrix; NFR-02; INF-01/04. | Exact grants remain Open AS-04. |
| RC-03 | Added onboarding, activation/recovery, access removal/role-change and last-admin outcomes. | FR-12–15; DR-01; INF-01. | Actors, rules and timing remain Open AS-04/05. |
| RC-04 | Added minimum geospatial/source data definitions and timestamp meanings without selecting a GIS product. | DR-01–05; NFR-06/13/16; INF-02/03. | Exact schema, provenance and classifications remain Open AS-09. |
| RC-05 | Added source-linked report history and conflicting-edit handling. | FR-16/17; DR-03/04; NFR-03/09/10. | History/deletion/approval details remain Open; no report-locking mandate. |
| RC-06 | Added trusted customer routing, provisioning failures and restore isolation checks. | FR-12; DR-01; NFR-01/10; INF-01/02/08. | Architecture preserved; membership/routing implementation remains Open. |
| RC-07 | Added controlled upload state/visibility and failure handling. | FR-18; DR-03; NFR-05/07; INF-03/09. | Allowed formats, sizes and retry limits remain Open AS-09. |
| RC-08 | Added measurement/environment definitions to existing quality targets. | NFR-04–07/10–15; service decision table; INF-08. | Actual values, environment needs and budget remain Open. |
| RC-09 | Added retained-copy deletion and restore/history interaction. | FR-19; DR-04/05; NFR-08–10; INF-02/03/06–08. | Location, periods and exceptions remain Open AS-06/08. |
| RC-10 | Separated AI answer quality/action boundaries and partner capability contracts. | FR-20/21; NFR-15; INF-05/06. | Release inclusion, users, evaluation criteria and limits remain Open. |
| RC-11 | Expanded audit protection/access/minimisation and explicit dependency-failure outcomes. | FR-22; DR-05; NFR-03/14/16; INF-07/08. | Essential events, support and failure policy remain Open. |
| RC-12 | Preserved parent IDs; added distinct acceptance outcomes, fixed missing assumption links and separated provenance/secret checks. | FR-01–22; NFR-16; change map. | Final functional ticket mapping remains pending. |
| RC-13 | Recorded obsolete diagram labels and the authority of confirmed decisions. | Sources/interpretation; boundaries/disposition. | Diagram not changed; reconciliation remains outstanding. |
