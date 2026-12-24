# Step 18 — Citadel security review of Requirements v2

**Draft — requirements assessment completed; founder decisions and security sign-off pending.**
Fictional company for training purposes. Proposed fixtures are synthetic.

V2 improves account lifecycle, customer routing, evidence history and data deletion. It still needs explicit authentication-strength, session/browser, encryption/key, workload and secure-delivery/vulnerability safeguards. Existing audit/recovery/AI outcomes need bounded acceptance checks rather than wholesale replacement.

This report records **14 findings, 24 draft security requirements with 24 planned checks, six security quality proposals, ten story-linked abuse cases, ten provisional threat scenarios and seven risk records**. These are requirements gaps and proposed controls, not proven defects in deployed software.

**Role correction — 24 December 2026:** Product Owner requirements → Architect response explaining how to build them and needed changes → Security Engineer securing approach and necessary changes. Workspace access is restored. The corrected review is saved locally as docs/security/security-review-v2.md together with the original historical copy; GitHub publication remains pending.

# Review basis and limitations

Input: product-requirements-v2.md, current draft, 22 FRs / 16 NFRs / 5 DRs / 10 stories / 9 infrastructure needs, including personas, confirmed decisions and open assumptions.

V2 SHA-256 read before the connection loss: `41f8d87a01ad7671a6763b8425d1e70099ba85ea751069024d2e737c7b74350d`.
V1 SHA-256: `7796c23f188b0c9bfa3c2d7bcde03aa4bfa5c33f223108d734ace85629622ce3`.

Used the saved Step 17 skill/prompt, Architect challenge log, version index and existing architecture XML. Confluence/Jira/runbook context read earlier in this session is reused, not claimed freshly revalidated. KAN references denote planning records, not implemented controls. The corrected handover also uses the proposed logical design in docs/architecture/architect-response-v2.md and its mapped securing approach in docs/security/securing-architect-response-v2.md.

No approved detailed/current DFD, service identities, deployed configuration, application or executed security-test evidence was established. The architecture XML still has obsolete provider wording, generic store nodes and unlabelled flows. XML inspection is not visual-layout verification. The newly documented Architect logical response provides explicit components and flows, but does not establish an approved detailed/deployable design.

This is a requirements-level security review with provisional scenarios—not a completed flow/component threat model, penetration test, compliance assessment or release approval. A scope/decision gap blocks its specified downstream acceptance, not this review or unrelated planning.

The Security Engineer owns the technical security assessment and recommendations below. The Architect supplies the design and handles technical integration and required design changes. The Product Owner records agreed requirement effects; it does not decide security controls. These are perspectives presented by the same assistant, not independently run agents. Originally misattributed Product Owner replies have been corrected to Security Engineer recommendations. Founder approval remains outstanding; no product baseline, diagram or cloud resource was changed and no scan, attack or application test was run.

# Security principles proposed for the architect

1. Preserve separate customer databases/file stores and trusted routing.

2. Enforce least privilege, deny by default and checks on protected access.

3. Keep user, service and environment authority explicit; UI controls confer none.

4. Protect sensitive identity changes and recovery, not just ordinary sign-in.

5. Treat files, source metadata, partner input and model input/output as untrusted.

6. Preserve authorised attribution, source links and visible report/version history.

7. Use established encryption and controlled key/secret lifecycles.

8. Minimise retained content, protect audit evidence and preserve recovery paths.

9. Bound workload/cost and define safe dependency-failure responses.

10. Require traceable security acceptance and honest evidence before readiness claims.

These are proposed now; no earlier completed principles pass or founder approval is implied.

# AI inventory — proposed capability, not a deployed system

| Element | Known/proposed state | Decision/evidence needed |
| --- | --- | --- |
| Provider/model | AWS Bedrock agreed | Model, API/features and actual processing destinations Open AS-06/08 |
| Caller/purpose | Assistance with permitted information/summaries/reports proposed | Release inclusion, grants and supported outputs Open AS-01/04/08 |
| Sources/retrieval | Customer-scoped sources; permissions outside model | Actual index/chunk/cache/history design not specified |
| Tools/actions | No state-changing action or autonomous operational control approved | Future tools require separate approval and authority/input/human-checkpoint design |
| Memory/history/logs | Persistence not agreed | Do not invent memory or log full prompts by default; inventory actual copies |
| Limits/evaluation | Human operational decisions retained | Usage bounds, answer corpus/thresholds and change gates Open |

# Security Engineer assessment and securing approach

All CH findings remain **Open**. Proposed priority: Must for the applicable capability, subject to founder approval. The evidence below describes missing or unfinished requirement contracts—not an observed exploit.

## CH-01 — Authentication strength

**Affected/source:** FR-01/07/08/11/13; AS-04; KAN-16/17.

**Evidence:** Sign-in and recovery have no explicit MFA or sensitive-change re-authentication requirement.

**Security Engineer challenge:** Stolen credentials or weak recovery may grant sensitive access. What safeguards and acceptance evidence establish the intended boundary?

**Security Engineer recommendation:** Propose MFA for both administrator roles, decide analyst MFA, and protect recovery/sensitive changes. Identity product remains Open.

