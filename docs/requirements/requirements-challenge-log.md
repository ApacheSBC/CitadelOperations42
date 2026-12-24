# Citadel Operations — Step 15 requirements challenge

Fictional company for training purposes.
Status: DRAFT — findings and proposed responses for founder review.
Review owner: founder. Prepared: 23 December 2026.

## Role-attribution correction — 24 December 2026

The original generated exchanges below are preserved as the Step 15 history.
Their Product Owner responses must not be read as technical/security decisions
or specialist approval. The Architect owns technical recommendations and the
Security Engineer owns the securing approach. Corrected current design response:
[architect-response-v2.md](../architecture/architect-response-v2.md).
The Product Owner's job is to record agreed changes in requirements. V1/v2 remain
unchanged by this attribution correction; the founder retains decision authority.

## Review basis and limits

Baseline: product-requirements-v1.md, Step 9 table presentation.
SHA-256: 7796c23f188b0c9bfa3c2d7bcde03aa4bfa5c33f223108d734ace85629622ce3

Reviewed all 10 FRs, 16 NFRs, 10 stories, 9 infrastructure needs, 5 personas,
5 confirmed decisions and 10 assumption groups. Applied the saved Citadel architect
skill and Step 15 prompt. Existing architecture.drawio XML was also read to check
its labels; this is not a visual-layout assessment. Confluence and Jira context
was read earlier in this session; it has not been freshly revalidated for this log.
Evidence below identifies the local requirement IDs or exact local diagram labels.

The Architect and Product Owner exchanges below are two perspectives presented
by the same assistant, not independently run agents or an external assessment.
Product Owner responses are proposals; they do not represent founder approval.
Every finding remains Open. A blocker affects the specified design or acceptance
work, not this review or all unrelated work. These are requirements/documentation
findings and risk scenarios, not verified application vulnerabilities.

No requirements baseline, agreed architecture, permissions, risk appetite,
cloud resources or Jira records have been changed. No application or security
tests have been run. This is Step 15, not the Step 16 requirements revision or
Step 18 security review.

## What the draft already establishes well

- D-02 and D-03 preserve AWS Bedrock and separate customer databases/file storage.
- D-04 and FR-10 retain human operational authority.
- Stories contain relevant denied-access/failure cases, not only successful flows.
- Open targets and assumptions are labelled rather than silently treated as facts.
- Existing KAN-16–22 security work is referenced rather than recreated.

## RC-01 — Release scope and business acceptance remain undefined

Affected: AS-01–03; all FRs and stories; proposed priorities.
Evidence: the Functional requirements section explicitly says priorities do not
establish release-one scope; AS-02 has no success metric or target. FR-03–05, which
carry geospatial customer value, are proposed Shoulds while access/admin are Musts.
Type: gap / ambiguity.
Impact: a release could satisfy its selected administrative Musts without a
complete analyst workflow. This is an unresolved scope risk, not an agreed plan.
Blocker: YES — final release plan, value-based priorities and business acceptance;
not a blocker to reviewing the proposed capabilities.
Status: Open. Founder decision: approve the release boundary and business outcome.

Architect: “What can a customer actually complete in the first version? A list of
components is not yet a definition of a usable release.”
Product Owner response: “I have not secured a release decision. I propose expressing
the scope as an end-to-end customer workflow, then classifying supporting features.
Review observations/imagery, record findings and prepare a report is a candidate,
not an approved choice. I should propose a success measure with explicit conditions
for your decision, rather than invent a percentage.”
Proposed treatment: document one founder-approved release outcome, inclusion/
exclusion list and measurable acceptance definition. Detailed pricing/competitor
research is not a prerequisite unless it changes this scope or priority decision.

## RC-02 — Role names do not yet define enforceable permissions

