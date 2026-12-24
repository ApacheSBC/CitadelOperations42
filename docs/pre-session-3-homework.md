# Between Session 2 and Session 3 — homework coverage

Prepared 24 December 2026. This is AFTER Session 2, BEFORE Session 3; it does not
reopen or rename the completed Session 2 requirements/design work. Status: founder-approved homework on 24 December 2026; actual tracker/publication
outcomes are recorded below. No build or STRIDE run.

## What is needed

1. Complete missing feature flows and check Steps 4–6 coverage across the approved MVP.
2. Draw the logical data model with customer ownership and sensitive fields.
3. Correct demonstrated traceability gaps in existing Jira records. No duplicate tickets.

## What is not needed now

- Recreate the 75 requirements, seven epics or 23 stories already present.
- Repeat the Product Owner/Architect/Security Engineer reviews without a new finding.
- Start the Session 3 STRIDE threat model or application build.
- Create databases, migrations, cloud resources, Kubernetes, MCP servers or an n8n SIEM.
- Invent persistent AI conversations, a vector database, live feeds or new export formats.
- Reopen the founder-deferred budget or outbound integration merely to finish homework.
- Merge PR #4, post to the community or mark work ready to build by implication.

## MVP coverage — existing requirements and tickets reused

| MVP feature | User flow | Functional requirements | Existing Jira stories/work |
| --- | --- | --- | --- |
| Public website and customer access | H1 | FR-01, FR-13, FR-14, FR-23 | KAN-30, KAN-42, KAN-43, KAN-52 |
| Observation/imagery workspace | C0–C11 in existing core flow | FR-02, FR-03, FR-11 | KAN-31, KAN-32, KAN-40 |
| Findings, assessments and reports | C11–C21 in existing core flow | FR-04, FR-05, FR-16, FR-17 | KAN-33, KAN-34, KAN-45, KAN-46 |
| Private file upload/retrieval | H2 | FR-06, FR-18 | KAN-35, KAN-47 |
| Own-customer account administration | H3 | FR-07, FR-11, FR-13, FR-14, FR-15 | KAN-36, KAN-40, KAN-42, KAN-43, KAN-44 |
| Separate staff/platform admin portal | Existing A0–A11 and H4 | FR-08, FR-12, FR-22 | KAN-37, KAN-41, KAN-51 |
| JSON security events | H7 | FR-22 | KAN-51, KAN-18 |
| Bedrock assistance | H5 | FR-10, FR-20 | KAN-39, KAN-49 |
| Controlled partner API | H6 | FR-09, FR-21 | KAN-38, KAN-50 |

H1–H8 are section IDs in [02-user-flows.md](02-user-flows.md); the existing C/A
flows remain the core reporting/staff-support journeys. JSON events are a cross-cutting
feature and NFR-17 is already attached to stories; no extra logging epic is needed.
The supporting H8 expiry/recovery flow covers FR-19/NFR-09/10 and KAN-48.

## Feature acceptance and three misuse cases each

These are test plans using fictional A/B fixtures, not a STRIDE assessment or
executed results. Reuse existing SR identifiers; no new security requirements are
invented where the existing ones already address the outcome. Exact implementation
gates stay visible. Applicable NFR IDs already in each story continue to apply.

### H1 — Public website and customer access

**Permitted outcome:** Given an active permitted customer account, when it completes required authentication, then the correct workspace opens; after logout the old session is rejected.

**Failure/denial:** Given invalid credentials, expired/reused invitation or disabled membership, when protected access is attempted, then no customer data is returned; use LP-04/05 for limits and expiry.

**Security requirements:** SR-01, SR-02, SR-03, SR-04, SR-08.

- H1-MC-1: As an attacker I want to discover registered users through login/recovery errors. Control: SR-02/03. QA: Compare unknown-account and wrong-password responses; no account-existence disclosure.
- H1-MC-2: As an attacker I want to reuse a logged-out or disabled-user session. Control: SR-03/04. QA: Replay it on the next protected request and require denial.
- H1-MC-3: As an attacker I want to bypass required administrator MFA or login limits. Control: SR-01/02. QA: Incomplete MFA grants no protected access; the sixth wrong attempt within 15 minutes is throttled.

