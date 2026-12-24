# Session 2 — exact Jira change proposal

Prepared and founder-approved 24 December 2026; applied to Jira. This preserves the reviewed proposal; actual key mapping is in session-2-jira-keys.json.

**Create 7 MVP epics and 23 FR stories; update 7 existing security tasks and KAN-5. Delete/reparent none. Add no ready-to-build labels.**

The founder approved the evidence-to-report core with Bedrock/partner API included and selected FastAPI/PostgreSQL/simple frontend/Docker Compose. Budget/outbound integration are explicitly deferred, not forgotten.

All exact fields, acceptance checks, NFR applicability and requirement mappings are in `session-2-backlog.json`. Local proposal IDs are never Jira keys. NFR/DR/SNFR rows map to relevant stories/security work; no automatic one-task-per-NFR conversion. Existing security descriptions and parents remain. Actual issue links must be created and checked after approval.

## Proposed epics

- E1: Evidence review, findings and source-linked reporting.
- E2: Public website and customer access.
- E3: Private file intake and retrieval.
- E4: Own-customer account administration.
- E5: Platform administration and operations.
- E6: Bedrock assistance.
- E7: Controlled partner API.

## Proposed stories

### S2-FR-01 — parent E2

Requirement FR-01: Provide authenticated sign-in and sign-out for permitted customer workspaces; reject invalid or logged-out sessions.

Acceptance and QA evidence:
Given a valid account, when sign-in succeeds, then only its permitted workspace is available. Given missing, expired or invalid credentials, protected requests return no customer records. Given logout, replaying the old session is rejected. Identity product and detailed session lifecycle remain architecture work. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-04, NFR-05, NFR-07. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-16, KAN-18. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-02 — parent E1

Requirement FR-02: Allow users to find and view permitted own-customer records, enforcing ownership on searches and other data operations.

Acceptance and QA evidence:
Given customer A's user, when requesting or searching A's permitted records, then those records are available. When requesting B's identifiers or altering customer fields, then access is denied and B's information is not returned or changed. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-06, NFR-09, NFR-10. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-18, KAN-20, KAN-21. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-03 — parent E1

Requirement FR-03: Display authorised observations linked to locations or assets with timestamps and explicit missing/stale-data handling.

Acceptance and QA evidence:
Given authorised fictional observations, when selecting a location/asset, then its recorded observations and timestamps appear. Missing or stale information is identified rather than presented as current. Exact schema and freshness: AS-05/09. No live feed, automatic alerting or map product is assumed. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-06, NFR-09, NFR-10. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-18, KAN-20, KAN-21. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-04 — parent E1

Requirement FR-04: Allow permitted analysts to view authorised imagery and save findings linked to the source and owning customer.

Acceptance and QA evidence:
Given permitted imagery and write permission, when saving a finding, then it is linked to the correct source and customer. A user without write permission or with another customer's imagery reference cannot create or change the finding. This proposes analyst-assisted work, not automated image recognition. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-06, NFR-09, NFR-10. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-18, KAN-20, KAN-21. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-05 — parent E1

Requirement FR-05: Allow permitted analysts to prepare, save and retrieve assessments/reports linked to authorised source records; apply equivalent checks to any approved exports.

Acceptance and QA evidence:
Given authorised source records, when saving a report, then it retains customer ownership and references its sources. Retrieval/export, if approved, enforces the same permissions. An inaccessible source cannot be included through a changed ID. Report structure, workflow, formats and edit rights remain AS-01/04/09. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-06, NFR-09, NFR-10. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-18, KAN-20, KAN-21. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-06 — parent E3

Requirement FR-06: Provide authorised private file upload/download, enforce approved file limits and reject unauthorised or invalid requests safely.

Acceptance and QA evidence:
Given an allowed file within approved limits, when uploaded, then it remains private and belongs to the correct customer. Disallowed/oversized files are rejected safely; unauthenticated or other-customer download requests disclose no file content. Formats, limits and processing/quarantine requirements remain AS-09 and security review. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-07, NFR-09, NFR-10. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-21, KAN-20. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-07 — parent E4

Requirement FR-07: Allow customer administrators to manage only approved own-organisation memberships and roles, with audited changes.

Acceptance and QA evidence:
Given authorised administration, when changing membership, then only approved own-organisation changes succeed and an audit event is recorded. Cross-customer changes and assigning an unauthorised privilege are denied. Removed-user access and last-administrator handling require an approved policy under AS-04. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-09. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-17, KAN-18. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-08 — parent E5

Requirement FR-08: Provide a separate portal for explicitly permitted platform administration, with privilege checks and audit events.