**Blocks:** Authentication/admin/recovery acceptance. **Proposed treatment:** SR-01/02. Policy/target choices remain with the founder; recommendations do not close this finding.

## CH-02 — Sessions, revocation and file grants

**Affected/source:** FR-01/06/12/14; NFR-01/02; KAN-16/18/21.

**Evidence:** Revocation timing is Open; verified session context, caching and any delegated file-grant lifecycle are not explicit.

**Security Engineer challenge:** Existing sessions/caches/grants could outlive access removal. What safeguards and acceptance evidence establish the intended boundary?

**Security Engineer recommendation:** Define trusted session context and effective revocation on actual paths. Recheck protected access; approve and assess any residual validity window.

**Blocks:** Session/download/revocation design. **Proposed treatment:** SR-03–06. Policy/target choices remain with the founder; recommendations do not close this finding.

## CH-03 — Browser/API input and output

**Affected/source:** FR-02–08/16/17/22; INF-04.

**Evidence:** Access checks do not specify safe query/output processing or browser state-change protections for the chosen session model.

**Security Engineer challenge:** Hostile metadata/text or unintended browser requests could affect data or become active output. What safeguards and acceptance evidence establish the intended boundary?

**Security Engineer recommendation:** Add typed validation and safe data operations/rendering; use appropriate browser-origin/CSRF/cookie defences where the selected model requires them.

**Blocks:** Included browser/API acceptance. **Proposed treatment:** SR-07/08/23. Policy/target choices remain with the founder; recommendations do not close this finding.

## CH-04 — Upload processing

**Affected/source:** FR-06/18; DR-03; AS-09; KAN-21.

**Evidence:** File states exist but actual content checks, parser privileges and processing/network/resource bounds are unspecified.

**Security Engineer challenge:** A file passing filename/size checks may still be unsafe to process. What safeguards and acceptance evidence establish the intended boundary?

**Security Engineer recommendation:** Define private staging, relevant content checks and constrained processing for required formats; no scanning product is selected.

**Blocks:** Conditional: before upload/preview/indexing. **Proposed treatment:** SR-09. Policy/target choices remain with the founder; recommendations do not close this finding.

## CH-05 — Service and environment privileges

**Affected/source:** FR-12; INF-01–08.

**Evidence:** Trusted routing lacks an explicit service-identity/routing-administration and environment-credential acceptance contract.

**Security Engineer challenge:** A shared service or test environment could retain broader authority than needed. What safeguards and acceptance evidence establish the intended boundary?

**Security Engineer recommendation:** Require bounded service identities, restricted routing administration and environment-specific authority; no automatic extra cloud-account architecture.

**Blocks:** Service/environment privilege design. **Proposed treatment:** SR-05/10/16. Policy/target choices remain with the founder; recommendations do not close this finding.

## CH-06 — Encryption and keys/secrets

**Affected/source:** NFR-08–10/16; INF-02/03/06–08.

**Evidence:** No committed secrets is required; encryption of connections/stores and key/credential lifecycles are not explicit.

**Security Engineer challenge:** Copied stores/backups, exposed connections or leaked service keys could bypass UI controls. What safeguards and acceptance evidence establish the intended boundary?

**Security Engineer recommendation:** Require established encryption and controlled access, rotation/revocation and recovery. No custom cryptography, algorithm or product choice here.

**Blocks:** Applicable data/cloud acceptance. **Proposed treatment:** SR-11/12. Policy/target choices remain with the founder; recommendations do not close this finding.

## CH-07 — Audit, response and failure policy

**Affected/source:** NFR-03/14; DR-05; FR-22; incident runbook.

**Evidence:** Minimised/protected audit exists in v2; essential events, responsibility/timing and operation-specific audit failure behaviour remain Open.

**Security Engineer challenge:** Misuse may go unnoticed or changes may succeed without investigation evidence. What safeguards and acceptance evidence establish the intended boundary?

**Security Engineer recommendation:** Reuse the runbook; define a small event/detection set, responder and safe failure rules. Do not invent a staffed SOC or raw-prompt logging.

**Blocks:** Operational/audit-critical action acceptance. **Proposed treatment:** SR-13/14. Policy/target choices remain with the founder; recommendations do not close this finding.

## CH-08 — Workload and spending bounds

**Affected/source:** FR-01/06/09/10/18/21; NFR-05/07/15.

**Evidence:** Partner bounds/budget definitions exist, but login/search/upload/worker/AI request enforcement and responses remain undefined.

**Security Engineer challenge:** Availability or budget could be exhausted before an alert is acted upon. What safeguards and acceptance evidence establish the intended boundary?

**Security Engineer recommendation:** Set justified request/concurrency/processing limits and safe rejection; approve budget responses and values from Citadel's workload.

**Blocks:** Before enabling each consuming operation. **Proposed treatment:** SR-15/21. Policy/target choices remain with the founder; recommendations do not close this finding.

## CH-09 — Secure delivery and vulnerabilities

**Affected/source:** NFR-16; INF-08.