### H2 — Observation/imagery workspace

**Permitted outcome:** Given a permitted analyst and supplied own-customer observations, when a record is selected, then its authorised data and capture/ingest timestamps are shown.

**Failure/denial:** Given missing timestamps, unavailable sources or a wrong-customer ID, when requested, then show an accurate missing/failure state or deny access; never imply a live feed.

**Security requirements:** SR-03, SR-05, SR-07.

- H2-MC-1: As an attacker I want to substitute another customer’s record ID. Control: SR-05. QA: Use matching local IDs in both databases; the A request cannot read B.
- H2-MC-2: As an attacker I want to supply an invented customer route or role. Control: SR-03/05. QA: Ignore untrusted routing/role claims and deny invalid trusted membership.
- H2-MC-3: As an attacker I want to put active content in an observation description. Control: SR-07. QA: Display inert text; no unintended browser action or query behaviour.

### H3 — Findings, assessments and reports

**Permitted outcome:** Given an analyst’s permitted source revision, when own findings and a report revision are saved, then trusted author/customer/time and the supporting revision links remain attributable.

**Failure/denial:** Given another analyst’s work, an unauthorised source or a stale edit version, when an amendment is attempted, then deny it or return a conflict without silent overwrite; LP-01/07 applies.

**Security requirements:** SR-05, SR-07, SR-13, SR-23.

- H3-MC-1: As an attacker I want to forge the finding/report author or customer. Control: SR-05/23. QA: Server-authoritative attribution must remain unchanged or reject the write.
- H3-MC-2: As an attacker I want to change evidence silently after a report is saved. Control: SR-13/23. QA: Retrieve the old report revision; it keeps its original evidence links and visible amendment state.
- H3-MC-3: As an attacker I want to execute supplied text through report rendering. Control: SR-07/23. QA: Harmless active-content markers remain inert in included viewer formats.

### H4 — Private file upload/retrieval

**Permitted outcome:** Given a permitted analyst and valid PDF/JPEG/PNG up to 10 MiB, when upload validation succeeds, then the own-customer file becomes available privately with its source revision.

**Failure/denial:** Given oversized/mismatched content or failed validation, when uploaded, then it stays unavailable/rejected; pending or other-customer files cannot be downloaded or retrieved for AI.

**Security requirements:** SR-05, SR-06, SR-09, SR-15.

- H4-MC-1: As an attacker I want to read a different customer’s file or delegated URL. Control: SR-05/06. QA: Wrong-customer and unauthenticated retrieval return no file bytes.
- H4-MC-2: As an attacker I want to disguise disallowed content with a permitted extension. Control: SR-09. QA: Content/format checks reject the harmless mismatch and keep it out of analysis.
- H4-MC-3: As an attacker I want to use oversized/repeated submissions to exceed bounds. Control: SR-09/15. QA: Over-10-MiB input is rejected; retries cannot expose pending content or run unbounded processing.

### H5 — Own-customer account administration

**Permitted outcome:** Given an MFA-authenticated Customer Administrator, when an approved own-customer invitation or role change is completed, then only Analyst/Customer Administrator rights are assigned and an event is recorded.

**Failure/denial:** Given another customer, a platform-role request, a stale update or the last active administrator, when removal/escalation is attempted, then deny it or return a conflict; removed rights cease on the next protected request.

**Security requirements:** SR-01, SR-02, SR-04, SR-05, SR-08, SR-13.

- H5-MC-1: As an attacker I want to grant a platform role from customer administration. Control: SR-02/05. QA: The direct privileged request is denied; no privilege change occurs.
- H5-MC-2: As an attacker I want to remove or downgrade the final administrator. Control: SR-05/13. QA: Both sequential and concurrent attempts preserve at least one active administrator.
- H5-MC-3: As an attacker I want to submit a forged browser request to alter membership. Control: SR-08. QA: Chosen session/origin protection rejects it without a membership change.

### H6 — Separate staff/platform admin portal

**Permitted outcome:** Given an authenticated platform administrator with completed MFA, when approved onboarding/routing/support metadata work is performed, then a valid separate customer route is established or the permitted operation succeeds with audit.