Affected: P-01–03; AS-04; FR-02/04–08; NFR-02; INF-01/04.
Evidence: personas and US-07/08 explicitly leave exact permissions and platform
support-access policy open; tests refer to a permission matrix that is not present.
Type: gap / untestable.
Impact: architecture and QA cannot determine which operations are authorised.
Customer administration could accidentally be interpreted as content access or
permission to grant platform privileges.
Blocker: YES — authorisation model, admin data paths and permission test baseline.
Status: Open. Founder decision: exact role privileges and support-access policy.

Architect: “Can a customer administrator read imagery? Can a platform administrator
read a customer's report? The role labels do not answer either question.”
Product Owner response: “Correct. I propose a role-by-action matrix covering view,
upload, edit, delete, export, membership management and role assignment. Customer
administration should not imply unrestricted content access; platform content
access should require a separately defined policy if it is needed at all.”
Proposed treatment: draft the matrix for approval, including denied actions and
organisation boundaries. Do not select support-access exceptions for the founder.

## RC-03 — Login and user management omit a complete account lifecycle

Affected: FR-01/07/08; US-01/07/08; AS-04; INF-01; NFR-02.
Evidence: US-01 covers sign-in/logout; US-07 defers removed-user and last-admin
handling. There are no explicit invitation, first-admin onboarding, recovery,
disablement or active-session invalidation timing outcomes.
Type: gap / ambiguity.
Impact: a removed or downgraded user might retain access if active credentials
are not addressed. Initial onboarding and recovery could bypass normal permissions.
These are scenarios to prevent, not observed defects.
Blocker: YES — complete identity lifecycle and revocation/recovery acceptance.
Status: Open. Founder decision: administration/recovery authority and timing targets.

Architect: “Removing a membership is not the same as stopping an already signed-in
user. Who creates the first customer administrator, and who can recover access?”
Product Owner response: “Those behaviours are missing. I propose explicit checks
for onboarding, invitations where used, recovery, disablement, permission changes
and existing sessions. Last-admin removal should fail safely or follow a defined
transfer procedure. The founder must approve the rule and any timing.”
Proposed treatment: add separately testable lifecycle outcomes during Step 16,
not provider-specific implementation instructions or an arbitrary expiry value.

## RC-04 — Geospatial data lacks minimum meaning and provenance rules

Affected: FR-02–06; US-03–05; AS-09; NFR-06/13/16; INF-02/03.
Evidence: US-03 leaves schema/freshness open; v1 names observations, locations,
assets, imagery and findings but has no minimum entity/relationship definition.
Type: gap / ambiguity.
Impact: location, capture time and source relationships could be interpreted
differently across observations, imagery and reports. The data model cannot be
sized or tested reliably without the relevant metadata and relationships.
Blocker: YES — detailed data model and geospatial interpretation acceptance.
Status: Open. Founder decision: supported record types and relevant metadata.

Architect: “What makes an observation meaningful: which place, which time, which
source, and whose record? Are image pixels georeferenced, or simply viewed?”
Product Owner response: “We should define only the metadata needed for the approved
workflow: stable identity, customer ownership, source reference, relevant location
representation, observation/capture time and analyst linkage. Coordinate reference
systems and georeferencing rules are necessary only if that capability is included.
Manual fictional inputs do not require a live satellite/drone connection.”
Proposed treatment: prepare a minimal data dictionary and relationships with
field meanings, classifications and provenance checks; do not choose a full GIS
stack or add automated imagery analysis merely because this is geospatial work.

## RC-05 — Reports reference sources without defining change history

Affected: FR-04/05; US-04/05; AS-04/09; NFR-03/09; INF-02/03/07.
Evidence: US-05 requires source references but does not state what happens if a
source/finding is edited or deleted after a report is saved, or if edits overlap.
Type: gap / ambiguity.
Impact: a report could become impossible to reproduce or appear to support a
conclusion using different evidence. Confidentiality alone does not ensure trust.
Blocker: YES — report lifecycle and evidence-integrity acceptance, if reports
are included. Does not require a new report-approval role.
Status: Open. Founder decision: history, amendment/deletion and finalisation needs.