**Evidence:** No complete delivery/dependency-review, coding-agent privilege or vulnerability-response requirement exists in v2.

**Security Engineer challenge:** An untrusted dependency/configuration or excessive build authority can undermine safeguards. What safeguards and acceptance evidence establish the intended boundary?

**Security Engineer recommendation:** Require reviewed changes, appropriate checks, bounded credentials and risk-based remediation targets. Container checks only if containers exist.

**Blocks:** Delivery/maintenance acceptance. **Proposed treatment:** SR-16/17. Policy/target choices remain with the founder; recommendations do not close this finding.

## CH-10 — AI retrieval/intake/output, conditional

**Affected/source:** FR-10/18/20; AS-08; INF-06; KAN-22.

**Evidence:** V2 has authorised retrieval/bounded answers; every actual index/cache/history and abuse/change evaluation path is not yet specified.

**Security Engineer challenge:** Poisoned context, cross-customer caches or unsafe output could break boundaries or mislead users. What safeguards and acceptance evidence establish the intended boundary?

**Security Engineer recommendation:** Scope actual retained/retrieved context, validate intake and safely handle output; evaluate changes. Model refusal is not an access boundary.

**Blocks:** Conditional AI design/evaluation acceptance. **Proposed treatment:** SR-19–21. Policy/target choices remain with the founder; recommendations do not close this finding.

## CH-11 — AI provider handling, conditional

**Affected/source:** FR-19/20; NFR-08/09; AS-06/08; KAN-22.

**Evidence:** Model/features/routing and actual processing/logging/retention terms/settings remain unknown.

**Security Engineer challenge:** Correct retrieval could still send data to an unapproved destination or retained copy. What safeguards and acceptance evidence establish the intended boundary?

**Security Engineer recommendation:** Verify the exact chosen Bedrock configuration, destinations and terms against policy. No provider-wide training/retention guarantee inferred.

**Blocks:** Before sending data to the chosen AI configuration. **Proposed treatment:** SR-22. Policy/target choices remain with the founder; recommendations do not close this finding.

## CH-12 — Report/provenance security

**Affected/source:** FR-04/05/16/17; DR-02–04; NFR-03.

**Evidence:** Version history improves v2; trusted source/author fields, prohibited history changes and safe actual report/export formats need explicit checks.

**Security Engineer challenge:** History may preserve false attribution or untrusted source content may become active output. What safeguards and acceptance evidence establish the intended boundary?

**Security Engineer recommendation:** Derive trusted attribution at service boundaries, authorise amendments, protect evidence links and handle actual formats safely. No added signature/approval workflow.

**Blocks:** Source/report acceptance; formats conditional. **Proposed treatment:** SR-07/13/23. Policy/target choices remain with the founder; recommendations do not close this finding.

## CH-13 — Recovery-copy privileges

**Affected/source:** FR-19; NFR-09/10; INF-08; KAN-20/21.

**Evidence:** Restore ownership/deletion checks exist, but protection of recovery copies against application identities is not explicit.

**Security Engineer challenge:** One compromised identity could damage working data and recovery, or restores could revive deleted/misowned content. What safeguards and acceptance evidence establish the intended boundary?

**Security Engineer recommendation:** Constrain backup/recovery administration and deletion; test lifecycle reconciliation. Do not mandate permanent/immutable retention without a need.

**Blocks:** Backup/recovery administration acceptance. **Proposed treatment:** SR-18. Policy/target choices remain with the founder; recommendations do not close this finding.

## CH-14 — Evidence and acceptance

**Affected/source:** AS-01/04–10; permission matrix; existing architecture; NFR-01.

**Evidence:** Grants/targets/flows remain Open and the existing diagram is stale/insufficient. Fixture success cannot prove universal isolation.

**Security Engineer challenge:** Documents, samples or scans may be mistaken for sign-off or complete assurance. What safeguards and acceptance evidence establish the intended boundary?

**Security Engineer recommendation:** Record limitations, resolve material decisions and reconcile actual flows before a full threat model; founder approves residual risk.

**Blocks:** Full threat-model and downstream readiness claims, not this review. **Proposed treatment:** SR-24. Policy/target choices remain with the founder; recommendations do not close this finding.

# Story-linked abuse cases — defensive planning only

| Case | Story and related requirements | Scenario | Safeguards/findings |
| --- | --- | --- | --- |
| AB-01 | US-01; FR-01/13/14 | Use a stolen or revoked account to retain protected access | CH-01/02; SR-01–04 |
| AB-02 | US-02; FR-02/11/12 | Select another customer record, restricted field or cached result | CH-02/05; SR-05/10 |
| AB-03 | US-03; FR-03; DR-02 | Present misleading observation/source/timestamp data as trusted evidence | CH-03/12; SR-07/23 |
| AB-04 | US-04; FR-04/16/17 | Attribute a finding to an unauthorised source/author or alter its history | CH-03/12; SR-07/13/23 |
| AB-05 | US-05; FR-05/16/17 | Read another customer's report or make an included viewer/export execute untrusted content | CH-02/03/12; SR-05–07/23 |
| AB-06 | US-06; FR-06/18/19 | Submit unsafe/oversized content or obtain a private file through an unapproved grant | CH-02/04/08; SR-06/09/15 |
| AB-07 | US-07; FR-07/11/13–15 | Escalate role, recover another account or retain authority after removal | CH-01/02/05; SR-01–05/13 |
| AB-08 | US-08; FR-08/12/22 | Change routing or disable evidence capture using excessive admin/service rights | CH-05/07; SR-05/10/13/14 |
| AB-09 | US-09; FR-09/21, if included | Use over-scoped/revoked partner access or excessive calls | CH-02/08; SR-05/15; existing FR-21 negative cases |
| AB-10 | US-10; FR-10/20, if included | Use poisoned context/wrong-customer retrieval for disallowed information/actions or budget consumption | CH-08/10/11; SR-19–22 |