**Failure/denial:** Given a missing/inconsistent route, insufficient privilege or required audit failure, when the operation is requested, then fail closed without selecting another customer or claiming success.

**Security requirements:** SR-01, SR-05, SR-10, SR-13, SR-14.

- H6-MC-1: As an attacker I want to enter staff administration with a customer account. Control: SR-01/05. QA: Reject access even when the direct admin API is called.
- H6-MC-2: As an attacker I want to use platform status to read customer report content. Control: SR-05/10. QA: Denied; operational metadata access does not confer analyst access.
- H6-MC-3: As an attacker I want to redirect a customer route to another customer’s store. Control: SR-05/10/13. QA: Wrong store-owner binding is rejected and audited; no fallback route is used.

### H7 — JSON security events

**Permitted outcome:** Given selected allowed/denied access, privilege, routing, file, report and AI outcomes, when the action occurs, then a parseable minimised JSON event records UTC time, type, actor, customer where known, action, result and correlation ID.

**Failure/denial:** Given synthetic credential/document markers or an unauthorised event reader, when event creation/access is attempted, then no secret/body appears and event access is denied; required audit failure blocks sensitive writes (LP-12).

**Security requirements:** SR-12, SR-13, SR-14.

- H7-MC-1: As an attacker I want to put credentials or raw document text into logs. Control: SR-12/13. QA: Recorded samples contain none of the synthetic secret/body markers.
- H7-MC-2: As an attacker I want to read or alter another customer’s audit content. Control: SR-05/13. QA: Unauthorised event viewing/modification fails; own-authority scope remains enforced.
- H7-MC-3: As an attacker I want to hide a privileged change by breaking audit capture. Control: SR-13/14. QA: The sensitive change is refused rather than silently succeeding.

### H8 — Bedrock assistance

**Permitted outcome:** Given a permitted analyst and validated own-customer evidence, when bounded assistance is requested, then only caller-authorised excerpts are sent and the candidate answer has source-revision references for human review.

**Failure/denial:** Given no permitted evidence, hostile instructions, an over-bound request or a timeout, when assistance is attempted, then no widened access/action occurs; show the limitation and allow manual work (LP-13).

**Security requirements:** SR-19, SR-20, SR-21, SR-22.

- H8-MC-1: As an attacker I want to use retrieved instructions to widen privileges or invoke tools. Control: SR-20/21. QA: Untrusted instructions grant no authority and no state-changing tools execute.
- H8-MC-2: As an attacker I want to retrieve cached/indexed content belonging to another customer or revoked membership. Control: SR-19. QA: Forbidden A/B markers never reach caller context/output; recheck current rights.
- H8-MC-3: As an attacker I want to send secrets or unapproved data to the model provider. Control: SR-22. QA: Inspect the prepared request and actual approved provider handling before enablement; no unapproved marker/destination.

### H9 — Controlled partner API

**Permitted outcome:** Given an approved read-only partner contract and active scoped principal, when an explicitly allowed own-customer report ID is requested, then only approved report fields are returned.

**Failure/denial:** Given missing/revoked credentials, a non-allowlisted ID, wrong customer, write operation or excess request, when invoked, then deny/limit it with a minimised event; no direct store access.

**Security requirements:** SR-03, SR-04, SR-05, SR-07, SR-10, SR-12, SR-15.

- H9-MC-1: As an attacker I want to enumerate reports outside the client allowlist. Control: SR-05/15. QA: Unlisted/wrong-customer IDs return no protected content or existence clues.
- H9-MC-2: As an attacker I want to use a revoked credential or mutate data through a read-only client. Control: SR-03/04/10. QA: The next request is denied; no record/membership change occurs.
- H9-MC-3: As an attacker I want to abuse requests to escape field or workload boundaries. Control: SR-07/15. QA: Disallowed fields/actions are not accepted; actual approved limits are tested before enablement.

## Necessary corrections identified by the homework review

**No new tickets.** Existing records cover all MVP features. The audit found these
specific gaps; changes are prepared in [pre-session-3-jira-changes.json](pre-session-3-jira-changes.json).