Architect: “If an analyst changes the finding tomorrow, does yesterday's report
quietly change meaning? A source link alone does not preserve its original evidence.”
Product Owner response: “I propose distinguishing drafts from saved report versions
and linking each saved version to the relevant source/finding versions. Changes
should be visible, and concurrent edits should not silently overwrite each other.
Whether reports need approval or locking remains a founder decision, not a feature
I can introduce automatically.”
Proposed treatment: specify proportionate version/history, conflict handling and
source-deletion behaviour, reconciled with retention/deletion policy in RC-09.

## RC-06 — Physical separation needs explicit trusted customer routing

Affected: D-03; FR-02/06/07/10; NFR-01/02/10; INF-01–03/06/08.
Evidence: v1 states separate databases/storage and trusted ownership, but no
explicit customer-onboarding/routing requirement identifies how shared application
services select each customer's resources or fail when membership/routing is invalid.
Type: gap / ambiguity / inference risk.
Impact: separate stores can still be selected incorrectly by a shared application.
Shared search, audit, exports or metadata could expose another customer's existence
or activity if later designed without customer boundaries.
Blocker: YES — shared service/data-boundary design and restore acceptance.
Status: Open. Founder decision: organisation-membership/onboarding rules and any
legitimate shared information; implementation options remain architecture work.

Architect: “Separate stores are the right agreed boundary, but what prevents a
valid Sentinel user from being routed to Northstar's store?”
Product Owner response: “I propose a requirement that verified membership controls
every customer-resource selection, that supplied customer identifiers cannot widen
access, and that absent or inconsistent mappings deny access. The same rule must
hold after onboarding, user changes and recovery. No database architecture change
is needed to make that requirement explicit.”
Proposed treatment: add customer provisioning/routing and failure cases; include
indirect disclosures where shared surfaces actually exist. No shared dashboard
or shared totals feature is assumed.

## RC-07 — Upload handling and limits are not yet testable

Affected: FR-04/06; US-06; AS-09; NFR-05/07/16; INF-03/09.
Evidence: the story defers types, limits and processing/quarantine requirements;
there is no defined point at which a file becomes available to analysis or AI.
Type: gap / untestable.
Impact: capacity, processing workflow and safe failure behaviour cannot be chosen
without knowing whether files are ordinary images, large geospatial rasters or PDFs.
Blocker: YES, conditional on file intake — detailed upload/processing design.
Status: Open. Founder decision: allowed formats, maximum sizes and intended use.

Architect: “Should a newly uploaded file be immediately visible, or only after
validation? What does the user see if processing fails?”
Product Owner response: “I propose an explicit pending/available/rejected lifecycle
where processing is needed, with ownership preserved and safe failure feedback.
We should approve only formats needed for the first workflow. Security review can
then specify proportionate validation and processing safeguards.”
Proposed treatment: define permitted intake, numerical bounds, visibility timing
and failed/repeated upload behaviour; do not pick a scanning product now.

## RC-08 — Service, recovery and budget targets cannot be sized together yet

Affected: NFR-04–07/10–15; AS-05/06; INF-04/08/09.
Evidence: availability, performance/load, scale, freshness, RPO/RTO, device support,
time conventions, monitoring and budget are labelled Open rather than quantified.
Type: untestable / gap. No infeasibility or actual cost conflict is established.
Impact: a “fast and resilient” design could be too expensive or fail the founder's
expectations. A learning environment and a future production service may need
different targets; neither tier should be silently assumed.
Blocker: YES — production sizing/cost and service acceptance baseline, not the
ability to sketch logical components or continue this review.
Status: Open. Founder decision: environment purpose, load and service/budget targets.

Architect: “I cannot honestly say the architecture meets a recovery or cost target
when neither target exists. Do we mean a local demonstration or a hosted service?”
Product Owner response: “I propose separate target profiles only for environments
we actually intend to use. We should agree expected workload and budget before
recommending availability/recovery values. I will not copy Airon's £50 ceiling
or introduce high-availability infrastructure without a Citadel need.”
Proposed treatment: define measurable targets with percentiles, load, time windows,
units and test conditions; confirm device/time support proportionately. Estimates
must be verified when a real hosting option is proposed.