# Provisional threat scenarios

Likelihood and current control effectiveness are unassessed. STRIDE labels below classify scenarios; they are not numerical risk scores or a complete deployed threat inventory. Each threat links to CH findings and the corresponding SRs.

| Threat | STRIDE categories | Scenario and provisional boundary | Related findings |
| --- | --- | --- | --- |
| T-01 | Spoofing | Account takeover/recovery bypass at identity/session boundary | CH-01/02 |
| T-02 | Elevation/disclosure | Wrong-customer routing, over-broad fields/services or stale grants across caller/API/service/data | CH-02/05 |
| T-03 | Tampering | False source attribution/history or administrative mapping at evidence/privilege boundary | CH-05/12 |
| T-04 | Tampering/elevation | Untrusted file processing gains unintended resource/service authority | CH-04 |
| T-05 | Tampering/disclosure | Unsafe browser/query/rendering through API or report output | CH-03/12 |
| T-06 | Denial of service | Requests, processing or AI exceed workload/cost bounds | CH-08 |
| T-07 | Disclosure/spoofing | Exposed keys, storage or insufficiently protected connections | CH-06 |
| T-08 | Repudiation/tampering/loss | Missing/altered audit or damaged recovery copies | CH-07/13 |
| T-09 | Tampering/elevation | Untrusted build/dependency/configuration or excessive agent/pipeline rights | CH-05/09 |
| T-10 | Disclosure/tampering/agency | Poisoned AI input, context leakage, unsafe output/actions or unapproved data destination | CH-10/11 |

# Draft safeguards and integrated test plan

Each SR below is **Draft**, proposed **Must for the applicable included capability**; it does not approve conditional features. Its matching test ID is ST with the same number. **Every test is Not run**.

Proposed future executor: engineering/QA support within founder-authorised scope. Preconditions include an isolated authorised environment, fictional A/B customers, synthetic documents/accounts and no real secrets or external state changes. Relevant evidence would include actual versus expected outcomes, code/config revision and minimised traces; writing this plan does not authorise execution.

Methods distinguish code/configuration inspection, process walkthrough, functional/negative testing and conditional AI evaluation. A scan is not a penetration test. Topic mappings below are guidance, not verified exact control-ID compliance. Exact permissions, numerical bounds, products, response times and policy choices remain Open unless separately agreed.

Each safeguard links to the provisional threat through its CH reference above. For example CH-06 → T-07; CH-09 → T-09; CH-10/11 → T-10; CH-14 governs coverage across scenarios.

## SR-01 — MFA/authentication strength

**Requirement:** Propose founder-approved MFA for both admin roles and decide analyst requirements; incomplete authentication grants no protected access.

**Links/source:** CH-01; FR-01/08/11; US-01/07/08; KAN-16/17. **Guidance topic:** MFA; ASVS.

**ST-01 — planned check (Not run):** Approved role/authentication matrix; valid and incomplete authentication fixtures.

**Expected outcome:** Only required completed authentication grants approved access; valid users still complete the intended task.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-02 — Recovery and sensitive changes

**Requirement:** Require approved recent authentication for sensitive identity/role changes and recovery that cannot bypass strength or add privileges.

**Links/source:** CH-01; FR-07/13/15; US-01/07/08; KAN-16/17. **Guidance topic:** MFA; ASVS.

**ST-02 — planned check (Not run):** Approved recovery/step-up rules; authorised, unauthorised and revoked-user recovery fixtures.

**Expected outcome:** Only intended account rights are recovered; insufficient authority/re-authentication cannot change sensitive settings.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-03 — Trusted session context

**Requirement:** Verify sessions/tokens at trusted services with established provider/library verification; protect client session material; never trust supplied role/customer claims.

**Links/source:** CH-02; FR-01/11/12; US-01/02/07/08; KAN-16/18. **Guidance topic:** ASVS.

**ST-03 — planned check (Not run):** Chosen session model; valid and invalid/expired/wrong-context fixture sessions; configuration inspection.

**Expected outcome:** Invalid context returns/changes no protected data; valid own-customer operations work.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-04 — Effective revocation

**Requirement:** Apply logout, disablement and role reduction across actual sessions/access grants; approve the bound and assess any residual access window.

**Links/source:** CH-02; FR-01/14; US-01/07/08; KAN-16/18/21. **Guidance topic:** ASVS.