Acceptance and QA evidence:
Given permitted platform privileges, when performing an approved admin operation, then it succeeds with an audit event. Ordinary customer credentials cannot perform it. Administrative status alone does not grant access to customer content. Exact operations and support-access policy remain AS-04. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-04, NFR-09, NFR-10, NFR-14, NFR-15. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-17, KAN-18, KAN-20. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-09 — parent E7

Requirement FR-09: Provide authenticated partner access limited to approved customer/operation scopes, with revocation and request bounds if included in the release.

Acceptance and QA evidence:
Given valid scoped credentials, permitted calls succeed. Missing, invalid, revoked, wrong-scope and other-customer credentials/identifiers fail safely. Requests beyond approved bounds are limited. Integration purpose and numeric limits remain AS-10. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-07, NFR-15. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-19, KAN-18, KAN-20. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-10 — parent E6

Requirement FR-10: Provide approved AI assistance through AWS Bedrock with retrieval authorisation outside the model, permitted customer sources only, and human operational authority.

Acceptance and QA evidence:
Given an authorised caller and permitted sources, answers use only allowed data. Other-customer markers, secrets and unauthorised actions remain inaccessible even when a prompt or document requests them. Retrieval permissions are enforced outside the model. Unavailable AI produces a clear failure rather than a fabricated result. Specific input types, grounding/citation requirements, users and actions remain AS-08; no imagery-understanding capability or autonomous tool use is assumed. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-07, NFR-09, NFR-15. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-22, KAN-18, KAN-20, KAN-21. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-11 — parent E1

Requirement FR-11: Permission contract — Enforce an explicit role-by-action matrix for records, imagery, findings, reports, exports, memberships, role assignment and platform operations. Administrative role names do not imply content access.

Acceptance and QA evidence:
Given each approved role/action pair, when invoked directly, then permitted own-customer actions succeed and denied/cross-customer actions disclose or change no protected data. The matrix must be approved before this check can pass. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-06, NFR-09, NFR-10. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-18, KAN-20, KAN-21. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-12 — parent E5

Requirement FR-12: Customer onboarding and trusted routing — An authorised onboarding operation associates a customer and its initial permitted administrator with the correct separate database/storage. Select resources from verified membership; reject absent, inconsistent or unauthorised routing.

Acceptance and QA evidence:
Given valid membership, requests resolve only to its authorised customer resources. Tampered customer/resource IDs, absent mappings and inconsistent restored mappings fail without another customer data access. Onboarding actors require the approved matrix. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-04, NFR-09, NFR-10, NFR-14, NFR-15. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-17, KAN-18, KAN-20. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-13 — parent E1

Requirement FR-13: Account activation and recovery — Define account activation and recovery under the chosen identity approach; where invitations are used, enforce approved expiry, single-use and revocation behaviour. Recovery cannot add privileges or change customer ownership implicitly.

Acceptance and QA evidence:
Valid authorised activation/recovery restores only approved access; expired/reused/revoked invitations where applicable and unauthorised recovery requests do not create access. Authorities and timings remain Open. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-06, NFR-09, NFR-10. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-18, KAN-20, KAN-21. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-14 — parent E1

Requirement FR-14: Access removal and role changes — Account disablement, membership removal and permission reductions affect subsequent protected operations, including existing sessions, within an explicitly approved revocation bound.

Acceptance and QA evidence:
Disable a user or reduce privileges while a session is active, then replay protected requests. Verify denial of removed privileges within the approved bound without preventing unrelated permitted users. Bound remains Open. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-06, NFR-09, NFR-10. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-18, KAN-20, KAN-21. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-15 — parent E1

Requirement FR-15: Last-administrator protection — Prevent accidental loss of all customer administration through an approved last-administrator removal or transfer procedure.

Acceptance and QA evidence:
Attempt last-admin removal/downgrade; apply the approved refusal or completed-transfer rule, including concurrent changes. Exact procedure remains Open; no permanent platform content access is implied. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-06, NFR-09, NFR-10. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-18, KAN-20, KAN-21. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-16 — parent E1

Requirement FR-16: Source-linked report history — Identify saved report versions and the source/finding versions supporting them. Expose relevant amendments; do not silently make an old report appear to rely on different evidence.

Acceptance and QA evidence:
Save a report, amend a finding/source and retrieve the report version. Verify its evidence linkage and visible amendment/deletion state under the approved retention policy. Report approval/locking is not assumed. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-06, NFR-09, NFR-10. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-18, KAN-20, KAN-21. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-17 — parent E1

Requirement FR-17: Conflicting edits — Detect conflicting updates to editable findings, reports and sensitive administration records rather than silently discarding an earlier change.

Acceptance and QA evidence:
Two permitted users edit the same saved version. The second conflicting update receives a safe conflict result or an approved explicit resolution; no silent lost update. Applies only to included editable entities. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-06, NFR-09, NFR-10. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-18, KAN-20, KAN-21. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-18 — parent E3