## RC-09 — Data location, retention, deletion and recovery need one policy

Affected: NFR-08–10; AS-06/08/09; FR-04–06/10; INF-02/03/06–08.
Evidence: NFR-09 requests periods and backup exceptions but provides none; location,
recovery and conversation retention are also Open. No source-deletion/report-history
interaction is specified.
Type: gap / ambiguity.
Impact: retained reports, versions, AI context, audit and backups can conflict with
deleting source data. A restore could reintroduce deleted content without a policy.
Blocker: YES — storage/AI region choice and data lifecycle/recovery baseline.
Status: Open. Founder decision: allowed locations, per-data retention and deletion
rules, including justified backup exceptions and report-history needs.

Architect: “What does ‘delete a document’ mean when it appears in a report, search
index, backup or AI conversation? Those copies must not be forgotten.”
Product Owner response: “I propose covering every retained copy that actually exists,
with retention and deletion rules by data category. For AI, whether conversations
are stored must be decided first. Source traceability should be reconciled with
deletion rather than assuming permanent retention.”
Proposed treatment: a proportionate lifecycle policy covering primary stores,
derived data, history, logs and backups; synthetic-only data does not remove the
need to test that the intended deletion behaviour works.

## RC-10 — Optional AI and partner capabilities lack bounded purposes

Affected: FR-09/10; US-09/10; P-04/05; AS-08/10; INF-05/06; NFR-01/02/15.
Evidence: FR-09/10 are conditional Coulds; actual partner use cases, AI users,
actions, grounding/citation requirements and conversation handling are undecided.
Type: gap / ambiguity / untestable.
Impact: the architecture could accidentally assume live geospatial analysis,
state-changing AI tools or broad partner access that the founder never requested.
US-10's “clear failure rather than a fabricated result” covers service failure;
it does not define the quality of an apparently successful model answer.
Blocker: YES only if these features are designed for inclusion — model/retrieval,
tool/action, partner-access and evaluation design. Not a blocker to core-only work.
Status: Open. Founder decision: release inclusion and capability boundaries.

Architect: “Is the assistant summarising text, interpreting imagery, or changing
records? Does ‘Bedrock selected’ answer any of those questions?”
Product Owner response: “No. Bedrock fixes the provider, not the capabilities. If
included, I propose defining allowed sources/users, source attribution, behaviour
when evidence is insufficient, prohibited actions and representative answer checks.
Partner access should start with an actual customer integration need. Neither
feature should be added to the first release by assumption.”
Proposed treatment: write bounded capability contracts if included; otherwise
mark deferred and retain the agreed separation principle for future integration.
The later security review develops detailed AI abuse cases and controls.

## RC-11 — Audit and operational failure handling remain too broad

Affected: NFR-03/14/16; FR-01/04–08; INF-07/08; AS-05/06.
Evidence: event coverage/retention are Open; NFR-03 names actor/action/time/result
but does not state tamper protection, which sensitive reads are audited, audit
failure behaviour or responsibility for diagnostic/incident actions.
Type: gap / ambiguity.
Impact: Citadel may be unable to explain who viewed or changed sensitive evidence,
or may leak sensitive coordinates/documents through logs. An unavailable audit
service can have different consequences for an ordinary read and a role change.
Blocker: NO for an initial logical model; YES before audit-sensitive operations
and operational readiness criteria are signed off.
Status: Open. Founder decision: essential events, who can inspect them, retention,
support coverage and which actions may continue when audit/processing is unavailable.

Architect: “Logging an event is not enough if administrators can silently alter
it, or if its payload contains the customer's intelligence.”
Product Owner response: “I propose an explicit event/access policy, protection
against unauthorised alteration and minimised metadata. Record read/write and
administrative events according to the agreed risk, not every raw payload. The
existing incident runbook should be reused rather than creating another process.”
Proposed treatment: define essential audit and failure outcomes; security review
can challenge the required protection level. No new SOC or staffing model is implied.