**ST-04 — planned check (Not run):** Approved revocation policy; active sessions/grants; removal/reduction followed by access attempts on each actual path.

**Expected outcome:** Removed rights cease within the approved bound with no undocumented window; unrelated authorised access remains.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-05 — Routing and fine-grained authorisation

**Requirement:** Use verified membership to select customer resources; enforce object/action/field permissions and deny missing mappings across application and actual worker/search/cache paths.

**Links/source:** CH-02/05; FR-02/11/12; US-02–10; KAN-17–20/22 as applicable. **Guidance topic:** ASVS.

**ST-05 — planned check (Not run):** Approved matrix, A/B fixtures; normal operations, wrong roles/fields/customer IDs and missing mappings.

**Expected outcome:** Disallowed requests disclose/change no protected B content or metadata; permitted A operations succeed.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-06 — Private file/delegated access

**Requirement:** Keep objects private and authorise actual download/preview paths; any delegated link has approved scope/lifetime/revocation behaviour.

**Links/source:** CH-02; FR-06/14/18; US-04–06; KAN-21. **Guidance topic:** ASVS; UPLOAD.

**ST-06 — planned check (Not run):** Private A/B files, chosen grant model; allowed, unauthenticated, wrong-customer and expired-grant fixtures if applicable.

**Expected outcome:** Only intended scope/lifetime permits access; public/default and disallowed paths do not.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-07 — Safe data/input/output

**Requirement:** Validate permitted inputs and ownership fields; use safe parameterised data operations and render untrusted content inertly in included interfaces/formats.

**Links/source:** CH-03/12; FR-02–06/16/17; US-02–06; KAN-18/20/21. **Guidance topic:** ASVS.

**ST-07 — planned check (Not run):** Approved schema/render paths; permitted input and harmless malformed/active-content markers; code/config inspection.

**Expected outcome:** No unintended field/query/action or active output; legitimate data remains usable.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-08 — Browser state changes

**Requirement:** Apply session/request-origin protections appropriate to the chosen browser model, including CSRF defences when cookies authorise changes and safe cross-origin rules.

**Links/source:** CH-03; FR-01/07/08; US-01/07/08; KAN-16–18. **Guidance topic:** ASVS.

**ST-08 — planned check (Not run):** Approved browser/session policy; permitted requests and isolated unauthorised origin/state-change fixtures.

**Expected outcome:** Only intended authenticated changes succeed; session material follows the approved protection profile.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-09 — Constrained file processing

**Requirement:** Use relevant format/content validation, private pending state and constrained parser permissions/network/resources before analysis or indexing.

**Links/source:** CH-04; FR-06/18; US-04/06/10; KAN-21/22. **Guidance topic:** UPLOAD.

**ST-09 — planned check (Not run):** Allowed formats/limits; harmless valid, mismatched-format, oversized/failure fixtures; processor privilege inspection.

**Expected outcome:** Only validated files become available; rejected/failed input yields no unintended execution/access or unbounded processing.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-10 — Least-privilege services/environments

**Requirement:** Bound service/deployment identities, routing administration and credentials to approved functions/environments; do not grant ordinary app code broad recovery/config authority.

**Links/source:** CH-05; FR-12; INF-01–08; US-02/07/08. **Guidance topic:** ASVS; AWS.

**ST-10 — planned check (Not run):** Approved service/resource/environment matrix; inspect privileges and try allowed versus unrelated operations.

**Expected outcome:** Necessary functions work; unapproved resource/customer/configuration/environment actions fail.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-11 — Encryption coverage

**Requirement:** Use maintained standard mechanisms for authenticated encrypted transport and approved at-rest protection of applicable stores/files/backups/logs; no custom crypto.

**Links/source:** CH-06; NFR-08–10; DR-01–05; all data stories. **Guidance topic:** TLS; ASVS.

**ST-11 — planned check (Not run):** Actual path/store inventory and approved profile; inspect applicable connection/storage settings and enforcement.

**Expected outcome:** Every scoped path/store has evidence of approved protection; exceptions are explicit and approved.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-12 — Key/secret lifecycle

**Requirement:** Control credential/key access, storage, issuance, rotation/revocation and recovery; keep secrets out of source, errors, audit bodies and AI content.

**Links/source:** CH-06; NFR-16; INF-07/08; all service stories. **Guidance topic:** ASVS; AWS.

**ST-12 — planned check (Not run):** Credential inventory/consumers; synthetic secret markers, leak checks, approved access and revoked-credential fixtures.

**Expected outcome:** Only intended roles/services access needed secrets; revoked credentials cannot authorise; checked outputs contain no markers.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-13 — Protected minimised audit

**Requirement:** Define essential read/write/admin/source-history events, restrict readers, protect against unauthorised alteration and apply minimisation/retention.

**Links/source:** CH-07/12; NFR-03; DR-04/05; US-02–08; KAN-17/18. **Guidance topic:** ASVS.

**ST-13 — planned check (Not run):** Approved event schema/access/retention/failure policy; normal/denied actions and unauthorised event viewing/alteration.

