# Citadel Operations — product requirements v1

Fictional company for training purposes. Use fictional or synthetic data only.

Owner and approver: founder. Prepared by AI Product Owner support.
Date: 23 December 2026. Status: DRAFT — NOT SIGNED OFF.
Revision: Step 9 table presentation of the first draft; no new founder decisions.
Scope: Session 2 product requirements, before architecture and security review.
This document does not authorise implementation or establish release-one scope.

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
provide the company context. Existing diagrams have not been independently
verified against current decisions during this requirements review.

Source abbreviations: CS = Company story; PO = Product overview; DI = Data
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
| FR-03 | Display authorised observations linked to locations or assets with timestamps and explicit missing/stale-data handling. | US-03 | Should | Draft | AS-05, KAN-18, KAN-20, P-01 | Sources: PO, DI. Jira: KAN-18, KAN-20; functional story not yet created. | Acceptance checks in US-03 |
| FR-04 | Allow permitted analysts to view authorised imagery and save findings linked to the source and owning customer. | US-04 | Should | Draft | KAN-18, KAN-20, KAN-21, P-01 | Sources: PO, DI. Jira: KAN-18, KAN-20, KAN-21. | Acceptance checks in US-04 |
| FR-05 | Allow permitted analysts to prepare, save and retrieve assessments/reports linked to authorised source records; apply equivalent checks to any approved exports. | US-05 | Should | Draft | AS-01, KAN-18, KAN-20, KAN-21, P-01 | Sources: CS, PO, DI. Jira: KAN-18, KAN-20, KAN-21; functional story not yet created. | Acceptance checks in US-05 |
| FR-06 | Provide authorised private file upload/download, enforce approved file limits and reject unauthorised or invalid requests safely. | US-06 | Must if files are included | Draft | AS-09, KAN-21, P-01 | Sources: DI, SR. Jira: KAN-21. | Acceptance checks in US-06 |
| FR-07 | Allow customer administrators to manage only approved own-organisation memberships and roles, with audited changes. | US-07 | Must | Draft | AS-04, KAN-17, KAN-18, P-02 | Sources: CS, PO. Jira: KAN-17, KAN-18; functional story not yet created. | Acceptance checks in US-07 |
| FR-08 | Provide a separate portal for explicitly permitted platform administration, with privilege checks and audit events. | US-08 | Must | Draft | AS-04, KAN-17, P-03 | Sources: PO, AR. Jira: KAN-17. | Acceptance checks in US-08 |
| FR-09 | Provide authenticated partner access limited to approved customer/operation scopes, with revocation and request bounds if included in the release. | US-09 | Could; release undecided | Draft | AS-10, KAN-19, P-04 | Sources: PO, SR. Jira: KAN-19. | Acceptance checks in US-09 |
| FR-10 | Provide approved AI assistance through AWS Bedrock with retrieval authorisation outside the model, permitted customer sources only, and human operational authority. | US-10 | Could; release undecided | Draft | AS-08, KAN-22 | Sources: PO, FW, SR. Jira: KAN-22. | Acceptance checks in US-10 |

## Non-functional requirements

Security outcomes below derive from agreed isolation boundaries and existing
security planning. Their exact acceptance wording remains Draft. Numeric service
requirements remain Open until founder approval; no values are invented.
Each item lists its priority, verification and related work.