## RC-12 — Broad rows and incomplete cross-links weaken traceability

Affected: all FRs/NFRs/INF needs; especially FR-05/07/10 and NFR-16.
Evidence: FR-07 combines membership changes, roles and audit; FR-05 combines report
creation/retrieval and conditional exports. FR-05's related-ID cell lists AS-01
but omits AS-04/09 named in US-05. NFR-16 combines data provenance and secret handling.
Type: ambiguity / gap. Grouped rows are not automatically invalid if checks separate
their outcomes, but currently some outcomes have no independently defined acceptance.
Impact: one passing happy path could be mistaken for completion of the whole
feature; unresolved permissions/format dependencies may be missed during planning.
Blocker: NO for challenge/logical scoping; YES before final ticket/test acceptance.
Status: Open. Founder decision: approval of materially changed requirements; simple
trace corrections may be proposed together in Step 16.

Architect: “Ten feature-level rows are a useful outline, but row count does not
show how many separate behaviours need acceptance checks.”
Product Owner response: “I propose retaining stable IDs and splitting or adding
child outcomes only where independent behaviour or tests require it. I will repair
explicit assumption links and keep functional work distinct from security-ticket
references. We do not need 97 requirements just because Airon's example had 97.”
Proposed treatment: refine acceptance coverage and dependency links in Step 16,
with a change map; do not inflate the backlog to match another company's counts.

## RC-13 — Existing architecture labels conflict with settled decisions

Affected: D-02/03; INF-02/03/06; docs/architecture.drawio.
Evidence from XML: model node reads “Model provider UNDECIDED / Azure AI Foundry OR /
AWS Bedrock”; the data boundary has one generic records node and one generic files
node with organisation ownership, but does not explicitly depict separate customer
stores. Edges have empty data labels.
Type: conflict / gap in the current documentation, not application implementation.
Impact: a later reader could choose the old provider option or mistake logical
ownership for the agreed separate-store design. The generic nodes do not prove
that the design intentionally uses shared stores; the diagram is simply insufficient.
Blocker: NO for this requirements review; YES before treating this diagram as the
approved current implementation/security-review design.
Status: Open. Founder decision: authorise the actual diagram reconciliation when
the design stage is undertaken; the provider/separation choices are already agreed.

Architect: “The text says Bedrock and separate stores; the reference diagram is
still ambiguous and uses an obsolete provider label. Which should a builder trust?”
Product Owner response: “The confirmed decisions govern. This is documentation
drift, not a request to choose again. I propose updating the diagram during the
authorised design work and keeping a clear record of what changed.”
Proposed treatment: label Bedrock, show the customer-specific stores and shared
boundaries/routing, label relevant flows and record the revision. No diagram was
changed during this Step 15 review.

## Requirements that materially drive the architecture

| Driver | Existing requirements / decisions | Architectural effect / unresolved point |
| --- | --- | --- |
| Customer isolation | D-03, FR-02/06/07, NFR-01/02, INF-01–03 | Separate stores plus trusted routing and permission enforcement; RC-02/06 |
| Evidence and reports | FR-03–05, NFR-03/09/13, INF-02/03 | Source/time/location relationships and report history; RC-04/05/09 |
| Identity lifecycle | FR-01/07/08, NFR-02, INF-01/04 | Membership/role changes, session invalidation and recovery; RC-02/03 |
| File intake | FR-04/06, NFR-05/07/16, INF-03/09 | Formats/size/processing and visibility boundaries; RC-07 |
| Service and cost | NFR-04–07/10–15, INF-04/08/09 | Load, region, environment and recovery/cost trade-offs; RC-08/09 |
| Data lifecycle | NFR-08–10, INF-02/03/06–08 | Location, deletion/history, backups and restoration; RC-05/09 |
| AI and partner boundaries | D-02/04, FR-09/10, INF-05/06 | Conditional retrieval/answer and external-access design; RC-10 |
| Audit and safe operations | NFR-03/14/16, INF-07/08 | Restricted event data, integrity and dependency-failure handling; RC-11 |