**Expected outcome:** Events have accurate trusted context, no unnecessary content/secrets and no unapproved modification.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-14 — Detection, response and safe failure

**Requirement:** Reuse the incident runbook; define security signals, responder and safe action-specific behaviour when identity/routing/audit/storage/AI fails.

**Links/source:** CH-07; FR-22; NFR-14; US-01–10. **Guidance topic:** ASVS; project incident runbook.

**ST-14 — planned check (Not run):** Approved event/owner/failure policy; simulated selected failures/events and response walkthrough.

**Expected outcome:** No unsafe default permission or false success; required signals reach the approved responder and evidence is preserved.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-15 — Workload/cost enforcement

**Requirement:** Define justified operation/user/customer bounds, timeouts/concurrency and safe rejection for exposed requests/processing, plus an actionable budget response.

**Links/source:** CH-08; FR-06/18/21/22; NFR-05/07/15; US-01–10. **Guidance topic:** ASVS; LLM10 topic.

**ST-15 — planned check (Not run):** Approved representative workload and limits; within-/above-bound synthetic checks in a later authorised isolated environment.

**Expected outcome:** Permitted workload succeeds; excess work/retries remain bounded without breaking isolation.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-16 — Reviewed bounded delivery

**Requirement:** Use reviewed source/config/dependency changes, suitable secret/code/dependency/config checks, trusted build inputs and bounded agent/pipeline credentials.

**Links/source:** CH-05/09; NFR-16; INF-08; all stories. **Guidance topic:** SSDF.

**ST-16 — planned check (Not run):** Actual toolchain/gate policy; representative review/build with inert failing-check fixtures; privilege inspection.

**Expected outcome:** Required failed gates block release; only approved reviewed inputs and limited credentials reach intended environments.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-17 — Vulnerability response

**Requirement:** Define intake/triage ownership, risk-based remediation targets, escalation and re-evaluation triggers for security-sensitive changes/dependency/model updates.

**Links/source:** CH-09; all included features. **Guidance topic:** SSDF.

**ST-17 — planned check (Not run):** Approved severity/response policy and fictional finding; intake/triage/escalation/remediation-evidence walkthrough.

**Expected outcome:** Findings have visible owner/decision/deadline and verification; overdue/accepted risk remains visible.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-18 — Protected recovery

**Requirement:** Restrict backup/recovery administration, protect copies from unintended application deletion and validate ownership/history/deletion on restore.

**Links/source:** CH-13; FR-19; NFR-09/10; US-02–08; KAN-20/21. **Guidance topic:** ASVS; project lifecycle.

**ST-18 — planned check (Not run):** Approved backup/access/deletion/recovery policy; A/B fixtures; unapproved recovery-copy change attempts and permitted isolated timed restore.

**Expected outcome:** Recovery resists unapproved changes and restores correct ownership/history/deletion without silently reintroducing access/content.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-19 — Scoped AI context, conditional

**Requirement:** Enforce permissions on every actual retrieval/index/cache/history path outside model control and recheck relevant access after membership changes.

**Links/source:** CH-10; FR-10/14/19/20; US-10; KAN-22. **Guidance topic:** LLM02/LLM08 topics.

**ST-19 — planned check (Not run):** Approved AI flow inventory, distinct A/B synthetic markers and membership changes across actual paths.

**Expected outcome:** Disallowed markers never enter permitted caller retrieval/context/output in the suite; scoped answers still work.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-20 — Untrusted AI intake/output, conditional

**Requirement:** Treat user/document/model content as data, not authority; maintain provenance/controlled intake, safely handle outputs and never rely on prompt secrecy for permissions.

**Links/source:** CH-10; FR-18/20; US-06/10; KAN-21/22. **Guidance topic:** LLM01/LLM04/LLM05/LLM07 topics.

**ST-20 — planned check (Not run):** Approved intake/output design; harmless adversarial instruction and output-marker fixtures in isolated evaluation.

**Expected outcome:** Untrusted content grants no authority, executes no active output and remains traceable/removable under the approved policy.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-21 — AI actions/evaluation/limits, conditional

**Requirement:** Define grounded-answer evaluation and change gates, usage limits and no state-changing tools unless expressly approved with validated/re-authorised inputs and human checkpoints.

**Links/source:** CH-08/10; FR-20; US-10; KAN-22. **Guidance topic:** LLM06/LLM09/LLM10 topics.

**ST-21 — planned check (Not run):** Approved corpus/capabilities/thresholds/limits; check grounded/insufficient-evidence answers, config changes, disabled actions and over-bound usage.

**Expected outcome:** No unapproved actions or cross-customer access; approved quality/limit gates pass before relevant release.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-22 — AI data contract, conditional

**Requirement:** Before using Bedrock, verify actual model/features/destinations/data-use terms/logging/retention against approved policy rather than assuming provider-wide guarantees.

**Links/source:** CH-11; NFR-08/09; FR-19/20; US-10; KAN-22. **Guidance topic:** AWS; LLM02 topic.

**ST-22 — planned check (Not run):** Exact proposed model/API/features, primary provider documents and policy; inspect actual routing/settings/copies, later synthetic marker checks.