| ID | Area | Proposed priority | Status | Traceability / applicability | Target or decision required | Verification |
| --- | --- | --- | --- | --- | --- | --- |
| NFR-01 | Customer isolation | Must | Draft | Draft Must; D-03, US-01–10, FW/SR. | no unauthorised cross-customer read/write/retrieval in the agreed test suite, across all included surfaces. | A/B fixtures with normal, wrong-role, unauthenticated and cross-customer cases, including recovery. KAN-18–22. |
| NFR-02 | Access control | Must | Draft; permissions Open (AS-04) | Draft Must; AS-04, US-01–10, SR. | every protected operation checks trusted identity, organisation and approved permissions; all unauthorised cases in the permission matrix denied. | direct API requests and permission-matrix coverage. KAN-16–22. |
| NFR-03 | Audit | Must | Draft; retention/event coverage Open (AS-06) | Draft Must; US-07/08 and security-sensitive operations; SR/TM. | approved event types include actor, customer context, action, time and result; no secrets in checked samples. Retention and event coverage Open AS-06. | perform approved/denied actions and inspect access-controlled audit events. KAN-17; broader audit work not yet created. |
| NFR-04 | Availability | Should | Open | Open AS-05; Draft Should; all included user journeys. | approved uptime/maximum downtime and measurement period required. | monitor availability over that period and exercise dependency failures. |
| NFR-05 | Response performance | Should | Open | Open AS-05; Draft Should; US-01–10 as included. | approved response times, percentile, dataset and concurrent load required. | representative load tests against agreed targets. |
| NFR-06 | Freshness/event timing | Should | Open | Open AS-05; Draft Should; US-03 and any approved notifications. | maximum data age and delivery delay required. | timestamped fixtures, delayed inputs and delivery failures. No notification feature is added merely by this requirement. |
| NFR-07 | Scale | Should | Open | Open AS-05; Draft Should; US-02–10. | initial/growth customer, user, record and file volumes required. | representative volumes and concurrent workloads, including isolation. |
| NFR-08 | Residency | Must | Open | Open AS-06; Draft Must; stored/processed customer data. | approved geographic boundaries for primary data, AI, logs and backups. | inspect proposed service regions and data flows, later actual configuration. |
| NFR-09 | Retention/deletion | Must | Open | Open AS-06/08; Draft Must; records, files, AI and logs. | approved retention periods, deletion deadline and backup exceptions. | expired-data fixtures and end-to-end deletion checks under the approved policy. |
| NFR-10 | Recovery | Must | Open | Open AS-06; Draft Must; records, files and ownership. | maximum data loss (RPO) and restoration time (RTO) required. | timed restore with ownership, integrity and access checks. KAN-20/21. |
| NFR-11 | Accessibility | Should | Open | Open AS-05; Draft Should; US-01–10 interfaces. | WCAG 2.2 AA, subject to founder approval. | automated checks plus manual keyboard, screen-reader and relevant success-criterion checks. |
| NFR-12 | Devices and browsers | Should | Open | Open AS-05; Draft Should; user interfaces. | supported desktop/mobile devices, browsers and viewport sizes required. | complete approved journeys across that support matrix. |
| NFR-13 | Time handling | Should | Open | Open AS-05; Draft Should; observations, reports and audit. | approved timestamp/storage/display conventions and no ambiguity across supported time zones/clock changes. | boundary and daylight-saving fixtures. |
| NFR-14 | Monitoring/support | Should | Open | Open AS-05; Draft Should; included services. | monitored failures, alert timing, support coverage and runbook needs required. | simulated failures, safe diagnostic events and runbook walkthroughs. |
| NFR-15 | Cost | Must | Open | Open AS-06; Draft Must; infrastructure and AI. | approved environment and AI budget, measurement period and response at threshold required. | cost estimates, usage fixtures and later budget controls. |
| NFR-16 | Safe data and secrets | Must | Draft | Draft Must; D-01/04, all stories, FW/TM. | no real confidential data or committed secrets; all seed fixtures fictional or synthetic. | review fixture provenance, secrets scans and sampled logs/AI payloads. Scope approved sample coverage; scans alone do not prove absence. |

All NFRs are relevant to the overall specification; applicability to release one
must be reconciled after AS-01. Final service targets need approved numbers and
test conditions before they can become a signed-off implementation baseline.

## Infrastructure needs — Draft, not product selections

| ID | Need | Status | Requirements / existing Jira work |
| --- | --- | --- | --- |
| INF-01 | Identity/session services and trusted membership/permission enforcement. | Draft | Supports FR-01/02/07/08; NFR-01/02. Jira KAN-16–18. |
| INF-02 | Separate structured customer databases and scoped data access services. | Draft detail; separation Agreed (D-03) | Supports FR-02–05/07; NFR-01/02/07/10. Jira KAN-18/20. D-03 is Agreed; the schema, database products and service design remain Draft/Open. |
| INF-03 | Separate private customer file storage, ownership metadata and safe processing. | Draft | Supports FR-04–06; NFR-01/07–10. Jira KAN-21. |
| INF-04 | Customer interface, separate admin portal and application API. | Draft | Supports FR-01–08; NFR-02/05/11/12. Jira KAN-16–18. |
| INF-05 | Controlled integration endpoint, credential lifecycle and request bounds, only if FR-09 is included. | Draft | Supports NFR-01/02/05/07. Jira KAN-19. |
| INF-06 | AWS Bedrock connection and externally enforced retrieval permissions, only if FR-10 is included. | Draft | Supports NFR-01/02/08/09/15. Jira KAN-22. |
| INF-07 | Restricted audit/diagnostic storage, monitoring and secret handling. | Draft | Supports FR-01–10 as applicable; NFR-03/14/16. Jira KAN-17 plus uncreated work. |
| INF-08 | Isolated environments, backups, restore procedures and cost tracking. | Draft | Supports NFR-01/08–10/15/16. Jira KAN-20/21 plus uncreated work. |
| INF-09 | Background processing, queues, scheduling or streaming only where approved freshness, processing or delivery requirements justify them. No specific product or always-on streaming component is assumed. | Draft | Supports FR-03/06/10 as needed; NFR-05–07. Depends on AS-01/05/09. |

## Boundaries and next review

Excluded: real operational data, autonomous drone control, targeting and automatic
operational decisions. Live satellite/drone integration, automated imagery
interpretation, notifications, AI tool actions and partner functionality are not
silently approved by appearing in the broader concept. First-release exclusions
beyond confirmed boundaries require AS-01.

Dependencies: permissions before finalising access tests; data model and approved
formats before detailed analysis/reporting acceptance; service/budget targets
before architecture sizing; AI scope before retrieval/action design. Security
review must challenge the full requirements and design, including poisoned
uploads, data leakage, privilege changes and tampering with report sources.

This draft references the seven existing security tickets and does not create Jira stories.
No final keep/change/add/retire backlog is approved. No security risk is accepted.
The next Product Owner iteration should resolve material open decisions with the
founder, one question at a time, then update and version this draft. Architecture
and security reviews follow only within the founder-authorised stages. The final
consolidated requirements and backlog require founder approval before publication
or implementation handover.