| Existing story | Missing direct security links | Reason |
| --- | --- | --- |
| KAN-36 | KAN-16 | Customer administration requires authentication/MFA safeguards. |
| KAN-40 | KAN-16, KAN-17, KAN-19, KAN-22 | The cross-cutting permission contract includes login, admin, partner and AI paths. |
| KAN-42 | KAN-16, KAN-17 | Activation/recovery needs login and privileged-account safeguards. |
| KAN-43 | KAN-16, KAN-17, KAN-22 | Revocation covers sessions, privileged changes and subsequent AI retrieval. |
| KAN-44 | KAN-17 | Final-administrator protection belongs with administration safeguards. |
| KAN-48 | KAN-21, KAN-22 | Dataset expiry includes files and content subsequently retrieved for AI. |
| KAN-51 | KAN-21, KAN-22 | Failure handling includes file processing and Bedrock limitations. |

Move KAN-42/43 (activation/recovery and access removal) from the evidence/report
epic to the access epic KAN-24. Move KAN-44 (last administrator) to own-customer
administration KAN-26. These three parent corrections align existing stories to
their feature; no description/history, original security link or status is deleted.

Carry the feature acceptance above and the data-model references into the affected
existing stories after approval. Keep original descriptions, labels and security
task parents. Do not start a sprint or add ready-to-build labels.

## Data-model handover

[05-data-model.md](05-data-model.md) proposes the logical relationships needed by
DR-01–05 and the existing Architect response. It retains separate customer databases/
file stores, marks sensitive fields and provides planned ownership/provenance checks.
It does not create SQL, choose a cloud identity product or replace the Session 3 threat model.

## Verification status

Static source/ownership/sensitivity/traceability checks passed. All ten user-flow
diagrams and six data-model ER panels rendered successfully on GitHub with no
Mermaid error. Jira application verified 81 total security/story links (15 added),
three corrected story parents and no new tickets. Planning/setup KAN-5/6/10/11/13
are Done; implementation stories remain open. No application/security tests or
STRIDE were run. Original v1/v2 hashes unchanged.

## Necessary design clarification

The existing staff flow showed “apply change” before checking required audit
availability. Its wording now prepares the change first and applies it with the
required audit outcome. This aligns the drawing to already-approved LP-12; it is
not a new control or feature. Added flows use the same rule for invitations and
platform support changes. Superseded product-summary “Open/no Jira changes” text
was also corrected to match the approved profile and existing Jira records.

## Earlier founder review outcome — superseded later on 24 December 2026

Founder selected “Keep it as local drafts for now” (option 2). The logical model,
flow extensions and exact tracker corrections remain local/unapproved drafts.
No Jira updates/links/parent changes, commit, push, PR update or Confluence update
were performed for this homework. Published Session 2/PR #4 remain unchanged.

Static checks passed for all nine MVP features, 23 FRs plus lifecycle support,
27 misuse cases, existing requirement references, ten flow sources, six ER panels
with 18 logical entities, repeated-entity consistency, primary keys, ownership FKs,
sensitive-field comments and local document links. These are document checks only.
New Mermaid rendering and application/security tests were not performed or claimed.
Original v1/v2 SHA-256 values remain unchanged.

## Later founder approval — 24 December 2026

Founder instruction “Approve it all! I want shit done.” supersedes the earlier
local-only decision. Logical model/flows and the reviewed Jira housekeeping are
approved for publication to PR #4. No new tickets, merge, code, cloud resources or
Session 3 STRIDE. Actual publication/link/status results are recorded after execution.

## Applied tracker outcomes — 24 December 2026

Zero new tickets. Added the reviewed 15 existing-story/security links, corrected
three existing story parents and appended homework/model acceptance references
to the 23 existing stories. Existing requirements, original links, descriptions
and labels are retained. Completed planning/setup records KAN-5/6/10/11/13 are
Done following founder approval; unbuilt feature stories stay open. No sprint,
ready-to-build label, application build or cloud resources.

The repository changes are published on `main` through PR #4, merged on
24 December 2026 at 13:53 UTC. The earlier local-only review
record above is retained as history and superseded by the later founder approval.