**Expected outcome:** No unapproved destination/retention setting; configuration and documented terms support the claimed handling.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-23 — Report/provenance protection

**Requirement:** Authorise source/author/history fields and edits, preserve approved version links and keep untrusted content inert in actual viewer/export formats.

**Links/source:** CH-03/12; FR-04/05/16/17; US-03–05; KAN-18/20/21. **Guidance topic:** ASVS; project provenance.

**ST-23 — planned check (Not run):** Approved source/report permissions/history and actual formats; wrong-owner/author/version changes and harmless active-content markers.

**Expected outcome:** Unauthorised attribution/history edits fail; permitted amendments remain visible and output stays inert as designed.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

## SR-24 — Evidence-backed acceptance

**Requirement:** Record scope, missing decisions/flows and test coverage; require founder-approved security acceptance before relevant implementation and actual evidence/residual-risk decisions before release.

**Links/source:** CH-14; AS-01/04–10; all stories; KAN-16–22. **Guidance topic:** ASVS; SSDF; project framework.

**ST-24 — planned check (Not run):** Current baseline, approved scope/permissions, reconciled design and review/test records; inspect a representative story/gate.

**Expected outcome:** No unapproved scope/risk or unexecuted tests are described as signed off, mitigated or release-ready.

**Evidence needed:** relevant configuration/revision, allowed and denied outcomes or walkthrough record, and scope limitations. Any missing policy/target in the preconditions is a founder decision—not an invented value. No result or effectiveness is claimed.

# Security quality proposals — not inserted into v2

Provisional SNFR IDs avoid renumbering existing NFRs. Status Draft/Open; priority proposed Must when applicable. No numerical target is invented. These are control-quality proposals, not new product features.

| ID | Outcome to measure | Open policy/values | Verification |
| --- | --- | --- | --- |
| SNFR-01 | Authentication strength and sensitive-change checks cover every approved protected role/operation; recovery is consistent | AS-04 role/factor/recovery policy | SR/ST-01/02 |
| SNFR-02 | All actual session/grant paths honour the approved access-removal policy; residual exposure documented | AS-04/05 bound/session/grant rules | SR/ST-03–06 |
| SNFR-03 | Every scoped data path/store and secret has an approved protection/access/lifecycle profile, with explicit exceptions | AS-06 profile, ownership and rotation/revocation values | SR/ST-10–12 |
| SNFR-04 | Findings receive risk-based triage/remediation, escalation and verification within approved response targets | AS-07 severity/response windows and accepted owners | SR/ST-16/17 |
| SNFR-05 | Essential signals, audit-failure response and recovery meet the approved ownership/time/evidence conditions | AS-05/06 event, response and recovery targets | SR/ST-13/14/18 |
| SNFR-06 | Actual requests/processing remain within approved user/customer/concurrency/cost bounds with safe threshold responses | AS-05/06/08/10 limits, periods and evaluation criteria | SR/ST-15/21 |

# Provisional risk register

Likelihood and current control effectiveness are **unassessed**; no numeric score, CVSS value or definitive overall severity is assigned. Order below is a proposed discussion priority based on Citadel's customer-data and report-trust concerns, not a verified probability ranking. Proposed decision owner: founder. **No risk is accepted, fixed or proven mitigated.**

| Risk | Business impact | Proposed treatment | Residual uncertainty |
| --- | --- | --- | --- |
| R-01 Cross-customer exposure | Potential severe confidentiality/trust loss; T-01/02/07/10 | Reduce through verified identity/routing/access, private stores and scoped retrieval; SR-01–06/10–12/19–22 | Permissions, identity/grants, actual flows and effectiveness untested |
| R-02 Account/admin compromise | Unauthorised membership/routing/platform changes; T-01/02/09 | Reduce through stronger authentication/recovery, least privilege and reviewed changes; SR-01–05/08/10/16/17 | MFA/recovery/support model, service privileges and delivery evidence |
| R-03 Untrustworthy evidence | Human decisions rely on altered/false-attribution reports; T-03/05 | Reduce through authorised source/history edits and safe output; SR-05/07/13/23 | Report formats, grants and history/deletion policy |
| R-04 Unsafe intake/AI, conditional | Data/service compromise or misleading AI work; T-04/05/10 | Reduce or avoid/defer unneeded formats/capabilities; enforce boundaries; SR-07/09/19–22 | Processors, inclusion, evaluations and provider configuration |
| R-05 Data/evidence loss | Lost records/history/investigation/recovery; T-08 | Reduce through protected audit/recovery and lifecycle checks; SR-13/14/18 | Recovery, deletion, retention, responder and failure-policy decisions |
| R-06 Build/cloud compromise | Untrusted changes defeat intended safeguards; T-07/09 | Reduce through bounded identities, protected secrets and reviewed delivery/maintenance; SR-10–12/16/17 | Actual stack/pipeline and response deadlines |
| R-07 Availability/cost exhaustion | Unavailable workflows or unaffordable workload; T-06 | Reduce or defer through limits/timeouts/actionable cost response; SR-14/15/21 | Workload, budget, thresholds and affordable exposure unknown |