Requirement FR-18: Controlled upload lifecycle — Preserve file ownership and communicate pending, available or rejected state where intake processing is required. Do not expose a file to analysis or AI before required validation completes.

Acceptance and QA evidence:
Valid approved files become available only after required checks. Disallowed, oversized, failed or repeated submissions produce bounded safe outcomes and no unintended duplicates/exposure. Numeric limits and retry policy remain Open. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-07, NFR-09, NFR-10. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-21, KAN-20. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-19 — parent E5

Requirement FR-19: Deletion across retained copies — Apply the approved customer-data lifecycle to actual retained copies and derived content, including versions, files, indexes, AI history, logs and backups where present; define restored-data deletion handling.

Acceptance and QA evidence:
Delete/expire a fixture and inspect each applicable retained copy under the approved policy; test a restore and confirm deletion/ownership handling. Approved exceptions must be explicit, not treated as an immediate purge promise. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-04, NFR-09, NFR-10, NFR-14, NFR-15. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-17, KAN-18, KAN-20. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-20 — parent E6

Requirement FR-20: Bounded AI answers — If AI assistance is included, define allowed users, sources, output types, attribution and insufficient-evidence behaviour; keep state-changing actions outside scope unless expressly approved.

Acceptance and QA evidence:
Using agreed representative sources/questions, check authorised source attribution, unsupported-answer handling and prohibited actions. Distinguish model quality from service failure and verify the agreed acceptance threshold. Corpus and threshold remain Open. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-07, NFR-09, NFR-15. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-22, KAN-18, KAN-20, KAN-21. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-21 — parent E7

Requirement FR-21: Partner capability boundary — If partner access is included, tie each exposed operation to an approved integration purpose, customer scope, fields, credentials and limits.

Acceptance and QA evidence:
Permitted integration calls succeed; disallowed operations/fields/customers and revoked credentials fail. Verify approved rate/volume limits. No partner purpose or release inclusion is inferred. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-05, NFR-07, NFR-15. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-19, KAN-18, KAN-20. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-22 — parent E5

Requirement FR-22: Defined service-failure behaviour — Give users accurate failure/delay states for unavailable dependencies and define which operations may continue when processing or audit capture is unavailable.

Acceptance and QA evidence:
Simulate approved dependency-failure cases; observe explicit outcomes, no false success and no unauthorised fallback. Audit-critical versus ordinary operations follow the approved failure policy, still Open. Evidence: record expected/observed result and relevant fixture/revision. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-04, NFR-09, NFR-10, NFR-14, NFR-15. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-17, KAN-18, KAN-20. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

### S2-FR-23 — parent E2

Requirement FR-23: Draft — lesson-required public website: show approved fictional company information publicly and route protected customer/admin functions through authentication without publishing customer data.

Acceptance and QA evidence:
QA loads the approved public pages anonymously, verifies no customer fixtures/metadata, then requests protected routes and verifies denial without valid authority. Valid permitted login still works. Not run.

Must not: Never return/change another customer’s data or accept a permission decision from untrusted input or model output.

Applicable NFR rules: NFR-01, NFR-02, NFR-03, NFR-08, NFR-11, NFR-12, NFR-13, NFR-16, NFR-17, NFR-04, NFR-05, NFR-07. These are acceptance rules, not separate tasks. Resolve applicable Draft/Open targets before build readiness.

Security: link existing tasks KAN-16, KAN-18. Their linked SR requirements apply to this story’s actual paths. No ready-to-build label until relevant policy and security acceptance are approved.

Dependencies: approved grants and relevant schemas/service limits. Budget and outbound integration are founder-deferred; no cloud deployment/egress until resolved.

Source: docs/03-requirements.md; docs/02-user-flows.md; decisions.md.

## Existing records to update

KAN-5: correct title/description to requirements and design. KAN-16–22: append current architecture and mapped safeguards/tests, retain provenance and link to the protected new stories. Do not duplicate generic login example tickets.

## Approval and execution record

After founder approval, recheck current issues, create epics before stories, map proposal IDs to returned keys, append the reviewed security additions and create real issue links. Fill all applicable requirement Jira cells from actual returned keys. No sprint/status/ready-to-build changes are included. Confluence decisions/product/architecture pages require a corresponding reviewed alignment.

Applied: MVP epics KAN-23–29; FR stories KAN-30–52; KAN-16–22 updated without
reparenting/deleting or losing their original labels/descriptions; KAN-5 corrected.
Verified 66 real security/story links and 14 epic document links. No sprint/status
or ready-to-build changes. LP-01–15 approved; budget/outbound remain deferred.