## Ranked unresolved assumptions — priority for discussion, not automatic decisions

1. AS-01/02: what release outcome and success definition architecture must support
   (RC-01). Does not mean every business/commercial detail must be resolved first.
2. AS-04: permissions and account lifecycle (RC-02/03); determines legitimate access.
3. AS-09 plus relevant AS-04: minimum data/file/report workflow (RC-04/05/07).
4. AS-06: allowed data location, lifecycle and recovery (RC-09); interacts with reports.
5. AS-05/06: workload, environment purpose and affordable service targets (RC-08).
6. AS-08/10: conditional AI and partner scope (RC-10); moves earlier if included.
7. AS-07: formal risk appetite/framework before accepting risk or claiming alignment.
   Known isolation decisions remain in force without accepting the proposed policy.
8. AS-03: commercial gaps only where they change product priorities or constraints.

Some decisions can be discussed together, but none is silently accepted. No blanket
block on all planning is justified simply because an assumption remains Open.

## Review coverage

Each identifier below was checked against the baseline. A linked finding is not
proof of a vulnerability or evidence that other aspects are complete.

| Baseline items reviewed | Findings |
| --- | --- |
| FR-01 / US-01 | RC-01/02/03/12 |
| FR-02 / US-02 | RC-01/02/04/06/12 |
| FR-03 / US-03 | RC-01/04/08/12 |
| FR-04 / US-04 | RC-01/02/04/05/07/09/12 |
| FR-05 / US-05 | RC-01/02/04/05/09/12 |
| FR-06 / US-06 | RC-01/02/04/06/07/09/12 |
| FR-07 / US-07 | RC-01/02/03/06/11/12 |
| FR-08 / US-08 | RC-01/02/03/11/12 |
| FR-09 / US-09 | RC-01/10/12 |
| FR-10 / US-10 | RC-01/06/09/10/12 |
| NFR-01/02 | RC-02/03/06/10 |
| NFR-03 | RC-05/11 |
| NFR-04–07 | RC-04/07/08 |
| NFR-08–10 | RC-05/06/08/09 |
| NFR-11–13 | RC-04/08 |
| NFR-14 | RC-08/11 |
| NFR-15 | RC-08/10 |
| NFR-16 | RC-04/07/11/12 |
| INF-01 | RC-02/03/06 |
| INF-02/03 | RC-04–07/09/13 |
| INF-04 | RC-01/02/08 |
| INF-05/06 | RC-09/10/13 (13 applies to INF-06) |
| INF-07/08 | RC-05/06/08/09/11 |
| INF-09 | RC-07/08; event processing remains conditional |
| P-01–03; AS-04 | RC-02/03 |
| P-04/05; AS-08/10 | RC-10 |
| D-01–05 | Preserved; RC-01/06/10/13 clarify implications, not reversal |
| AS-01/02/03 | RC-01 |
| AS-05/06/09 | RC-04/05/07/08/09/11 |
| AS-07 | Risk appetite/framework remain Open; no risk accepted |

Accessibility is a proposed target to confirm, not evidence that a specific device
or hosting product must be chosen. No new notifications, payment flow, live feed,
industrial control, Kubernetes deployment or other template-only capability is
required by this review. A full threat model and security-control assessment are
reserved for the later authorised security stage.

## Proposed next discussion

Start with RC-01: confirm the release's end-to-end customer outcome. The candidate
review observations/imagery → record findings → prepare a report is a recommendation
for discussion, not an approved scope. Discuss AI/partner inclusion explicitly.
Then resolve access/identity and evidence/data details in a focused sequence.
Do not treat “review completed” as approval of its proposals. Step 16 incorporates
only founder-approved changes and retains unresolved questions honestly.