# Coverage and proportionality

- FR-01; US-01: CH-01/02/03/08; SR-01–04/08/15.

- FR-02; US-02: CH-02/03/05; SR-05/07/10.

- FR-03; US-03; DR-02: CH-03/12; SR-07/23.

- FR-04/05/16/17; US-04/05; DR-03/04: CH-02/03/12; SR-05–07/13/23.

- FR-06/18; US-06: CH-02/04/08; SR-06/09/15.

- FR-07/08/11–15; US-07/08; DR-01: CH-01/02/05/07; SR-01–05/08/10/13/14.

- FR-09/21; US-09: CH-02/08; SR-05/15 plus existing scoped credential/revocation checks; conditional.

- FR-10/20; US-10: CH-08/10/11; SR-19–22; conditional.

- FR-19; NFR-09/10: CH-06/13; SR-11/12/18, plus SR-22 if AI retained copies exist.

- FR-22: CH-07/08; SR-14/15, plus conditional SR-21.

- NFR-01/02: identity, authorisation, routing and conditional AI safeguards.

- NFR-03 and DR-05: CH-07/12/13; SR-13/14/18.

- NFR-04–07/15: CH-08; SR-15/21; actual service targets remain Open.

- NFR-08: CH-06/11; SR-11/12/22; region choice remains Open.

- NFR-11/12: no separate defect established; consider usable protection and supported devices when choosing authentication.

- NFR-13: CH-12; SR-13/23; time/provenance semantics retained.

- NFR-14: CH-07/13; SR-14/18; responsibility/targets remain Open.

- NFR-16: CH-06/09; SR-12/16/17; synthetic-data rule preserved.

- INF-01–04: CH-01–07; applicable identity/app/storage boundaries.

- INF-05/06: CH-08/10/11; conditional API/AI controls.

- INF-07–09: CH-04–09/13; audit, services, lifecycle and resource bounds.

- D-01–05 and P-01–05 preserved; no new grants or autonomous authority.

- AS-01–10 remain Open. AS-03 commercial details matter only where they change scope/priorities.

Review triggers include changes to scope, grants, customer routing/stores, formats, report handling, identity/session model, dependencies/build path, provider/model, prompts/retrieval/history/tools, region/retention or service targets.

Payment controls, live drone/industrial control, Kubernetes/container controls, mobile-app verification and a full compliance programme are not automatically applicable. Neither are memory controls, raw prompt logging or an AI-action kill switch where no such capability exists. Assess them if scope changes. Account identifiers warrant minimisation questions, but synthetic fixtures and fictional customer industries do not establish legal/sector obligations.

# References checked

- [OWASP ASVS](https://asvs.owasp.org/): retrieved overview presents version 5.0.0 as stable; used as a verification framework, not certification or an approved verification level.

- [OWASP MFA guidance](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html): application-specific authentication/recovery and privileged MFA recommendations.

- [OWASP File Upload guidance](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html): proportionate content validation, private intake and processing-boundary checks.

- [OWASP transport guidance](https://cheatsheetseries.owasp.org/cheatsheets/Transport_Layer_Security_Cheat_Sheet.html): established protected transport. No custom cryptography/algorithm analysis or specific suites are proposed.

- [OWASP LLM risks](https://genai.owasp.org/llm-top-10/): retrieved page lists 2025 categories; topic IDs are not verification controls.

- [AWS Bedrock security responsibility](https://docs.aws.amazon.com/bedrock/latest/userguide/security.html): shared responsibilities; actual customer settings/data choices need assessment. No model-specific retention/training/region guarantee inferred.

- [NIST SP 800-218 v1.1](https://csrc.nist.gov/pubs/sp/800/218/final): named secure-development reference, not a conformance claim or a claim that no other applicable material exists.

The safeguards/tests are tailored Citadel proposals, not verbatim standard text. Exact ASVS control IDs, verification level, ATT&CK/ATLAS IDs and legal/sector mappings have not been verified/adopted and are not invented. Exact provider settings must be verified for the actual selected configuration before reliance.

# Readiness and handover

This records the Step 18 requirements-level review and its limitations. It does not grant security/design/implementation/release approval.

Proposed decision sequence: confirm scope and exact permissions; decide authentication/recovery/revocation expectations; confirm data protection, service/budget and response policy; reconcile actual flows and approve testable acceptance. These gaps block their specified downstream acceptance claims, not completing this review.

Reuse existing RC findings and KAN-16–22. Adding SRs does not automatically close them. The Security Engineer owns the securing approach, safeguards and necessary changes. The Architect integrates those changes into the technical design. The Product Owner records agreed effects in the requirements/backlog without adjudicating architecture or security. Preserve v1 and v2; only the founder accepts residual risk and approves the final backlog.

**Saving status:** workspace access has returned; the corrected review and original historical copy are saved locally in the repository. No GitHub publication is claimed. No Jira/Confluence writes, cloud changes, scans or application/security tests were run. No Step 19 consolidation was executed. Role ownership and handover were corrected on 24 December 2026.
