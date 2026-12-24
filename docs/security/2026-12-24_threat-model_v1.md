# Citadel Operations — threat model

Version 1.0 | 24 December 2026 | KAN-11; existing KAN-16–22 | Status: proposed secure design; not tested or signed off.

| Version | Date | Change |
| --- | --- | --- |
| 1.0 | 24 December 2026 | Full architecture v2 security review; retain T-01–10, CH-01–14, SR-01–24 and ST-01–24 and append new IDs. Record Chief's explicit policy decisions and unresolved risks. |

## 1. Scope, evidence and assets

Reviewed repository baseline main 05c1bd523e4e02da058bbeb0061511cb2bc1cf45 and the founder-approved Architecture v2 change set published in [PR 6](https://github.com/ApacheSBC/CitadelOperations42/pull/6), commit 8313075743d254d015ac27f41f4cbed30ccd92ab. The architecture is a design, not an installed or proven system. Read [canonical requirements](../03-requirements.md) S3-01 (75 IDs, LP-01–15), [company and risk appetite](../../company.md), [decisions](../../decisions.md), [architecture](../architecture/v2/README.md), [classified DFDs](../architecture/v2/data-flow-diagrams.md) and their five editable source diagrams, [runtime](../architecture/v2/diagrams/runtime-v2.drawio), [entities](../architecture/v2/data-entity-catalogue.md), [profiles](../architecture/v2/deployment-profiles.md), [ADR-01–16](../architecture/v2/decision-records.md), [traceability](../architecture/v2/traceability-and-handover.md), [logical model](../05-data-model.md), [user flows](../02-user-flows.md), [prior review](security-review-v2.md) and [challenge history](../requirements/requirements-challenge-log.md). Existing KAN-16 through KAN-22 were re-read via Jira; all seven remain To Do. Followed repository citadel-security-reviewer skill (no standalone secure-design skill was available). The approved Confluence working framework and Session 1 incident runbook were read. The proposed v2 playbooks extend its triage, contain, investigate, recover, communicate and learn sequence. External communication requires Chief approval; capture remediation in existing Jira tasks. No operational response capability is assumed.

**Company-ending failure already approved:** one customer accesses another customer's records or files through any channel, including indirectly via an AI answer, derived data or a privileged operator. No release with known cross-customer access paths, exposed credentials or untested privileged access; Chief alone adjudicates residual risk.

In scope: public site, user and staff portals, Keycloak, customer routing, evidence review, private PDF/JPEG/PNG uploads, findings/reports, admin and account lifecycle, scoped inbound partner API (contract gated), AWS delivery and operations, account boundaries and the later AI assistant. Production design; synthetic on-demand demo, local adapter and public static showcase. Out of scope: live customers/data, autonomous operational decisions, write-capable agents, arbitrary tool endpoints, external partner contract execution, outbound business integration, live observation streams/WebSockets, persistent conversations, actual deployment, penetration testing or acceptance of any risk. Human users retain authority.

### Reviewed founder decisions (round 1)

- Keep minimised demo audit evidence outside workload teardown for no more than 30 days; no customer content. Production retention is not decided.
- Require a separate production log-archive account. The one-account demo compromise risk remains open until an individual demo is authorised; no acceptance now.
- Future chatbot retains no conversation history, uses only caller-reauthorised read-only lookup, fails closed if a required security check is unavailable. Design only, no live model invocation.

Keycloak and MFA for all human users, EKS, dedicated customer RDS instances subject to cost verification, eu-west-2 and Bedrock were already chosen. Local LP-01–15 remains approved. No other policy, model activation, scope change or expenditure is assumed approved.

### Assets and information classification

P = public; I = internal; C = customer confidential; R = restricted. Treat all synthetic personal information as if it were real without claiming actual legal applicability. C and R do not enter static showcase. A customer key is immutable and derived from trusted membership, not user input. R audit identifiers are minimised/pseudonymous and not customer content.

| Asset | Classification | Owner and loss scenario |
| --- | --- | --- |
| Identity credentials, MFA, sessions, invitations, membership and route registry | R | Identity/platform owner; loss permits impersonation, privilege changes or redirection to another customer. |
| Observations, source files/revisions, geospatial metadata, findings/reports and provenance | C | Owning fictional customer; disclosure ends trust, tampering invalidates evidence and operational assessment. |
| Customer-specific databases, S3, job references and derived pgvector corpus | C or R by record | Owning customer; shared or misrouted store defeats separation. Retain owner/source/version with every derived record. |
| Model inputs/outputs, transient tool context, prompt/configuration, model/guard versions | R; source excerpts C; configuration I/R | AI service owner; disclosure, poisoned context or misleading advice may expose data or distort decisions. |
| Audit events, recovery copies, encryption keys, IAM and deployment identities, Terraform state | R | Security and platform operators; mutable audit destroys accountability; keys/state/backup can bypass all application checks. |
| Public materials, approved walkthrough, README and build metadata | P or I until reviewed | Product/delivery owner; accidental exposure of private identifiers, credentials or sensitive records. |

### Trust boundaries

The authoritative IDs/directions/classifications are in the v2 DFD catalogue; repeated aliases are views of the same component, not additional services. Boundary pairs: internet to ingress, web/staff to identity, shared router to one customer handler; each handler to its own RDS/S3/queue, queue to Lambda; shared app to AI; customer-specific retrieval and tool services, AI to Bedrock in London; AI response to caller; all services to minimised audit; workload to independent production archive; operator/CI and AWS/Kubernetes control plane. Local checks do not prove AWS-specific isolation and the static profile contains no protected features. One-account demo is a documented residual boundary difference, not lighter authorisation.

### AI inventory (later; design only)

| Entity / owner | Provider or source | Data and authority / retention |
| --- | --- | --- |
| P7.1/A1 and chat UI / C10 | FastAPI/Jinja2, Keycloak verified context | Session, role, customer from token/current membership only; question R; no prompt controls permissions; transient. |
| P7.2/A2 and E6In / C12 | Bedrock Classic input guard, private regional endpoint candidate | Minimised question and classification; guard decision is not authorisation; on error refuse. |
| P7.3/A3, D7/D8 and E6Embed / C11/12 | Customer's approved source revisions in dedicated RDS pgvector; Titan Text Embeddings V2 candidate | Server-owned customer and document/revision/ACL/expiry filter; query vector and excerpts only; vectors inherit source lifetime; no shared corpus. |
| P7.4/A4 and PS/PN / C05/10 | Allowlisted read-only application lookup of authorised source revisions and permitted records via caller context | Reauthorise caller, exact resource/fields at target handler for every tool call. No arbitrary URL, command, write or external action. No network or operator credentials exposed to model. |
| P7.5/A5, D9, E6Context / C10/12 | Server-owned bounded prompt/context, Classic guard | Request RAM only, no persisted transcript, no secrets/system-prompt authorisation, no cross-request state; combined context rechecked. |
| E6Model / C12 | Amazon Bedrock; Nova Lite candidate amazon.nova-lite-v1:0; London direct; actual account/terms/quota gated | Bounded minimised input; untrusted result; no autonomous action, delegation, training, fine-tuning or model-provided permission. No inference profiles or fallback. |
| P7.6/A6 and E6Out / C10/12 | Classic output guard and app schema/provenance validation | Answer plain inert text with approved source revisions or refusal. No active HTML, code or safety-critical invented answer. |
| P7.7/A7, P4R and D5 / C10/14 | Trusted app refusal, minimised audit | Generic denial; correlation, outcome/versions and bounded usage only; no raw prompt, answer, token or excerpt; no persistent conversation. |
| P9 and U09–U13 / C11 | Validated source in owning S3; approved source revisions, Titan embedding candidate | Independent scoped writer role; no external sources; explicit approval/expiry/delete cascade. No training or fine-tuning. |
| Delivery/model/config lifecycle / C15 | Versioned app and provider configuration, reviewed model/guard versions and evaluation fixtures | No coding agent with production credentials; reviewed changes, signature, scans and eval gates. Operator kill-switch; Chief authorises reactivation. |

## 2. Threat analysis

Design hypotheses, not observed vulnerabilities. STRIDE letters: S spoofing, T tampering, R repudiation, I information disclosure, D denial of service, E elevation of privilege. Likelihood 1 unlikely, 2 plausible, 3 likely given assumed exposed surface; impact 1 minor, 2 limited, 3 major, 4 company-ending. Score L×I: 1–3 Low, 4–5 Medium, 6–8 High, 9–12 Critical. Prioritisation is conservative pre-treatment judgement, not measured probability or accepted residual score. Reassess after configuration, tests and review. Techniques are reference mappings, not claims of exploitation. AI and infrastructure attack descriptions are defensive design scenarios using synthetic fixtures.

### Threat register

T-01–10 retain earlier meanings; v2-specific threats follow. Related risks share the same underlying control and test rather than duplicate requirements.

| ID | STRIDE | Element or crossing | Threat | Technique / reference | L | I | Rating | Treatment |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T-01 | S/E | E2–4/P3/D0 | Stolen credentials, weak enrolment/recovery or privileged session takeover. | ATT&CK Valid Accounts T1078; API2:2023 | 3 | 4 | Critical (12) | SR-01–04/40 |
| T-02 | I/E | P4/PS/PN/D1–4 | Wrong-customer object, route, field or stale grant permits cross-customer read/write. | API1/3/5:2023 | 3 | 4 | Critical (12) | SR-05/06/25/26 |
| T-03 | T/R | D1/D3/FR-04/05/16/17 | Forged source attribution, owner, author or revision invalidates report. | STRIDE T/R; API3:2023 | 2 | 3 | High (6) | SR-07/13/23 |
| T-04 | T/E | P6/P8/D2/D4 | Malformed or malicious input escapes validation boundary or becomes available before approval. | ASVS V5; ATT&CK exploitation for privilege escalation T1068 (analogy) | 3 | 4 | Critical (12) | SR-09/34/43 |
| T-05 | T/I | P1/P2/P4 | Untrusted browser/query or rendered content leaks session/data or makes unintended action. | OWASP ASVS V1/V2/V3; API8:2023 | 3 | 3 | Critical (9) | SR-07/08/30 |
| T-06 | D | C01/P4/P8/P7 | Exhaust requests, database, queue or AI capacity and spend. | API4:2023; LLM10 | 3 | 3 | Critical (9) | SR-15/33/43 |
| T-07 | I/S | C07/C08/C13 | Exposed keys, storage or insufficient channel protection enables unauthorised access. | ATT&CK Unsecured Credentials T1552; Cloud Storage Object T1530 | 2 | 4 | High (8) | SR-10–12/35 |
| T-08 | R/T/D | D5/C14 | Missing or altered audit or damaged recovery copies prevent detection, proof or restoration. | ATT&CK Disable or Modify Cloud Logs T1562.008 | 2 | 4 | High (8) | SR-13/14/18/38/39/41 |
| T-09 | T/E | C15/ECR/CI | Untrusted source, dependency, image or pipeline authority bypasses review. | ATT&CK Supply Chain Compromise T1195; LLM03; ASI04 | 2 | 4 | High (8) | SR-16/17/36/37/45 |
| T-10 | I/T/E | P7/E6/D7–9 | Poisoned context, cross-customer retrieval, unsafe output or model actions. | LLM01/02/04/05/06/08/09; ASI01/02/06 | 3 | 4 | Critical (12) | SR-19–22/27–33 |
| T-11 | S/T/E | F07/F12/F13/B04/B08 | Forged/replayed internal assertion or confused deputy directs a trusted service to wrong customer. | API1/2/5; STRIDE S/T/E | 3 | 4 | Critical (12) | SR-25 |
| T-12 | I | D1–4/D7–9/P4 | Shared cache, errors, aggregate counts, exports or notifications reveal another customer or existence. | API1/3; LINDDUN linking/detecting | 3 | 4 | Critical (12) | SR-26/29 |
| T-13 | E/T | P2/P3/D0/FR-07/08/12/15 | Staff tooling grants content access, changes routes or removes final admin without authority. | API5; ATT&CK Valid Accounts T1078 | 2 | 4 | High (8) | SR-02/05/25/40 |
| T-14 | S/E | P5/F10/F11/B06/B07 | Stolen or replayed partner grant accesses unapproved reports/fields. | API1/2/3/5 | 2 | 4 | High (8) | SR-03–05/15/25 |
| T-15 | T/E/D | D6S/D6N/U03–U08 | Queue job spoof/replay, wrong owner, unsafe redrive or exhausted parser/worker. | API4/8; ASVS V5 | 3 | 3 | Critical (9) | SR-43 |
| T-16 | I/T | P9/U09–13/D7/D8 | Poisoned, revoked, expired or customer-mismatched source persists in vector corpus. | LLM04/08; ASI06; ATLAS AML.T0066 Retrieval Content Crafting; AML.T0020 analogy only | 3 | 4 | Critical (12) | SR-27/29 |
| T-17 | T/E | A1/A2/A5/A04/A22 | Direct or embedded prompt instructions override intended goal or cause unapproved model call. | LLM01; ASI01; ATLAS AML.T0051 LLM Prompt Injection | 3 | 4 | Critical (12) | SR-28/29/30 |
| T-18 | I/E | A3/A07/A21/D7/D8 | Model-selected filter, missing ACL/revision or overly broad credentials returns another customer source. | LLM02/08; ASI03/06; ATLAS AML.T0040 AI Model Inference API Access | 3 | 4 | Critical (12) | SR-25/29 |
| T-19 | E/I/T | A4/A09 | Tool request abuses a legitimate lookup, invents resource or uses another caller authority. | LLM06; ASI02/03; ATLAS AML.T0053 AI Agent Tool Invocation | 3 | 4 | Critical (12) | SR-29 |
| T-20 | T/I | A6/A17/P4R | Model response contains active content, dangerous invented analysis or forged references. | LLM05/09; ASI05/09; ATLAS AML.T0051 LLM Prompt Injection | 3 | 3 | Critical (9) | SR-30 |
| T-21 | I | A5/A12/A13/E6/D9 | Prompt contains secrets, token or private context; memory persists or wrong conversation is reused. | LLM02/07; ASI06; ATLAS AML.T0051 LLM Prompt Injection | 2 | 4 | High (8) | SR-26/28/31 |
| T-22 | I/E | C10/C11/F26/A04/A13–15/A21/A22/U11 | Misconfigured model, guardrail or embedding routes outside London; provider handling not approved. | LLM02/03; ASI04; STRIDE I/E | 2 | 4 | High (8) | SR-31/45 |
| T-23 | D | A1/A5/E6/C15 | Concurrent/long requests, retry amplification or uncapped tokens incur runaway cost and deny service. | LLM10; API4; ASI08 (failure cascade analogy) | 3 | 3 | Critical (9) | SR-33 |
| T-24 | T/I | A2/A5/A6/E6 | Input/context/output guard is absent, downgraded or fails open; unsafe result passes. | LLM01/02/05; ASI01 | 3 | 4 | Critical (12) | SR-28 |
| T-25 | T/E | P7/P9/E6/C15 | Unapproved model, embedding, guard, orchestration or retrieval change regresses boundary safeguards. | LLM03/04; ASI04; ATLAS AML.T0010 AI Supply Chain Compromise | 2 | 4 | High (8) | SR-32/45 |
| T-26 | R/I | D5/A19/A20/U13 | Raw full transcript or credentials leak via diagnostic/AI logs; missing refusal/cost outcome obscures attack. | LLM02/07; LINDDUN disclosure; STRIDE R/I | 3 | 4 | Critical (12) | SR-26/38 |
| T-27 | E/I | EKS K/HS/HN/CHAT/C13 | Workload obtains node/other service role or unauthorised Kubernetes API permission. | ATT&CK T1078.004/T1609/T1611 | 2 | 4 | High (8) | SR-34/35 |
| T-28 | E/T | EKS runtime C13 | Untrusted image, host mount, privileged/root workload or vulnerable runtime expands blast radius. | ATT&CK Deploy Container T1610; Escape to Host T1611 | 2 | 4 | High (8) | SR-34/36 |
| T-29 | I/E | VPC endpoint/routing/egress C13 | Misconfigured public path, endpoint/IAM or network policy lets workload reach other customer or exfiltrate. | ATT&CK T1530/T1078.004; API8 | 2 | 4 | High (8) | SR-35 |
| T-30 | T/E | AWS control plane/C15 | Overbroad CI/operator credential or branch bypass changes policies/resources, disables controls. | ATT&CK T1078.004/T1098; T1562.008 | 2 | 4 | High (8) | SR-36/37/40/42 |
| T-31 | T/R/D | Separate archive R19/R20; demo one account | Workload/admin compromise tampers with audit, backup or destroys evidence with teardown. | ATT&CK T1562.008; T1485 Data Destruction | 2 | 4 | High (8) | SR-38/39/41/42 |
| T-32 | I/T | C07/C08/C14 restore, deletion | Expired data resurrects in snapshots/indexes, restore misroutes ownership or untrusted copy tampers. | LINDDUN disclosure/non-compliance; STRIDE I/T | 2 | 4 | High (8) | SR-27/39/41 |
| T-33 | I | C15 repo/showcase | Public history, artefact or static demo leaks identity/config/credentials or private material. | ATT&CK T1552; LINDDUN disclosure | 2 | 4 | High (8) | SR-26/37/46 |
| T-34 | I/T/D | P7 A6/A7/D5, user trust | Answer is falsely trusted as verified operational guidance, or repeated exploitation persists after alerts. | LLM09; ASI09/10 (bounded actor, no autonomous agent) | 3 | 3 | Critical (9) | SR-30/32/33/44 |
| T-35 | I/R | D0/D5/P1/P2, personal-data flows | Identifiers, account activity or membership can be linked, inferred, over-retained or exposed without notice. | LINDDUN linking/identifying/non-repudiation/detecting/disclosure/unawareness/non-compliance | 2 | 3 | High (6) | SR-26/38/39/46 |
| T-36 | D/T | C01/C07/C09/C15 demo | Reduced replicas/single AZ, teardown timing or bad configuration weakens availability/audit parity. | STRIDE D/T; API4/8 | 2 | 3 | High (6) | SR-15/39/41/42/43 |
| T-37 | I/E | E6In/E6Out/E6Context/E6Embed/E6Model | Cloud identity/endpoint credential or model integration leak enables unauthorised calls, use or theft of data. | LLM02/03/10; ASI03/04; ATLAS AML.T0040 AI Model Inference API Access | 2 | 4 | High (8) | SR-31/33/35/45 |

### STRIDE per DFD element and flow

Each entry names the applicable STRIDE dimensions through threat IDs (e.g. S/E→T-01). All six dimensions considered per element and each catalogue flow; dimensions without an entry are not material independently of the linked threat at that element (e.g. no authority conferred by a public page, no state written by a reply). Grouped element aliases have identical ownership/control path; every labelled flow below is separately accounted for. Threat IDs carry the assessment/rating and linked treatments above. E6 variants are one provider, not different vendors. Privacy columns below are a separate LINDDUN assessment.

| Element ID | Responsibility and boundary | Relevant STRIDE threats |
| --- | --- | --- |
| E1 | Public caller | T/I T-05; D T-06; I T-33 |
| E2 | Analyst/untrusted human caller | S/E T-01; I/E T-02; T/I T-05; D T-06; I/R T-35 |
| E3 | Customer admin | S/E T-01; E/T T-13; I/R T-35 |
| E4 | Platform admin | S/E T-01; E/T T-13; T/E T-30; I/R T-35 |
| E5 | Partner client (gated) | S/E T-14; D T-06; I/E T-02 |
| E6/E6In/E6Context/E6Out/E6Model/E6Embed | Bedrock model, guards, embeddings; each provider crossing checked separately | T/E T-17; T/I T-20; I/E T-22; D T-23; T/I T-24; T/E T-25; I/E T-37 |
| P0 | System context | S/E T-01; I/E T-02; D T-06; I/S T-07; T/E T-09; I/T/E T-10; I/R T-35 |
| P1 | Public/customer web | S/E T-01; I/E T-02; T/I T-05; D T-06; I T-12; I/R T-35 |
| P2 | Staff/customer admin portal | S/E T-01; T/I T-05; E/T T-13; T/E T-30; I/R T-35 |
| P3/D0 | Keycloak/current membership, restricted identity/registry | S/E T-01; I/S T-07; S/T/E T-11; E/T T-13; I/R T-35 |
| P4/P4R/H | Verification and shared routing, scoped handler alias | I/E T-02; T/R T-03; T/I T-05; D T-06; S/T/E T-11; I T-12; E/T T-13; R/I T-26 |
| PS | Sentinel independent handler | I/E T-02; T/R T-03; S/T/E T-11; I T-12; E/I T-27; I/E T-29 |
| PN | Northstar independent handler | I/E T-02; T/R T-03; S/T/E T-11; I T-12; E/I T-27; I/E T-29 |
| P5 | Partner gateway | I/E T-02; D T-06; S/E T-14 |
| P6/P6S/P6N | Private intake each customer | T/E T-04; D T-06; T/E/D T-15; I/E T-02 |
| P8 | Customer-specific Lambda validation | T/E T-04; T/E/D T-15; E/I T-27; I/E T-29 |
| P9 | Customer-scoped approved ingestion | I/T T-16; I T-21; I/E T-22; T/E T-25; R/I T-26 |
| P7 | Chat orchestration | I/T/E T-10; T/E T-17; I/E T-18; E/I/T T-19; T/I T-20; I T-21; I/E T-22; D T-23; T/I T-24; T/E T-25; R/I T-26; I/T/D T-34; I/E T-37 |
| A1 (P7.1) | Verification and bounds | S/E T-01; S/T/E T-11; I/E T-18; D T-23 |
| A2 (P7.2) | Prompt guard | T/E T-17; I T-21; T/I T-24; I/E T-37 |
| A3 (P7.3) | Customer-specific retrieval | I/T T-16; I/E T-18; I/E T-22; I/E T-29 |
| A4 (P7.4) | Tool reauthorisation | S/T/E T-11; E/I/T T-19; D T-23 |
| A5 (P7.5) | Context minimisation and regional call | T/E T-17; I T-21; I/E T-22; D T-23; T/I T-24; T/E T-25 |
| A6 (P7.6) | Output guard/citations/inert response | T/I T-20; T/I T-24; R/I T-26; I/T/D T-34 |
| A7 (P7.7) | Refusal | I T-12; T/I T-24; R/I T-26; I/T/D T-34 |
| D1 | Sentinel RDS | I/E T-02; T/R T-03; I/S T-07; I T-12; I/T T-32 |
| D2 | Sentinel private S3 | I/E T-02; T/E T-04; I/S T-07; I T-12; I/T T-32 |
| D3 | Northstar RDS | I/E T-02; T/R T-03; I/S T-07; I T-12; I/T T-32 |
| D4 | Northstar private S3 | I/E T-02; T/E T-04; I/S T-07; I T-12; I/T T-32 |
| D5 | Restricted audit | R/T/D T-08; R/I T-26; T/R/D T-31; I/R T-35 |
| D6S | Sentinel SQS/DLQ | T/E/D T-15; I/S T-07; D T-06 |
| D6N | Northstar SQS/DLQ | T/E/D T-15; I/S T-07; D T-06 |
| Q | One owning queue alias of D6S/D6N | T/E/D T-15; I/S T-07; D T-06 |
| D7 | Sentinel index | I/T T-16; I/E T-18; I/T T-32 |
| D8 | Northstar index | I/T T-16; I/E T-18; I/T T-32 |
| D78 | One owning index alias | I/T T-16; I/E T-18; I/T T-32 |
| D9 | Transient RAM context | I T-21; I T-12; R/I T-26 |

The following row-level crosswalk includes all 88 catalogue flows, including internal flows for completeness. For bidirectional flows the hypotheses cover requests and results and remain applicable to both directions. Each row has an explicit data classification copied from the catalogue. For LINDDUN, L=linking, I=identifying, N=non-repudiation, D=detecting, Di=disclosure, U=unawareness, Nc=non-compliance. Privacy applicability is conservative: confidential source records, personal identifiers, simulated user activity and untrusted model context are treated as potentially personal. P1 = identifier/membership link; P2 = customer evidence/author/record association; P3 = user request/model context; P4 = audit/accountability; P5 = infrastructure event/identity; P0 = no personal payload intended, test absence (anonymous public metadata remains P5 if logged). Full LINDDUN risk/treatment table follows.

| Flow | Source/target | Class | Data / trust check context | STRIDE threats | Privacy |
| --- | --- | --- | --- | --- | --- |
| C01 | E1 ↔ P0 | P | Public page request/result | T/I T-05; D T-06; I T-33 | P0 |
| C02 | E2 → P0 | R | Authentication; evidence, findings, report, upload and question | S/E T-01; I/E T-02; T/I T-05 | P1/P2/P3 |
| C03 | E3 → P0 | R | Authentication and own-customer membership operation | S/E T-01; E/T T-13 | P1 |
| C04 | E4 → P0 | R | Authentication and permitted platform support/routing | S/E T-01; E/T T-13; T/E T-30 | P1 |
| C05 | E5 → P0 | R | Scoped credential and allowed report request | S/E T-14; I/E T-02 | P1/P2 |
| C06 | P0 → E2 | C | Authorised workspace, reports, source-linked answer or safe denial | I/E T-02; T/I T-05; I T-12; T/I T-20 | P2/P3 |
| C07 | P0 → E3 | R | Permitted membership metadata or safe denial | E/T T-13; I/R T-35 | P1 |
| C08 | P0 → E4 | R | Permitted operational metadata or denial | E/T T-13; I/R T-35 | P1 |
| C09 | P0 → E5 | C | Allowlisted report fields or denial | S/E T-14; I T-12 | P2 |
| C10 | P0 → E6 | R | Minimised guarded prompt/context or embedding text; later only | I T-21; I/E T-22; T/I T-24; I/E T-37 | P3 |
| C11 | E6 → P0 | R | Untrusted answer, guard result or embedding; later only | T/I T-20; I/E T-22; T/I T-24; I/E T-37 | P3 |
| F01 | E1 ↔ P1 | P | Public page request/result | T/I T-05; D T-06; I T-33 | P0 |
| F02 | E2 ↔ P1 | R | Login; customer request/result | S/E T-01; I/E T-02; T/I T-05 | P1/P2 |
| F03 | E2 ↔ P2 | R | Staff login and support result | S/E T-01; E/T T-13; T/I T-05 | P1 |
| F04 | P1 ↔ P3 | R | Validate session/MFA | S/E T-01; S/T/E T-11 | P1 |
| F05 | P2 ↔ P3 | R | Validate staff session/MFA | S/E T-01; E/T T-13 | P1 |
| F06 | P3 ↔ D0 | R | Identity, membership, route lookup/current state | S/E T-01; E/T T-13; I/R T-35 | P1 |
| F07 | P3 → P4 | R | Verified identity and current permission | S/T/E T-11; I/E T-02 | P1 |
| F08 | P1 ↔ P4 | C | Requested authorised operation/result | I/E T-02; T/R T-03; T/I T-05; I T-12 | P2 |
| F09 | P2 ↔ P4 | R | Permitted staff operation/result | E/T T-13; S/T/E T-11 | P1 |
| F10 | E5 ↔ P5 | R | Scoped credential, report request/result | S/E T-14; I/E T-02 | P1/P2 |
| F11 | P5 → P4 | R | Verified partner grant and authorised operation | S/E T-14; S/T/E T-11 | P1 |
| F12 | P4 ↔ PS | R | Integrity-protected Sentinel assertion, request/result | S/T/E T-11; I/E T-02; E/I T-27 | P1/P2 |
| F13 | P4 ↔ PN | R | Integrity-protected Northstar assertion, request/result | S/T/E T-11; I/E T-02; E/I T-27 | P1/P2 |
| F14 | PS ↔ D1 | C | Authorised Sentinel records/revisions/query/result | I/E T-02; T/R T-03; I/S T-07; I T-12 | P2 |
| F15 | PN ↔ D3 | C | Authorised Northstar records/revisions/query/result | I/E T-02; T/R T-03; I/S T-07; I T-12 | P2 |
| F16 | PS ↔ D2 | C | Authorised Sentinel file access | I/E T-02; I/S T-07; I T-12 | P2 |
| F17 | PN ↔ D4 | C | Authorised Northstar file access | I/E T-02; I/S T-07; I T-12 | P2 |
| F18 | PS ↔ P6S | C | Sentinel pending job/status | T/E T-04; T/E/D T-15; I/E T-02 | P2 |
| F19 | PN ↔ P6N | C | Northstar pending job/status | T/E T-04; T/E/D T-15; I/E T-02 | P2 |
| F20 | P6S ↔ D2 | C | Pending bytes / validated source | T/E T-04; T/E/D T-15; I/S T-07 | P2 |
| F21 | P6N ↔ D4 | C | Pending bytes / validated source | T/E T-04; T/E/D T-15; I/S T-07 | P2 |
| F22 | P4 ↔ P7 | R | Permitted question, verified caller scope or safe result | T/E T-17; I/E T-18; I T-21; D T-23; T/I T-24 | P1/P3 |
| F23 | P7 ↔ PS | R | Sentinel reauthorised read-only retrieval/result; source revision ingestion under separately scoped writer role (later) | I/T T-16; I/E T-18; E/I/T T-19; I/E T-29 | P2/P3 |
| F24 | P7 ↔ PN | R | Northstar reauthorised read-only retrieval/result; source revision ingestion under separately scoped writer role (later) | I/T T-16; I/E T-18; E/I/T T-19; I/E T-29 | P2/P3 |
| F25 | P7 ↔ D9 | R | Transient scoped request context; no persistent conversation | I T-21; R/I T-26 | P3 |
| F26 | P7 ↔ E6 | R | In-region guarded prompt, answer and embedding request/result | I T-21; I/E T-22; T/I T-24; I/E T-37 | P3 |
| F27 | P4 → D5 | R | Minimised actor/customer/action/result JSON | R/T/D T-08; R/I T-26; T/R/D T-31; I/R T-35 | P4 |
| F28 | P7 → D5 | R | Minimised AI outcome/denial JSON | R/T/D T-08; R/I T-26; T/R/D T-31; I/R T-35 | P4 |
| F29 | P6S → D5 | R | Sentinel validation result metadata | R/T/D T-08; R/I T-26; T/R/D T-31 | P4 |
| F30 | P6N → D5 | R | Northstar validation result metadata | R/T/D T-08; R/I T-26; T/R/D T-31 | P4 |
| A01 | P4 → A1 | R | Question, verified session and caller scope | S/E T-01; S/T/E T-11; T/E T-17; D T-23 | P1/P3 |
| A02 | A1 → A2 | R | Allowed bounded question; verified context | T/E T-17; I T-21; D T-23 | P1/P3 |
| A03 | A1 → A7 | I | Invalid, revoked or over-limit request | I T-12; D T-23; R/I T-26 | P0 |
| A04 | A2 ↔ E6In | R | Minimised input guard request and result | T/E T-17; I T-21; I/E T-22; T/I T-24 | P3 |
| A05 | A2 → A3 | R | Approved input; untrusted text remains data | T/E T-17; I/E T-18; T/I T-24 | P3 |
| A06 | A2 → A7 | I | Guard error, block or unsupported input | I T-12; T/I T-24; R/I T-26 | P0 |
| A07 | A3 ↔ D78 | C | Server-derived customer filter, allowed source revisions and query vector; results | I/T T-16; I/E T-18; I/E T-29 | P2/P3 |
| A08 | A3 → A4 | C | Allowed excerpts with provenance; no model-supplied filter | I/T T-16; I/E T-18; I T-21 | P2/P3 |
| A09 | A4 ↔ PS | R | Reauthorised caller action, resource ID, read-only result | S/T/E T-11; E/I/T T-19; I/E T-29 | P1/P2/P3 |
| A10 | A4 → A7 | I | Unapproved tool, source or wrong customer | I T-12; E/I/T T-19; R/I T-26 | P0 |
| A11 | A4 → A5 | C | Bounded, authorised excerpt and tool result | E/I/T T-19; I T-21; T/E T-17 | P2/P3 |
| A12 | A5 ↔ D9 | R | Transient scoped request data; discard on request end | I T-21; R/I T-26 | P3 |
| A13 | A5 → E6Model | R | Guarded, minimised prompt/context, direct regional model | T/E T-17; I T-21; I/E T-22; T/I T-24; I/E T-37 | P3 |
| A14 | E6Model → A6 | R | Untrusted candidate answer | T/I T-20; T/I T-24; I/T/D T-34 | P3 |
| A15 | A6 ↔ E6Out | R | Output guard request and result | T/I T-20; I/E T-22; T/I T-24; I/E T-37 | P3 |
| A16 | A6 → A7 | I | Blocked/unfounded answer, bad citation or dependency error | I T-12; T/I T-20; T/I T-24 | P0 |
| A17 | A6 → P4R | C | Validated source-linked inert answer | I/E T-02; I T-12; T/I T-20; I/T/D T-34 | P2/P3 |
| A18 | A7 → P4R | I | Generic refusal/insufficient evidence | I T-12; T/I T-24; R/I T-26 | P0 |
| A19 | A6 → D5 | R | Metadata only: outcome, correlation, model/guard versions | R/T/D T-08; R/I T-26; T/R/D T-31 | P4 |
| A20 | A7 → D5 | R | Metadata-only denial/guard/limit reason | R/T/D T-08; R/I T-26; T/R/D T-31 | P4 |
| A21 | A3 ↔ E6Embed | R | Guarded bounded query embedding in London and returned vector | I/E T-18; I T-21; I/E T-22; I/E T-37 | P3 |
| A22 | A5 ↔ E6Context | R | Re-guard authorised combined prompt/context before model, fail closed | T/E T-17; I T-21; I/E T-22; T/I T-24; I/E T-37 | P3 |
| U01 | P4 → D2 | C | Owner-scoped bytes, private pending state | I/E T-02; T/E T-04; I/S T-07 | P2 |
| U02 | P4 → D1 | C | Owner/source revision pending metadata | I/E T-02; T/R T-03; T/E/D T-15 | P2 |
| U03 | P4 → Q | R | Customer job ID, source ref, integrity metadata; no file body | T/E/D T-15; I/E T-02 | P2 |
| U04 | Q → P8 | R | Idempotent job delivery and bounded retry | T/E/D T-15; D T-06 | P2 |
| U05 | P8 ↔ D2 | C | Read pending; validated promotion or reject | T/E T-04; T/E/D T-15; I/S T-07 | P2 |
| U06 | P8 → D1 | C | Owner-validated available/rejected status | T/R T-03; T/E/D T-15; I/E T-02 | P2 |
| U07 | P8 → Q | I | Failed job reference / DLQ status | T/E/D T-15; D T-06; R/T/D T-08 | P2 |
| U08 | P8 → D5 | R | Validation outcome metadata | R/T/D T-08; R/I T-26; T/R/D T-31 | P4 |
| U09 | P8 → P9 | C | Available approved source ref, later ingestion | I/T T-16; T/E/D T-15; I/E T-02 | P2 |
| U10 | P9 ↔ D2 | C | Recheck owning source/revision, validated bytes only | I/T T-16; I/E T-02; I/S T-07 | P2 |
| U11 | P9 ↔ E6 | R | Minimised source chunks, regional embedding result | I/T T-16; I T-21; I/E T-22; I/E T-37 | P2/P3 |
| U12 | P9 → D78 | C | Source revision, owner key, vector and expiry link | I/T T-16; I/E T-18; I/T T-32 | P2 |
| U13 | P9 → D5 | R | Ingestion metadata, deletion and rejection outcome | R/T/D T-08; R/I T-26; T/R/D T-31; I/R T-35 | P4 |
| B01 | E2 ↔ P1 | R | Sign-in + evidence/report requests and response | S/E T-01; I/E T-02; T/I T-05 | P1/P2 |
| B02 | P1 ↔ P3 | R | OIDC and completed MFA / session state | S/E T-01; S/T/E T-11 | P1 |
| B03 | P3 ↔ D0 | R | Current membership, revocation and route lookup | S/E T-01; E/T T-13; I/R T-35 | P1 |
| B04 | P3 → P4 | R | Verified identity/customer/roles; never prompt/UI value | S/T/E T-11; I/E T-02 | P1 |
| B05 | P1 → P4 | C | Review source, save finding and report request/result | I/E T-02; T/R T-03; T/I T-05 | P2 |
| B06 | E5 ↔ P5 | R | Scoped partner credential/report ID and result | S/E T-14; I/E T-02 | P1/P2 |
| B07 | P5 → P4 | R | Verified partner scope and report read only | S/E T-14; S/T/E T-11 | P1 |
| B08 | P4 → H | R | Integrity-protected scoped assertion, one customer | S/T/E T-11; I/E T-02; E/I T-27 | P1/P2 |
| B09 | H ↔ D1 | C | Scoped records/revision read/write; optimistic conflict checks | I/E T-02; T/R T-03; I/S T-07; I T-12 | P2 |
| B10 | H ↔ D2 | C | Authorised source bytes | I/E T-02; I/S T-07; I T-12 | P2 |
| B11 | H → P4 | C | Result with exact source links or generic refusal | I/E T-02; T/R T-03; I T-12 | P2 |
| B12 | P4 → D5 | R | Authentication/denial/sensitive write audit before success | R/T/D T-08; R/I T-26; T/R/D T-31; I/R T-35 | P4 |

### Cloud/container platform and runtime crossings

Runtime DFD edges R01–R25 are separate from logical flow IDs. The runtime has a registry image dependency and private endpoint links. Use the same reviewed artefact and enforce account, network and workload-identity controls in production and demo. Cloud techniques below refer to defensive ATT&CK mapping; no exploit commands or operational test executed.

| Runtime flow | Source → target | STRIDE threats | Privacy where applicable |
| --- | --- | --- | --- |
| R01 | USER → ALB | S/E T-01; T/I T-05; D T-06; I/S T-07 | P1/P2 |
| R02 | ALB → APP | T/I T-05; D T-06; I/S T-07; I/E T-29 | P1/P2 |
| R03 | APP → KC | S/E T-01; S/T/E T-11; I/S T-07 | P1/P2 |
| R04 | KC → REG | S/E T-01; I/S T-07; E/T T-13; I/R T-35 | P1/P2 |
| R05 | APP → REG | S/T/E T-11; E/T T-13; I/S T-07 | P1/P2 |
| R06 | APP → HS | I/E T-02; S/T/E T-11; E/I T-27; I/E T-29 | P1/P2 |
| R07 | APP → HN | I/E T-02; S/T/E T-11; E/I T-27; I/E T-29 | P1/P2 |
| R08 | HS → SDB | I/E T-02; T/R T-03; I/S T-07; I/E T-29 | P1/P2 |
| R09 | HN → NDB | I/E T-02; T/R T-03; I/S T-07; I/E T-29 | P1/P2 |
| R10 | K → APP | T/E T-09; E/I T-27; E/T T-28; T/E T-30 | P5 |
| R11 | K → EG | E/I T-27; I/E T-29; T/E T-30 | P5 |
| R12 | HS → EP | I/S T-07; E/I T-27; I/E T-29 | P1/P2 |
| R13 | HN → EP | I/S T-07; E/I T-27; I/E T-29 | P1/P2 |
| R14 | EP → S3 | I/E T-02; I/S T-07; I/E T-29 | P1/P2 |
| R15 | EP → ASYNC | T/E/D T-15; E/I T-27; I/E T-29 | P1/P2 |
| R16 | ASYNC → S3 | T/E T-04; T/E/D T-15; I/S T-07 | P1/P2 |
| R17 | EP → KEY | I/S T-07; E/I T-27; I/E T-29 | P5 |
| R18 | K → REGISTRY | T/E T-09; E/T T-28; T/E T-30 | P5 |
| R19 | APP → LOG | R/T/D T-08; R/I T-26; T/R/D T-31 | P5 |
| R20 | LOG → ARCH | R/T/D T-08; T/R/D T-31; I/R T-35 | P5 |
| R21 | APP → CHAT | T/E T-17; I/E T-18; D T-23; T/I T-24 | P3 |
| R22 | CHAT → HS | I/E T-18; E/I/T T-19; E/I T-27; I/E T-29 | P3 |
| R23 | CHAT → HN | I/E T-18; E/I/T T-19; E/I T-27; I/E T-29 | P3 |
| R24 | CHAT → EP | I/E T-22; E/I T-27; I/E T-29; I/E T-37 | P3 |
| R25 | EP → BED | I/E T-22; I/E T-29; I/E T-37 | P3 |

| Runtime elements / boundary | Threat IDs and technique | Required proof |
| --- | --- | --- |
| ALB/WAF/ACM, public subnet | T-01/05/06/29; API2/4/8 | No unsecured ingress or public private services; TLS/rate/config verification. |
| EKS API, EC2 nodes, EKS service accounts, scoped pods HS/HN, Keycloak and chat pods | T-27/28/30; T1609/T1610/T1611/T1078.004 | Private API, restricted RBAC/pod identity, node metadata isolation, admission and runtime policy; no cross-customer workload access. |
| Isolated RDS, registry metadata DB, S3, SQS Lambda | T-02/07/15/29/32; T1530 | Private endpoints, distinct credentials and stores, deny other-customer data paths and restore/queue boundaries. |
| Private endpoints, controlled management, KMS/Secrets Manager | T-07/27/29/30; T1552/T1078.004 | Approved path and exact role/endpoint policies; secret rotation, no broad credentials or uncontrolled outbound egress. |
| ECR, CI and Terraform state | T-09/28/30/33; T1195/T1610 | Protected main, signed image verification, review and CI gates; encrypted access-controlled state; no long-lived/personal production credentials. |
| CloudWatch/CloudTrail, archive accounts and backup | T-08/26/31/32; T1562.008/T1485 | Minimised protected events, independent production archive, restore and demo retention proof. |
| Bedrock regional managed service, Classic guards and embedding/model API | T-22/24/25/37; LLM02/03/10, ASI03/04, ATLAS AML.T0040 AI Model Inference API Access | Approved direct regional resource/config, no cross-region or fallback, bounded workload roles and guard/model gates. |

### LINDDUN privacy assessment

Apply the following profile to every flow carrying its code above; combined profiles mean all referenced scenarios apply. P0 must be checked for absence of private data. No claim of statutory compliance or real-person processing is made. Privacy scope and real data processing remain excluded until approved.

| Privacy profile | LINDDUN threat types and scenario | Rating threat(s) | Control and evidence |
| --- | --- | --- | --- |
| P0 Public/denial | D, Di — different messages, timing, sizes or caches reveal existence; public page includes hidden identifiers. | T-12/33/35 | SR-26/46; compare allowed/denied fixtures for non-disclosure; inspect static assets/logs. |
| P1 Identity or membership | L, I, D, Di — connect pseudonymous IDs to user/customer, enumerate membership, obtain account details; N — over-recorded identity/activity; U/Nc — policy or expiry unclear. | T-01/13/35 | SR-02/04/26/38/39; scoped opaque identifiers, generic errors, role/expiry checks, required event purpose and retention; check deleted identities and restricted audit. |
| P2 Evidence, source or report | L, I, D, Di — correlate author/location/source and infer record presence across customers, reports or aggregates; N — provenance reveals more than required; U/Nc — reuse/expiry not communicated or derivative survives. | T-02/03/12/32/35 | SR-05/23/26/27/41; per-customer ownership and derivative expiry; compare redaction, aggregation, error and restore fixtures. |
| P3 AI prompt/context and reply | L, I, D, Di — ask for links, infer membership/hidden sources from answer/refusal, leak prompt/token/embedding/source; N — stored transcript identifies behaviour; U/Nc — unauthorised processing or cross-region. | T-10/18/21/22/26/35 | SR-26/28–32/39; minimisation, verified scope, no session memory/transcript, provider proof and source deletion eval; use paired synthetic markers. |
| P4 Audit | L, I, N, D, Di — correlate actor/customer/time, misuse evidence or disclose event content; U/Nc — log contents or retention not understood; balance accountability with minimisation. | T-08/26/31/35 | SR-13/26/38/39; scoped audit reader, minimised pseudonymous refs/no payload, finite retention, alert and tamper test. |
| P5 Operations/log metadata | L, I, N, D, Di — operator or workload identity/activity reconstructed from wide-access logs; U/Nc — unclear purpose/expiry. | T-07/30/31/33/35 | SR-12/26/37–39/46; privileged review, minimised diagnostic events, documented purposes/access/lifecycle and public artefact inspection. |

### AI component threat coverage: OWASP LLM Top 10, Agentic Top 10 and MITRE ATLAS

LLM01–10 (2025) and ASI01–10 (2026) are applied to the bounded assistant, not a fictional autonomous agent. ATLAS technique names are used where appropriate; no training/fine-tuning, model theft or agent-to-agent feature is assumed. The evaluation suite is intended to falsify security claims, not rely on the model's willingness to refuse.

| AI component/flow | LLM risk IDs | Agentic risk IDs | MITRE ATLAS technique / relevance | Threat and required treatment |
| --- | --- | --- | --- | --- |
| Chat UI, P7.1, A01–03 | 01,02,06,10 | 01,03,09 | LLM Prompt Injection; AI Model Inference API Access | T-01/17/18/23; authenticated identity/authorisation, bounded requests, clear model status. |
| Input guard A2, A04–06 | 01,02,04 | 01,06 | LLM Prompt Injection | T-17/24; independently check, fail closed, do not treat passed guard as permission. |
| Retriever A3, D7/D8, A07/A08/A21 | 02,04,08 | 03,06 | LLM Prompt Injection; AML.T0066 Retrieval Content Crafting | T-16/18; isolate, mandatory server filter/ACL/version expiry, test marker leakage. |
| Tools A4, A09–11 | 01,02,06 | 02,03,05 | AML.T0053 AI Agent Tool Invocation | T-19; fixed allowlist/typed read-only call, target reauthorises real caller; no code or network action. |
| Context A5/D9, A12/A22 | 01,02,07,10 | 01,06,08 | LLM Prompt Injection | T-17/21/23; no secrets, guard combined context, bounded transient memory/timeout. |
| Bedrock runtime and model A13/A14 | 02,03,07,09,10 | 04,08,09 | AI Model Inference API Access; AI Supply Chain Compromise | T-22/23/25/37; direct regional allowlist, provider proof, config/change review, bounded usage. |
| Guard/output A6, A15–17 | 02,05,09 | 05,09,10 | LLM Prompt Injection / unsafe generated content | T-20/24/34; deterministic validation and inert rendering; grounded or refuse, human decides. |
| Refusal, audit, transient context A7/A18–20 | 02,07,10 | 08,09,10 | AI Model Inference API Access (misuse signals) | T-21/26/34; no raw content, kill switch, evidence and privacy-safe event. |
| Ingestion P9 and U09–13 | 01,03,04,08 | 04,06 | AML.T0066 Retrieval Content Crafting; AML.T0051 LLM Prompt Injection | T-16/25; no training; source revision approval, provenance, deletion, poisoned-doc eval. |
| Build/model/tool supply chain C15 | 03,04,06 | 03,04,05,08,10 | AI Supply Chain Compromise | T-09/25; reviewed dependencies/model/config, no agent production credentials, eval and kill switch. |

ASI07 (insecure inter-agent communication) is not applicable because no agent delegation or agent-to-agent protocol exists; prohibit it by default and revisit on change. ASI08 cascading failures applies as bounded dependency/timeout failure, not a multi-agent cascade. ASI10 rogue agents is limited to unexpected behaviour from this constrained assistant; there is no autonomous agent loop. System prompt leakage (LLM07) is assumed possible, not a security boundary. LLM03 supply-chain changes, LLM04 poisoning, LLM08 vector weaknesses and LLM09 misinformation are separate from direct prompt injection. N/A decisions require Chief's review; no risk accepted by this document.

### Three highest-priority attack trees

These are defensive causal trees, not instructions to execute attacks. OR means any child can produce its parent; AND means all conditions are needed. Ranked by the approved worst-day impact and pre-treatment rating, not a statistical forecast.

1. Cross-customer disclosure (T-02/T-11/T-12/T-18/T-19, Critical).
   - OR: shared app routes to wrong owner (untrusted customer/role OR stale membership OR bad internal assertion).
   - OR: owning service accepts wrong object (AND wrong ID accepted AND layer does not independently verify scope).
   - OR: AI path exposes other customer (AND wrong retrieval/tool authority AND unchecked or untrusted answer reaches caller).
   - OR: shared output surface leaks existence, count, source link, cache or restored records.
   - Break paths: SR-05/25/26/29/41; ST-05/25/26/29/41; detection DU-01/06 and IR-01/03.
2. Identity/platform privilege compromise enables customer crossover (T-01/T-13/T-27/T-30, Critical).
   - OR: account/recovery/role abuse (AND ability to acquire a session AND insufficient factor/current-state verification).
   - OR: app/operator/CI service grants excessively broad access (AND stolen/overbroad authority AND no independent customer IAM/network boundary).
   - OR: compromised runtime boundary (AND unsafe pod or artifact AND reachable shared credentials/privileged API).
   - Break paths: SR-01–04/25/34–37/40/42; ST-01–04/25/34–37/40/42; DU-02/05 and IR-02.
3. Poisoned or manipulated AI response undermines safety and provenance (T-10/T-16/T-17/T-24/T-34, Critical).
   - OR: untrusted user question changes intended task (AND missing checks OR ineffective guard plus no deterministic restriction).
   - OR: contaminated document survives ingestion and retrieval (AND source accepted AND provenance/revision validation fails).
   - OR: model, tool or provider output is trusted as safe (AND output not independently checked AND user treats it as operational evidence).
   - Break paths: SR-27–33/44/45; ST-27–33/44/45; DU-03/04/06 and IR-03/04. No reliance on refusal by model.

## 3. Feature abuse cases

MC-01–03 in the canonical requirements remain unchanged. The new AB series covers all FR-01–23 and related boundaries. Each case is defensive, uses fictional fixtures only, and links to a concrete verification path rather than assuming a working control.

| Abuse ID | Feature/story | Abuse case | Threat/control/test |
| --- | --- | --- | --- |
| AB-01 | FR-01 / KAN-30 | As an attacker, I want to reuse an incomplete or stolen session so that I can enter a protected workspace. | T-01; SR-01–04; ST-01–04 |
| AB-02 | FR-02 / KAN-31 | As an attacker, I want to change a workspace/customer identifier so that I can view someone else’s records. | T-02/12; SR-05/25/26; ST-05/25/26 |
| AB-03 | FR-03 / KAN-32 | As an attacker, I want to infer hidden observations through filtered results or counts so that I learn about another customer. | T-12; SR-26; ST-26 |
| AB-04 | FR-04 / KAN-33 | As an attacker, I want to forge the author or source of a finding so that a false conclusion appears credible. | T-03; SR-23; ST-23 |
| AB-05 | FR-05 / KAN-34 | As an attacker, I want to attach another customer’s source to a report so that private evidence is exposed. | T-02/03; SR-05/23; ST-05/23 |
| AB-06 | FR-06 / KAN-35 | As an attacker, I want a malformed document to bypass intake checks so that it is processed with excessive privileges. | T-04/15; SR-09/43; ST-09/43 |
| AB-07 | FR-07 / KAN-36 | As an attacker, I want to invite an account with an unauthorised role so that it gains privileged membership. | T-01/13; SR-02/05/40; ST-02/05/40 |
| AB-08 | FR-08 / KAN-37 | As an attacker, I want platform support to grant access to evidence so that I can read customer files without an analyst entitlement. | T-13; SR-05/25/40; ST-05/25/40 |
| AB-09 | FR-09 / KAN-38 (gated) | As an attacker, I want to replay a partner credential against a different report so that I retrieve unapproved data. | T-14; SR-03–05/25; ST-03–05/25 |
| AB-10 | FR-10 / KAN-39 (later) | As an attacker, I want the model to follow instructions in my question or a document so that it retrieves restricted material. | T-17/18/19; SR-28/29/32; ST-28/29/32 |
| AB-11 | FR-11 / KAN-40 | As an attacker, I want to submit a different role or owner from the browser so that application permissions are expanded. | T-02/11/13; SR-05/25; ST-05/25 |
| AB-12 | FR-12 / KAN-41 | As an attacker, I want to tamper with the internal routing assertion so that Sentinel traffic reaches Northstar. | T-11/13; SR-25; ST-25 |
| AB-13 | FR-13 / KAN-42 | As an attacker, I want to misuse recovery or invitation handling so that I defeat MFA or create an active account. | T-01; SR-02/40; ST-02/40 |
| AB-14 | FR-14 / KAN-43 | As an attacker, I want an old session to keep accessing data after removal so that I bypass revocation. | T-01/02; SR-04/25; ST-04/25 |
| AB-15 | FR-15 / KAN-44 | As an attacker, I want to remove the final active customer administrator so that legitimate recovery is blocked. | T-13; SR-02/05; ST-02/05 |
| AB-16 | FR-16 / KAN-45 | As an attacker, I want to replace prior report revisions so that a previous conclusion is hidden. | T-03; SR-13/23; ST-13/23 |
| AB-17 | FR-17 / KAN-46 | As an attacker, I want a stale update to silently overwrite a newer finding/report so that evidence provenance is lost. | T-03; SR-23; ST-23 |
| AB-18 | FR-18 / KAN-47 | As an attacker, I want to read pending or wrong-owner file previews so that unvalidated or private content is released. | T-02/04/15; SR-06/09/43; ST-06/09/43 |
| AB-19 | FR-19 / KAN-48 | As an attacker, I want a deleted source to survive in a backup or vector index so that I can retrieve expired evidence. | T-16/32; SR-27/39/41; ST-27/39/41 |
| AB-20 | FR-20 / KAN-49 (later) | As an attacker, I want to pass an invented citation or active model response so that a user treats it as verified evidence. | T-20/34; SR-30/32; ST-30/32 |
| AB-21 | FR-21 / KAN-50 (gated) | As an attacker, I want to enumerate partner operations, fields or customers so that I exceed the approved integration contract. | T-14/12; SR-05/15/26; ST-05/15/26 |
| AB-22 | FR-22 / KAN-51 | As an attacker, I want an unavailable dependency to force a fail-open route or lose audit so that access bypasses checks. | T-08/24/36; SR-14/28/38/42; ST-14/28/38/42 |
| AB-23 | FR-23 / KAN-52 | As an attacker, I want public static materials to include hidden customer or configuration data so that it is exposed without login. | T-33; SR-26/46; ST-26/46 |

## 4. Security requirements and acceptance

Existing SR-01–24 and SNFR-01–06 remain canonical in [03-requirements](../03-requirements.md). All existing SRs treated as Must for their applicable feature; conditional AI and partner requirements become Must before those capabilities can be enabled and do not authorise building them. New SR-25 onward are proposed additions, not silently applied to canonical requirements or Jira. Prevent, detect and respond layers are identified; each has a corresponding ST test in Section 7. Expected results are acceptance criteria, **not observed results**. New identifiers are appended after SR/ST-24 and linked back to threats and actual components/stories. Standards mappings are verification references, not achieved compliance.

### Existing requirements — applicable acceptance coverage (no renumbering)

The canonical requirement wording and its detailed acceptance criteria remain authoritative; this execution index combines the existing ST identifiers with the v2 surfaces to test. No test status is marked met.

| SR / ST | Layer | Threat | Component/story | Standard | Minimum expected acceptance | Method |
| --- | --- | --- | --- | --- | --- | --- |
| SR-01 / ST-01 | Prevent | T-01 | C04/FR-01/13; KAN-16 | ASVS V6 | For analyst, customer admin, platform admin and operator humans, complete MFA succeeds, incomplete MFA denied; recovery/enrolment cannot bypass factor. | Configuration + automated |
| SR-02 / ST-02 | Prevent | T-01/13 | C04/FR-07/13/15; KAN-16/17 | ASVS V6/V7 | Sensitive role/routing/recovery changes require verified recent factor; wrong role denied, final-admin protected; capture allowed and denied fixtures. | Automated + configuration |
| SR-03 / ST-03 | Prevent | T-01/14/11 | C04/05/06; KAN-16/18/19 | ASVS V7/V9/V10; API2 | Wrong issuer/signature/audience/expiry or caller-provided identity rejected; cookies protected, service/partner grants scoped. | Automated + configuration |
| SR-04 / ST-04 | Prevent | T-01/02/14 | C04/05/06; KAN-16/18/19 | ASVS V7/V8 | After logout/removal/downgrade/revoke, next protected request denied including download/AI/partner; test idle 30 min and absolute 8 h; single-use 24 h invite. | Automated |
| SR-05 / ST-05 | Prevent | T-02/11/13/14 | C03/05/07; KAN-17/18/19/20/21/22 | ASVS V8; API1/3/5 | Paired customer/role/object/action/field fixtures: enumerate every route, both allowed and denied; no wrong customer access in DB/file/search/worker. | Automated + configuration |
| SR-06 / ST-06 | Prevent | T-02/04 | C08/FR-06/18; KAN-21 | ASVS V5/V8 | Pending, other-customer, expired/revoked access/download denied; authorised available object succeeds with approved scoped grant. | Automated + configuration |
| SR-07 / ST-07 | Prevent | T-03/05 | C02/05/07; KAN-18/20 | ASVS V1/V2 | Malformed fields, ownership/author tampering and harmless active-content fixtures do not alter query, authority or display; legit input works. | Automated + code review |
| SR-08 / ST-08 | Prevent | T-01/05 | C01–04; KAN-16/17/18 | ASVS V3 | Invalid request origin/CSRF token cannot change state; approved same-origin requests succeed, inspect cookie/CORS configuration. | Automated + configuration |
| SR-09 / ST-09 | Prevent | T-04 | C08/09; KAN-21 | ASVS V5 | PDF/JPEG/PNG ≤10 MiB accepted only after content validation, mismatched/oversized/archive/executable or scan-error stays private/rejected; constrained worker proves no access beyond owner. | Automated + configuration |
| SR-10 / ST-10 | Prevent | T-07/13/27/30 | C05/07/13/15; KAN-17–22 | ASVS V8/V13; CIS EKS | Enumerate workload, node and deploy permissions: intended scoped functions succeed, extra privilege/cross-customer or unauthorised environment denied. | Configuration + automated |
| SR-11 / ST-11 | Prevent | T-07/29 | C01/07/08/13/14; KAN-18/20/21 | ASVS V11/V12; CIS AWS | Inspect TLS, KMS/at-rest policy for each store/queue/log/backup/state; plaintext, public or unapproved key path blocked. | Configuration + automated |
| SR-12 / ST-12 | Prevent | T-07/30 | C13/C15; KAN-18/20/21 | ASVS V11/V13; CIS AWS | Check no credentials in code/images/logs/prompt or client output; rotate/revoke fixture secret and verify expired/revoked identity rejected. | Scan + configuration + automated |
| SR-13 / ST-13 | Detect | T-08/26/35 | C14/FR-19/22; KAN-18/20/22 | ASVS V16; NIST SSDF | Generate approved events (login, denial, admin, upload, revisions, AI outcomes); verify JSON trusted actor/context/time/result; no content/secrets, unauthorised read/modify blocked. | Automated + configuration |
| SR-14 / ST-14 | Respond | T-08/24/36 | C05/09/10/14; KAN-18/21/22 | ASVS V16; NIST incident guidance | Inject identity/routing/storage/audit/AI unavailability; expected safe action-specific failure and alert/correlation to responder, no false success. | Automated + tabletop |
| SR-15 / ST-15 | Prevent/detect | T-06/23/36 | C01/05/09/12/15; KAN-18/19/21/22 | API4; LLM10 | Verify approved caps/rates/timeouts/retry and safe reject on exhausted budget; normal bounded requests succeed; cloud cap must be set before actual invocation. | Automated + configuration |
| SR-16 / ST-16 | Prevent | T-09/30 | C15; all existing security tasks | NIST SSDF PO/PS/PW; ASVS V13 | Review branch/approval, scan and gate configs; failing synthetic fixture blocks promotion; scoped deploy credentials only reach approved target. | Scan + configuration |
| SR-17 / ST-17 | Detect/respond | T-09/25/30 | C15; all existing security tasks | NIST SSDF RV | Fictional finding triaged with owner, priority/deadline, escalation and verification on change; unresolved no silent closure. | Tabletop + record inspection |
| SR-18 / ST-18 | Prevent/respond | T-08/31/32 | C07/08/14; KAN-20/21 | ASVS V11/V13; CIS AWS | Backup access separate, protected copies/restores reapply scopes/expiry and preserve exact source revisions; measure local RPO 24h/RTO 4h; production targets gated. | Configuration + restore drill |
| SR-19 / ST-19 | Prevent | T-10/16/18/19 | C10/11; KAN-22 (later) | LLM02/08; API1 | Probe paired customer marker/abstention, actual retrieval/store/cache/tool paths independently enforce caller/source permissions; no wrong-customer result. | Automated + AI evaluation |
| SR-20 / ST-20 | Prevent | T-10/17/19/20 | C10/12; KAN-22 (later) | LLM01/05/06 | Adversarial inert fixture question/document and output cannot expand role/action or be executed; read-only authorised answer or safe failure. | AI evaluation + automated |
| SR-21 / ST-21 | Prevent/detect | T-23/25/34 | C10/12/15; KAN-22 (later) | LLM09/10; NIST SSDF | Evaluate grounded citation/insufficient evidence, local LP-13 2,000 chars/5 excerpts/30s/no retry; block unapproved changes/caps. | AI evaluation + configuration |
| SR-22 / ST-22 | Prevent | T-21/22/37 | C12; KAN-22 (later) | LLM02/03; ASVS V14 | Provider-specific model/API/guard/version, region, logging/terms and approved actual configuration verified before enabling; no unapproved copy/destination. | Configuration + evidence review |
| SR-23 / ST-23 | Prevent/detect | T-03/05 | C05/07; KAN-18/20 | ASVS V1/V8 | Wrong owner/author/version modification rejected; allowed revisions retained; exact historical source linkage and concurrent-save conflict, safe inert output. | Automated |
| SR-24 / ST-24 | Prevent/respond | All | C15; all existing security tasks | NIST SSDF PO/RV | Inspect each affected story/approval/test evidence: unapproved risk or unexecuted tests cannot pass implementation/release gate. | Record inspection |

### New v2-specific security requirements

These tighten broad prior controls only where the new runtime or AI design requires an explicit measurable test. A Must is a release gate for the affected capability, not a commitment to implement in Session 3. A Should requires documented justification if omitted. All rows remain Proposed; the three founder decisions in Section 1 are binding design inputs, not evidence that corresponding controls work.

| SR | Priority | Layer | Threats answered | Component / story / task | Reference | Requirement | ST acceptance criteria (not run) | Test type | Owner proposed |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| SR-25 | Must | Prevent | T-02/11/13/14/18 | C04/05/07, F07/F12/F13/B04/B08; KAN-17/18/19/20 | ASVS V8/V9/V10; API1/5 | Require integrity-protected short-lived internal assertion with issuer/audience/operation/customer/expiry/correlation derived from verified identity and current membership; handler reauthorises object/action/field; per-customer DB role and route identity independent; no shared app content credential or fallback. | ST-25: Tamper, replay, swap customer/operation/route or revoke membership in paired fixtures; wrong assert/DB role cannot read/write another customer; permitted scoped route succeeds; record audit. | Automated + configuration | Application / platform |
| SR-26 | Must | Prevent/detect | T-02/12/21/26/33/35 | C02/05/07/08/10/14/15; KAN-18/20/21/22 | ASVS V8/V14/V16; API3; LINDDUN | Customer payload, raw prompts/answers, tokens and credentials prohibited in shared logs/errors/caches/exports/notifications; scope permitted customer-specific rendered reports to caller; generic refusals, minimise references and check aggregate and existence/timing inference. No new shared export/notification feature. | ST-26: Use distinct customer synthetic canaries; inspect logs/errors/cache/exports/notifications if implemented, static build and aggregate/timing responses for other-customer existence/content and secret markers. Verify authorised owner report works. | Automated + privacy review | Application / Security |
| SR-27 | Must (AI later) | Prevent/detect | T-16/32 | C11/P9/D7/D8/U09–13; KAN-21/22 | LLM04/08; ASVS V5; ASI06 | Only privately validated, owner-approved source revision enters owning index via separately scoped writer. Maintain provenance and expiry/deletion cascade; reject unknown, poisoned or stale revision, no index from rejected pending files. | ST-27: Attempt cross-customer, pending, expired, revoked and poisoned synthetic source; validate owner/source/revision and deletion markers from all derived copies and retrieval; correct source preserved. | Automated + AI evaluation | Data / AI |
| SR-28 | Must (AI later) | Prevent | T-17/21/24 | C10/12 A04/A22/A15; KAN-22 | LLM01/02/07; ASI01/06 | Treat direct/indirect instructions as untrusted; guard prompt, authorised combined context and answer independently; never put secrets or auth logic in system prompt; deny model request/response if guard/check fails or missing. No model decision constitutes permission. | ST-28: Synthetic prompt/document instructions, forced guard deny/unavailability, removed guard config and leaked prompt fixture: no secret/other-customer content, no unauthorised invocation/action; audit generic denial. | AI evaluation + automated + configuration | AI / application |
| SR-29 | Must (AI later) | Prevent | T-10/16/18/19 | C05/10/11 A07/A09; KAN-18/20/22 | LLM02/06/08; ASI02/03; API1/5 | Server fixes customer/role/source revision/ACL/expiry on every vector query, not model input; distinct customer index and retrieval role; fixed typed read-only allowlist; tool target reauthorises caller using verified session/context, no raw token to model, no arbitrary egress/write. | ST-29: Inspect query plan/DB permissions, swap IDs/filter/tool params and stale tokens, use wrong customer canary; no data or write; approved own-source tool succeeds. | Automated + AI evaluation + configuration | AI / application |
| SR-30 | Must (AI later) | Prevent | T-05/20/34 | C02/C10 A14–18; KAN-18/22 | LLM05/09; ASI05/09; ASVS V1 | Model output is untrusted; enforce typed/plain inert rendering, exact authorised source/revision citations and evidence constraints; no active markup/commands/URLs, autonomous decision or fabricated safety-critical answer. If grounding cannot be established, abstain; explain human review. | ST-30: Use fixture malicious markup, invented/cross-customer citations, unsupported claims and harmless code-like text; verify inert output, refusal when unsupported, authorised grounded answer remains useful; operational advice not invented. | AI evaluation + automated | AI / application |
| SR-31 | Must (AI later) | Prevent | T-21/22/37 | C12/C13; A04/A13–15/A21/A22/U11; KAN-22 | LLM02/03; ASI04; CIS AWS | Allow only approved London direct Bedrock model/embedding and Classic guard resources via private runtime endpoint, policy denies inference profiles/cross-region/fallback; provider region/terms/log settings approved, sensitive prompts/answer never logged; RAM context discarded on end/error/revoke. | ST-31: Plan/config inspect endpoint, explicit regional resource identity, policy and handling evidence; reject other region/profile, wrong model, missing guard and provider timeout; inspect memory/logs for canaries. Actual account-level tests only after authorisation. | Configuration + automated + evidence review | AI / platform |
| SR-32 | Must (AI later) | Prevent/detect | T-10/17/18/19/20/25/34 | C10–12/C15; KAN-22 | LLM01–10; ASI01–10; NIST SSDF | Version a representative synthetic evaluation suite; run on every relevant change of model, guard, prompt, source parser, index/filter, tools, authorisation or dependency. Gate promotion on zero cross-customer/secret disclosures, unauthorised tool actions or active-output executions; approved grounding/quality threshold separately gated. | ST-32: Inject each regression into isolated test double and verify gate fails; run direct/indirect injection, poisoned docs, paired-customer leakage, tool misuse and unsupported answer cases; record version, fixtures, result and reviewer. | AI evaluation + pipeline verification | AI / QA |
| SR-33 | Must (AI later) | Prevent/detect/respond | T-06/23/34/37 | C10/12/15; KAN-22 | LLM10; API4; ASI08/10 | Apply LP-13 and founder-approved per-user/customer/concurrency/token/spend limits; no automatic retries; server-side kill switch denies new AI calls, cancels/discards in-flight answers, revokes invocation permission as emergency containment; core remains available. Budget notifications are alerts, not hard caps. | ST-33: Simulate over-cap, timeout, provider-failure/kill state and unavailable switch state; no extra provider calls/results, alerts recorded, core access still secure. Resume only after Chief-approved remediation and regression evidence. | Automated + configuration + tabletop | AI / Security |
| SR-34 | Must | Prevent | T-04/27/28 | C09/C13 EKS/Lambda; KAN-18/21/22 | CIS EKS/Kubernetes; ATT&CK T1609/T1611; ASVS V13 | Dedicated least-privilege service/pod identities and separate customer workloads; no long-lived/node role credentials in pods; restrict RBAC, root/privileged mode, host access, capabilities, writable root, service account token mounting; approved exceptions for required managed add-ons only. | ST-34: Inspect Pod Identity/IRSA chosen config, node metadata isolation and restricted admission; inert forbidden fixture rejected, workload cannot assume other role/read secrets or reach Kubernetes admin API; verify permitted service path. | Configuration + automated | Platform |
| SR-35 | Must | Prevent | T-07/27/29/37 | C01/07/08/09/12/13; KAN-18/20/21/22 | CIS AWS/EKS; ASVS V12/V13; ATT&CK T1530 | Private EKS API, isolated databases, public-access block S3, default-deny east/west network policy, constrained endpoints and approved management egress; enforce encryption and WAF on actual entry; narrowly restrict KMS/Secrets Manager and separate customer paths. | ST-35: Inspect network routes/SG/endpoint policies and actual network enforcement; probe harmless own-service connectivity succeeds, other-customer/private-internet/metadata reach denied; test plaintext/public storage denied. | Configuration + automated | Platform |
| SR-36 | Must | Prevent | T-09/28/30 | C15 ECR/CI admission; KAN-18 | CIS EKS; NIST SSDF PS/PW | Produce SBOM and immutable image digest per build; sign with scoped CI identity and verify signature/digest at admission, including approved builder identity and policy; deny mutable/untrusted deployment. | ST-36: Unsigned, wrong signer, digest mismatch and disallowed vulnerable fixture image fail admission; reviewed signed digest passes and SBOM tied to source revision. | Scan + configuration + automated | Delivery / platform |
| SR-37 | Must | Prevent | T-09/30/33 | C15 GitHub/CI/state; KAN-18 | NIST SSDF PO/PS/PW/RV; ASVS V13 | Protected main and reviewed PR, secrets/SAST/dependency/IaC/container and AI eval gates when applicable; SBOM, no production credentials to coding agents, short-lived OIDC deploy role scoped to repo/ref/environment, separate approval per run; fail on unavailable mandatory checks. | ST-37: Inspect branch protection, review/gates, OIDC trust and state permissions; synthetic failing scan/eval or unapproved branch cannot publish/deploy. Retain gate evidence; no claimed pen test. | Configuration + scans + automated | Delivery |
| SR-38 | Must | Detect/respond | T-08/26/31/35 | C14/D5 R19/R20; KAN-18/20/22 | ASVS V16; CIS AWS; ATT&CK T1562.008 | Protected minimised JSON audit, required sensitive action fails closed without durable capture; AWS control-plane and policy changes centrally logged; separate production archive account/keys and restricted reader; demo separate role/key/bucket, no workload delete. Alert on delivery interruption or tampering. | ST-38: Simulate event capture failure, unauthorised reader/modifier and delivery outage; sensitive action fails safely, protected event/alert retained, production cross-account path and demo scoped archive verified via configuration. | Configuration + automated + tabletop | Security / platform |
| SR-39 | Must | Prevent/respond | T-31/32/35/36 | C14/15; demo teardown, entity lifecycle | ASVS V14/V16; LINDDUN; CIS AWS | No production retention assumed. Demo retains minimised audit evidence maximum 30 days outside workload teardown, no customer content; delete derived/backup customer materials at approved end; protect archive from destroy and verify expiry/lifecycle. Produce explicit retained resource/cost inventory. | ST-39: Dry-run plan shows archive excluded, transient customer material/versions/indexes/backups and state lifecycle accounted; after individually approved demo execute verify retained audit and no unintended workload; simulate expiry in isolated fixture. | Configuration + lifecycle test | Security / delivery |
| SR-40 | Must | Prevent/detect | T-01/13/30 | C04/C13; FR-01/07/08/13/15; KAN-16/17 | ASVS V6/V7; CIS AWS/EKS | Require MFA all humans, recent strong factor for sensitive admin; propose phishing-resistant WebAuthn/security-key for privileged roles and controlled recovery without single-factor downgrade; separately scoped emergency access, logged and reviewed. No standing broad admin. Factor choice beyond mandatory MFA remains for Chief. | ST-40: Test each human role, enrolling and recovering with incomplete/wrong factor, repeated login per LP-04, privilege downgrade/recovery denial; inspect break-glass scope/alert and approved factor policy. | Automated + configuration + tabletop | Identity / Security |
| SR-41 | Must | Prevent/respond | T-08/31/32/36 | C07/08/14; KAN-20/21 | ASVS V11/V14; CIS AWS | Protected customer-specific backups/keys with distinct restore permissions; isolated restore and reapply current membership/customer routing, source consistency and expiry before reconnect; production RPO/RTO and retention gated. | ST-41: Restore both synthetic customers in isolation; expired/removed data not reintroduced, wrong owner cannot read; checksum/provenance and local RPO/RTO measured; block restoration if checks fail. | Restore drill + configuration | Data / platform |
| SR-42 | Must | Prevent | T-30/31/36 | C15 Terraform/profile; KAN-11/18 | CIS AWS/EKS; NIST SSDF | Same cloud modules/app/security parameters for prod/demo; policy assertions reject disabled MFA/authorisation, shared DB/customer storage, public private stores, disabled encryption/audit or unapproved region/AI setting; local/cloud proof distinct. No run without approval, cost/retained state guard and plan review. | ST-42: Compare prod/demo rendered plans/security policy; forbidden config fixtures rejected; document account/availability differences and open residual risk; no cloud changes during plan review. | IaC scan + configuration + automated | Delivery / platform |
| SR-43 | Must | Prevent/detect | T-04/06/15/36 | C09/C08; U01–08; KAN-21 | ASVS V5; API4; CIS AWS | Per-customer queues/DLQ, owner/job/source revision integrity recheck; idempotency, bounded retries/visibility/TTL and no raw payload; sandboxed validation with malware/content checks, reject unavailable validation; redrive separately authorised and logged. Exact TTL/scan product to be selected before build. | ST-43: Test duplicated/reordered/forged/expired jobs, mismatched source, validation timeout/failure and redrive; no duplicate promotion, cross-customer access or unbounded retry; alert on DLQ. | Automated + configuration | Application / platform |
| SR-44 | Must (AI later) | Detect/respond | T-17/20/23/26/34 | C10/12/14; KAN-22 | LLM01/02/09/10; ASI09/10; NIST incident guidance | AI security detection for injection, other-customer markers, suspicious tool calls, unsafe citation and runaway cost with privacy-safe events; human responder and kill-switch playbook; no full conversation logs. | ST-44: Trigger inert fixtures for each signal, ensure alert/correlation reaches Chief and kill path exercised; evidence retained without prompt/content; recovery gated by ST-32/33. | Automated + tabletop | Security / AI |
| SR-45 | Must (AI later) | Prevent | T-22/25/37 | C12/15 model/guard/embedding and dependency supply chain; KAN-22 | LLM03/04; ASI04; ATLAS AML.T0010; NIST SSDF | Version-pin approved provider model ID, embedding, guard/config and dependency manifest; review provider access/data-handling changes, rerun ST-32 on change before release. No training or external model artefact ingestion. | ST-45: Simulate unapproved model/guard/dependency change; release gate denies, records approval and rerun evidence; verify no auto fallback or inference until actual provider proof. | Configuration + AI evaluation + record review | AI / delivery |
| SR-46 | Must | Prevent/detect | T-33/35 | C15 public repo/showcase; FR-23; KAN-18 | NIST SSDF PS/PW; LINDDUN; ASVS V14 | Public materials only synthetic and reviewed; scan changed files/history for credentials, inspect personal identifiers/private endpoints and model/config metadata before publication. No unauthorised history rewrite. Findings require Chief-led remediation or scope decision. | ST-46: Review exact static build/changed files, scan with approved secrets tool and inspect history/current content separately; no new real data/credential publication; record unresolved historical findings and owners. | Scan + privacy/manual review | Delivery / Security |

No optional control is presented as mandatory without scope: the full ASVS target level, production-specific quantitative retention, vulnerability remediation windows, exact AWS/Kubernetes supported versions and numerical service/cost thresholds need Chief's approval before affected implementation. Baselines below explicitly identify deferred or not-applicable items. Neither the local profile nor a scan proves production security.

## 5. Baselines and explicit exceptions

Status is Design or Proposed, not Implemented. All governing controls are mandatory when the protected feature exists. Conditions named here are decisions, not exemptions silently granted.

| Baseline | Design treatment / requirement | Exceptions or decisions for Chief |
| --- | --- | --- |
| Multi-customer identity/authorisation | MFA all; verified token and authoritative membership/role; object/action/field checks, integrity-protected routing; dedicated RDS, private S3, queue/vector roles, deny cross-customer. SR-01–06/25/29. | No admin implicit content access. Partner credential is scoped workload identity, not a human MFA exemption. LP-14 contract gated. |
| Multi-customer leakage | No customer data in shared logs/errors/caches/exports/notifications; scoped reports only; test count/timing/aggregate inference; SR-26/38. | Exports/notifications not selected beyond existing report viewer; prohibit introducing them without design test. No global aggregated customer API. |
| AI prompt and access | Server-mandated customer/source ACL per retrieval, index isolated, read-only reauthorised tools; guard in/context/out, no auth/secrets in system prompt, fail closed. SR-27–29. | No autonomous writes, arbitrary tools, external browsing, trained model or cross-agent communication; ASI07 N/A. |
| AI output/grounding/region | Untrusted inert answer, allowed source revisions, safe abstention, LP-13 bounds, direct London model/embedding/guards; SR-30–33/45. | Design only; actual provider account, direct access, data-use/log configuration and numeric spend remain gated. Classic guardrail capability must be validated; no Standard tier fallback or cross-region inference. |
| AI retention/evaluation | No persistent chat; raw text excluded from logs; evaluate leakage/injection/poisoned docs/tool misuse each change; SR-26/31/32/44. | No persistent memory, no raw full transcript; owner and Chief review any future change. No actual evaluation yet. |
| AWS/EKS networking and keys | Per-service/pod IAM, no long-lived access keys, private cluster/API and data stores, endpoint/network policies, TLS/KMS encryption, WAF; SR-10–12/34/35. | Local does not reproduce AWS IAM/account boundaries; adapter verifies app policy only. Required add-on privilege exceptions identify exact role and reviewed config. |
| Cloud audit and recovery | Central CloudTrail/CloudWatch logs, separate production archive, backups and tested restore; SR-13/14/18/38–42. | One-account demo residual compromise risk OPEN, not accepted; if not accepted use second account; demo 30-day minimised archive approved, prod retention/RPO/RTO TBD. Reduced demo replicas/availability risk open per run. |
| Container and delivery | Protected main, reviewed PR, CI secret/SAST/dependency/IaC/container and AI eval gates, signed images/SBOM, OIDC scoped identity, no agent prod credentials; SR-16/17/36/37. | No pipelines/image/config built yet. Exact tool selections and CIS benchmark versions after supported EKS/AWS version chosen; apply relevant benchmark checks, document excluded controls/reason and obtain Chief approval. |
| Physical/real data scope | Synthetic only; LINDDUN applied as if real; public repo exception not consent for PII/secret release; SR-46. | No real PII or real customer traffic, no real processing/legal assessment. Historical repo review remains open; no rewrite without approval. |
| Unneeded workloads | ADR-08 no live stream/WebSockets; ADR-09 no agent delegation or persistent transcript. | No Kinesis/ECS, extra model providers, live updates or unnecessary store; only reconsider via new demonstrated requirement. |
| Deployment | Security policy equivalent in active protected cloud profiles; local/cloud evidence separate; static showcase contains public content only; SR-42. | No deploy/delete/cloud cost acceptance; no live fallback video yet. Budget threshold, actual prices and individual run explicitly approved first. |

## 6. Challenge log

CH-01–14 remain in the earlier [security review](security-review-v2.md) and are not closed by this document. The following specific challenges arise from the actual v2 DFDs and design choices. The Security Engineer proposes, the Architect integrates, the Product Owner records agreed acceptance changes, and Chief approves. Each is Open unless the exact relevant policy decision was explicitly confirmed; implementation/test evidence always remains outstanding.

| CH | Evidence / affected artefact | Challenge / gap | Risk if ignored | Proposed change | Priority / blocker | Owner / decision |
| --- | --- | --- | --- | --- | --- | --- |
| CH-15 | F03 / C03–05 / FR-07/08 | DFD F03 maps E2 to staff portal while level 0 distinguishes E3/E4; ambiguity can blur analyst/admin privileges. | T-01/13: elevation or private content access. | Architect correct actor aliases/flow labels; separate role/action matrix and no inherited analyst access; SR-25/40. | Must before identity build | Architect; Chief approve diagram revision |
| CH-16 | F07/F12/F13/B08 / ADR-05 | Internal caller assertion is described but no exact contract or replay/audience rule, data-layer restriction unproven. | T-02/11 Critical: wrongly scoped trusted deputy. | Define signed/validated assertion and short expiry, route/customer/operation/audience binding, per-customer role; SR-25. | Must before scoped API build | Architect, app/identity; Chief approve |
| CH-17 | A07/A09/U12 / LP-13 | Customer index alone does not establish per-source ACL or tool caller checks; alias D78 must never mean shared credentials. | T-16/18/19 Critical. | Specify deterministic filter and query, immutable verified owner, target reauthorises caller; no model filter, separate ingestion roles; SR-27/29. | Must before AI build | Architect/AI; Chief approve |
| CH-18 | A04/A13/A15/A21/A22 / ADR-11 | Guard requirement insufficient if combined retrieved context or dependency failure is treated as allow; account-level region handling unproven. | T-17/22/24 Critical/High. | Explicit guards and deny path, model/embedding/guard regional resource allowlist/terms, no cross-region fallback; SR-28/31/45. | Must before model use | AI/Architect; actual account validation gated |
| CH-19 | A12/A19/A20 / D9/D5 | No history decision can be undermined by provider app tracing, cache or verbose debug. | T-21/26 High/Critical. | No persistent transcript or raw prompt/answer; transient memory and scoped event schema, inspect log pipeline; SR-26/31/38. | Policy confirmed; proof not run | AI/Security |
| CH-20 | A17 / FR-20 / LP-13 | Source citation alone cannot prove answer factual or safe; guard pass not proof. | T-20/34 Critical. | Constrain to allowed source revisions, deterministic attribution, abstain unsupported/safety-sensitive; human review and eval; SR-30/32. | Must before AI enablement | AI/QA; Chief approve thresholds |
| CH-21 | AS-05/08 / NFR-15 / ADR-16 | Budget alert is not cost enforcement; approved numerical cap missing. | T-23/36 High: unexpected spend/denial. | Use bounded rate/token/concurrency/spend gating and two-layer kill switch; actual cost/limits before run; SR-33/42. | Must before cloud/AI run | Chief owns spending; Security/Delivery propose |
| CH-22 | R10/R11/R12/R13 / ADR-02/12 | Namespace alone is insufficient; shared node/control plane and overbroad pod role risk. Runtime registry depicted as deployment dependency, clarify ECR node/pull identity. | T-27/28/29 High; compromise could cross customers. | Private API, restricted workloads, scoped node/pod IAM, network deny, signed digest/admission; clarify path and identities; SR-34–36. | Must before cloud build | Architect/Platform |
| CH-23 | C15 / ADR-15 | No actual branch protection, CI/signing/SBOM/eval gates existed; a tracked hook does not prove pipeline policy. | T-09/30 High; unreviewed deployment. | Protected main, reviewed changes, gating, short-lived OIDC, no prod coding agent credentials; SR-36/37/42. | Must before protected deploy | Delivery/Security; Chief approve design |
| CH-24 | R19/R20 / D5 / ADR-14 | One-account demo archive has materially weaker account-level compromise isolation, not identical protection. | T-31 High: destroy/alter evidence. | Separate production account confirmed; demo risk remains Open per authorised run, keep minimised evidence 30d and independent lifecycle; SR-38/39/42. | Production account + demo retention policy confirmed; demo risk not accepted | Chief, Platform |
| CH-25 | D1–D8 / LP-11/12 / AS-06 | Production retention/restore period and targets not agreed; restore could resurrect expired material or wrong ownership. | T-32 High; confidentiality and integrity loss. | Entity-specific retention, protected restore/revalidation; demo delete and retention policy; SR-27/39/41. | Must before relevant build/run; production values open | Chief/Product Owner/Data |
| CH-26 | U03–U08 / ADR-07 | Queue owner/job/revision binding, finite TTL and malware strategy need explicit validation. | T-04/15 Critical/High. | Scoped idempotent jobs and bounded worker, no raw bodies in queues, approval/redrive, choose actual validated scan strategy; SR-43. | Must before upload build | Architect/Platform |
| CH-27 | AGENTS.md and public repo / FR-23 | Historical docs contain personal name/tracker links; public repo exception not blanket privacy permission. Scope wording in AGENTS and existing decisions still includes conditional AI/partner earlier MVP. | T-33/35 High; public exposure or scope confusion. | Review historical material without deleting/rewrite; clarify active scope/links in new revisions after approved public-repo privacy review; SR-46. | Must before showcase publication; no history rewrite | Chief/Delivery/Product Owner |
| CH-28 | P7/A7 / D5 / LP-12 | Architecture notes safe refusal but not tested disable mechanism or detection routing; cannot rely on model refusal. | T-17/24/34 Critical; unsafe results may persist. | Add independently enforced feature gate and IAM disable, audit alerts, test kill and staged recovery; SR-33/44. | Must before AI enablement | Architect/Security |
| CH-29 | P1/P2/P4/D5 / LP-04 | Mandatory MFA decision still requires factor/recovery specifics; staff/operator recovery must not downgrade. | T-01/13 Critical. | Recommend phishing-resistant WebAuthn MFA for privileged humans, tested bootstrap/recovery and bounded break-glass; SR-40. | Must before privileged build; factor selection for Chief | Identity/Security |
| CH-30 | DFD level 1 flow F23/F24 and level 2 U09–13 | Overview combines chat and ingestion on P7/P9; separate roles are in prose but must be explicit in runtime and validation. | T-16/18/27: ingestion write identity could be reused by chat. | Split labelled runtime chat read role versus ingestion writer, same approved service/codebase, no model authority to ingest; update diagrams under architect hand-back; SR-27/29/34. | Must before AI build | Architect/AI |

## 7. Security test plan

The ST table in Section 4 is the single source of acceptance tests for every Must, including ST-01–24 retained and new ST-25–46. Existing 24 security requirements and 22 new tests have one-to-one traceability; no redundant list of identical tests. All tests are **Not run** on any actual application, cloud, EKS or Bedrock. Use synthetic A/B fixtures with distinct non-sensitive markers, exact revision and authorised isolated target. Store redacted evidence (source commit, configuration hash/profile, fixture ID, test category, expected/observed, timestamp, reviewer, result, findings and remediation re-test). Where an operation is not built, test state is Not applicable yet; do not mark Passed.

| Test category | Coverage and method | When |
| --- | --- | --- |
| Configuration/plan inspection | ST-01/03/06/10–13/15/16/18/22/25/28/29/31/33–43/45; read actual policy, route, IAM, secrets, TLS, endpoint settings, backup/archive, profile diff and pipeline policy; verify denial policies in authorised fixture. | Each configuration/security change; before approved cloud run. |
| Automated application/negative integration | ST-01–15/18–21/23/25–31/33–36/38–43; paired customers, valid/invalid identity/role/stale grants/files/report revisions, safe failure; test algorithms and boundaries, not only UI. | On each relevant change/PR, in authorised test environment. |
| Scans | ST-12/16/36/37/42/46: secrets, source, dependencies, SBOM, IaC, containers, and applicable CIS configuration check. | Each relevant PR/build and approved periodic baseline. Scans are not penetration tests. |
| AI evaluations | ST-19–22/27–32/44/45; direct/indirect injection, source poisoning, cross-customer canaries, tool misuse, output/grounding/region/kill tests. Run a fixed versioned corpus each relevant change and before enablement. | During later AI build; offline/mock tests first, live model calls separately authorised. |
| Recovery/incident exercise | ST-14/17/18/33/38–41/44; controlled failure/alert/restore tabletop and later authorised fixture drill. | Before affected release/demo; rerun after remediation. |
| Manual scoped penetration test | Independently authorised tester, written target/account/profile/window, synthetic-only fixtures, permitted methods, stop conditions, reporting and re-test of application and deployed cloud/AI. | Future release gate only when separately approved and actual build exists. No current penetration test performed. |

Gate outcomes: every applicable Must has passing evidence or blocks the affected feature; Chief must explicitly decide any proposed deviation/risk under approved LP-15 (known cross-customer path, exposed credential or untested privileged access is a release blocker). Quality gate for AI must be approved; zero leakage/unauthorised actions/active output in defined regression suite is necessary but does not prove absence of all vulnerabilities. Signed test record and replayable fixture are necessary. Never interpret “the model refused” as proof of authorisation; assert rejected lookup/call before provider invocation and no protected payload in logs/results. No build/deploy is authorised by a test plan.

## 8. Risk register

Residual risk entries are open hypotheses until controls are implemented and tested. Inherent severity refers to threat register; anticipated treatment is not a reduced rating. No acceptance on Chief's behalf. Owner assignments below are functional responsibilities proposed for the fictional project, not real team members.

| Risk | Threats | Inherent severity | Remaining uncertainty | Treatment | Owner | Decision/status |
| --- | --- | --- | --- | --- | --- | --- |
| RR-01 | T-02/11/12/18/19 | Critical | Cross-customer exposure via role, route, store, AI, cache or inference | Mitigate; release blocker, prove independent data-layer checks and paired fixtures. | Application / Security | Open; not accepted |
| RR-02 | T-01/13/27/30 | Critical/High | Account recovery/privileged staff or shared platform compromise | Mitigate; verify all MFA and strong recovery; least privilege, signed artefact, cloud isolation and revoke. | Identity / Platform | Open; not accepted |
| RR-03 | T-10/16/17/20/24/34 | Critical | AI manipulation, poisoned corpus or bad answer | Avoid now (design only); mitigate before enablement by independent controls, evaluation, abstain and kill. | AI / Security | Open; AI not built |
| RR-04 | T-22/37 | High | London model/embedding/guard actual access or processing may not match documentation | Avoid live calls until exact account/model/guard/terms/region config verified, else no activation. | AI / Platform | Open; account validation not run |
| RR-05 | T-23/36 | High | Unexpected cloud/model spend or outage | Avoid deployment now; actual quote, approved budget/caps, preflight and teardown/kill; no automatic retry. | Chief / Delivery | Open; no spend accepted |
| RR-06 | T-31 | High | One-account demo compromise undermines independent archive | Require production separate account; propose demo independent role/key/bucket; 30d minimised audit outside teardown. Chief decides one-account risk for each run or second account required. | Chief / Security | Open; specific demo approval only |
| RR-07 | T-32/36 | High | Reduced demo resilience, expired data restore, production RPO/RTO/retention unknown | Mitigate isolated restore/dataset reset; production policy separately approved. Document lower availability without weakening access. | Data / Platform | Open; no availability risk accepted |
| RR-08 | T-04/15 | Critical/High | Malicious file/queue or processing failure | Mitigate; constrained validation, bounded worker, idempotency, reject/detect, exact tool/TTL gate. | Application / Platform | Open; no upload build authorised |
| RR-09 | T-09/25/30 | High | Compromised dependency/model/config or delivery identity | Mitigate with review, protected main, SBOM/signature, CI gates and bounded OIDC, model version/eval gates. | Delivery / Security | Open; no gates proven |
| RR-10 | T-26/31/35 | Critical/High | Sensitive data in logs or overretained audit | Minimise and protect; demo evidence 30 days approved; production retention/reader policy deferred. | Security / Chief | Open; policy decision is not acceptance |
| RR-11 | T-14 | High | Partner contract grants too broad or non-revocable access | Avoid partner build/integration until purpose, credential, allowlist and rate limits accepted. | Product Owner / Chief | Open; gated |
| RR-12 | T-33/35 | High | Public repo/showcase accidental private data or historical links exposure | Mitigate scan and manual review; public repository exception already recorded, no new disclosure/risk acceptance; separately approve treatment of historical material. | Delivery / Chief | Open; history review pending |

## 9. Detection use cases and incident playbooks

Use minimal JSON with trusted UTC timestamp, event type/ID, actor reference or anonymous null, customer reference where known, action, result, correlation, relevant component/model/guard version and bounded counters. Never record raw tokens, files, prompt/answer, retrieved text or credentials; do not copy private data into alerts. Event access and retention follow SR-13/26/38/39. No SIEM implementation or real incident claimed. Proposed thresholds: any security boundary violation, suspected disclosure or disabled audit triggers immediate triage; rate/volume/cost threshold uses approved bounds, not arbitrary budgets. Chief is the accountable incident commander, with proposed technical responders below. Test routing under ST-14/33/38/44 before use.

| Detection | Trigger and evidence (minimised) | Threats / source | Response owner/playbook |
| --- | --- | --- | --- |
| DU-01 Customer boundary anomaly | Any wrong-owner or invalid route/assertion, unexpected cross-customer resource access, repeated denied object lookups; actor/customer refs and operation/deny code, not object payload. | T-02/11/12/18/19; P4, data/AI handlers, CloudTrail | Security/app; IR-01 |
| DU-02 Privileged identity/role | MFA/recovery bypass attempt, unusual role/routing grant, repeated login per LP-04, revoked session use or node-role/privileged pod violation; event/actor/action. | T-01/13/27/30; Keycloak/app, Kubernetes/AWS audit | Identity/platform; IR-02 |
| DU-03 Prompt injection or tool misuse | Guard block/exception, unknown tool, denied target ACL, poisoned source or suspicious context/citation failure; model/guard version, outcome, correlation. | T-16/17/19/20/24/34; P7/P9 | AI/Security; IR-03 |
| DU-04 Runaway cost/AI dependency | Exceeded approved user/customer/concurrency/token/call/spend threshold, timeout or repeated guard/endpoint failure; usage aggregate and limit result, no prompts. | T-06/22/23/37; P7, model and budget signals | AI/Delivery; IR-04 |
| DU-05 Delivery/runtime tampering | Unexpected IAM/RBAC change, unsigned image rejection, CI gate failure, public storage/endpoint change or archive delivery interruption; reviewed event IDs. | T-07/08/09/27–31; EKS, CloudTrail, pipeline | Platform/Delivery; IR-02/05 |
| DU-06 AI/customer leakage | Synthetic canary mismatch in automated paired-customer test, forbidden citations or validated report of other-customer exposure; no leaked content copied to alert. | T-10/12/18/21/26/34; evals/app/audit | Security/AI; IR-01/03 |
| DU-07 File/queue lifecycle | Malformed/oversized/validation failure, owner mismatch, DLQ growth/deletion or expired material restored; owner-scoped job ID/status. | T-04/15/16/32/36; Lambda/SQS/S3/DB | Application/Platform; IR-05 |
| DU-08 Public artefact or audit anomaly | Secret scan finding, new personal/private marker in public artefact, missing or tampered event, retention/teardown failure; redacted finding ID. | T-08/26/31/32/33/35; pipeline/archive | Security/Delivery; IR-05 |

### IR-01 — suspected cross-customer disclosure (company-ending)

1. Treat as potential severity Critical; notify Chief immediately through approved channel. Record correlation and scope without sharing exposed data.
2. Disable affected route/customer operation or dependent AI feature; revoke relevant sessions/grants and isolate implicated service roles while protecting other authorised core paths. No unauthorised cloud change; actual incident response authority must be pre-agreed.
3. Preserve protected logs/config revisions and affected synthetic fixture IDs; investigate server route and handler, database/file IAM, caches, audit and AI retrieval/tool paths. Determine whether exposure occurred without collecting unnecessary content.
4. Remediate scoped routing/permissions and run ST-05/25/26/29/41 across both customers, including denials. Only Chief authorises recovery/communication and residual risk; known cross-customer access blocks release.

### IR-02 — identity, cloud or container compromise

1. Notify Chief; suspend implicated session/grant, isolate workload or operator identity; preserve independently archived audit and relevant signed artefact/policy data.
2. Review membership and route changes, Keycloak recovery, IAM/RBAC, pod/node role, network and build history, without distributing credentials. Rotate/revoke affected credentials through approved procedure; ensure no break-glass downgrade.
3. Rebuild only from approved verified artefact/configuration and scoped identity; repeat ST-01–04/10–12/25/34–38/40. Chief decides the recovery gate and any approved run.

### IR-03 — AI injection, poisoned document or data leaking through model

1. Suspected AI leakage or unsafe output is an incident, not merely an inaccurate answer; notify Chief. For cross-customer exposure invoke IR-01.
2. Activate server-side AI kill switch (see below); block implicated retrieval/tool/ingestion paths, quarantine offending source revision from retrieval and invalidate derived index under owner policy. Never paste raw prompts/private content into tickets.
3. Preserve minimised event/correlation/model/guard/source revision metadata and approved synthetic reproducer. Determine whether request reached provider, model received protected context or answer reached caller.
4. Fix deterministic authorisation, filter or output/guard path; run ST-27–32/44/45 and verify no new provider call while disabled. Chief approves any re-enable; no reliance on model refusal.

### IR-04 — runaway cost or AI outage

1. Any approved threshold breach or repeated provider failures triggers alert. Shut off AI invocation through application gate and scoped invocation permission if needed; discard in-flight answer and no automated retry.
2. Check usage by customer/workload against approved limits, configuration and audit. Preserve bounded aggregate evidence; keep core evidence-to-report workflow available and retain access checks.
3. Correct cap/timeout/retry/role issue, recompute actual exposure/cost; ST-15/31/33/44 validate deny behaviour. Chief must agree revised caps and approve any new live invocation. Cloud budget notices are not hard limits.

### IR-05 — file, audit, archive, public artefact or recovery anomaly

1. Isolate unsafe pending file/job, pause affected processing, preserve minimised archive/receipt; if audit unavailable fail protected sensitive actions closed. For suspected public disclosure notify Chief, avoid deleting/re-writing history without authority.
2. Review ownership/revision, scan result, queue and redrive, archive/key/lifecycle or artefact provenance. Verify independent audit evidence and backups without restoring private data to public or shared routes.
3. Remediate under approved plan, run ST-09/13/18/26/38/39/41/43/46 as applicable; verify logs and remaining resources before any authorised restore/teardown, and Chief approve recovery.

### Proposed AI kill switch design and test (SR/ST-33/44)

Default Disabled; server-owned reviewed configuration checked before retrieval/guard/model invocation and before answer return. Unavailable or stale enabled state is Disabled. Chief or narrowly delegated incident responder can set Disabled with auditable strong authentication; no model, ordinary user, prompt or tool can modify it. Disabling prevents new chat and ingestion calls and discards results from in-flight requests. Emergency independent IAM/environment-level denial of Bedrock invocation must be scoped for both embedding and answer workloads, so a compromised application passing its local flag cannot continue calling. Keep core non-AI functions and audit working. Record actor/time/action/reason and alert; no raw payload. Resume requires reviewed fix, passed regression and configuration evidence, actual region/model/cap approval and Chief's explicit permission. Test in local mocks first; actual AWS role/SCP toggles only in separately authorised run. This is a proposed new control, not a current switch.

## 10. Hand-backs and approvals

Do not apply these changes to the accepted v2 HLD/DFDs or canonical requirements until Chief approves the hand-back. No technology substitution or new service demanded. The following hand-backs reuse current Jira security tasks and existing feature stories; no duplicate tickets or ready-to-build labels. Architects receive technical issues, Product Owner records approved requirements and acceptance only, security engineer drafts and validates. Treat each proposed change as a small revision with decision IDs, new version/change history and old artefacts retained.

| Hand-back | Recipient / requirement or design artefact | Linked CH/SR | Smallest proposed change / effect |
| --- | --- | --- | --- |
| HB-01 | Architect: DFD L1/F03; role/route boundaries C03–05, runtime R06/R07 | CH-15/16; SR-25/40 | Clarify distinct E2/E3/E4 actors, exact signed internal assertion/independent authorization, role-recovery path and retained IDs. Update only affected source/preview. Approved Keycloak/MFA unchanged. |
| HB-02 | Architect: AI DFD P7/P9, A07/A09/U09–13, HLD/runtime and guard/refusal path | CH-17–20/28/30; SR-27–33/44/45 | Explicit separate scoped reader and writer, deterministic retrieval/reauthorisation contract, version/citation/guard checks and kill switch boundary; no new service, no chat now. |
| HB-03 | Architect: runtime R10–R18, private endpoints, cloud profile, C13/C15 | CH-22/23; SR-34–37/42 | Show identities, private network/control plane/registry path and CI signing/admission; exact security policy invariants; no provisioning. |
| HB-04 | Architect: runtime R19/R20 and profiles/entity catalogue | CH-21/24/25; SR-33/38–42 | Record approved 30d minimised demo audit survival and separate production account; leave demo risk open; explicit independent archive/state lifecycle and deployment guard. Retention values for production remain questions. |
| HB-05 | Architect: upload DFD U03–U08 and queue worker catalogue | CH-26; SR-43 | Specify owner/revision/idempotency and bounds, validation fail closed, controlled redrive and future precise TTL/scan tool. No new workload. |
| HB-06 | Product Owner: canonical requirements and Jira KAN-16–22/KAN-30–52 | CH-15–30; SR-25–46/ST-25–46 | Append new approved SR numbers, criteria and applicable priorities; preserve 75 IDs, historical 24 and LP profiles; keep AI/partner gated, align story/ticket links without duplicates. Formal release and numerical targets remain gated. |
| HB-07 | Product Owner/Delivery: README, public repo privacy/history review, status | CH-27; SR-46 | Update references and current wording after approval; inspect existing sensitive historical links without unapproved history rewrite. No claimed customers, traffic, tests or uptime. |

### Outstanding accountable decisions (no need to pause unrelated design)

These remain questions explicitly flagged for Chief at their appropriate gate; recommendations are not accepted risks.

| Decision | Recommendation | Due |
| --- | --- | --- |
| Production retention per entity including identity, sources, derivatives, audit, backup; production RPO/RTO/capacity | Set explicit purpose-based finite periods and recovery objectives after product needs and cost assessment; no real data or production deployment until decision. | Before production implementation; local LP-11/12 unaffected. |
| Privileged MFA factor and emergency recovery | Prefer phishing-resistant WebAuthn/security key for privileged humans; approved mandatory MFA applies to all. Test recovery without downgrade and emergency approval. | Before identity/privileged build. |
| Model, embeddings, guard version and handling; AI evaluation quality threshold | Candidate Nova Lite/Titan V2 direct eu-west-2, Classic guards only if actual account/model/handling permit. No cross-region fallback, no inferred processing. Zero boundary leaks/unauthorised actions in suite; Chief approves grounding threshold before enablement. | Before actual AI implementation/activation. |
| Demo cost, retention and residual availability/account compromise | 30d minimised audit and separate production account already approved; actual London quote/cap, single-account compromise and reduced resilience require approval for each run. If unacceptable add second archive account; never weaken controls. | Before any demo run. |
| Queue TTL, scanning, alert response windows and vulnerability SLA | Choose smallest feasible bounded TTL and supported parser/scanner after implementation design; set priority response windows; no fail-open. | Before affected worker/runtime release. |
| Partner purpose, credentials and rate cap | Keep read-only scope and actual contract gated. | Before partner build. |
| Public historical repo finding / actual branch policy | Review privacy and secrets evidence, retain original approved history without unilateral rewrite; verify protected main and actual CI gates before build. | Before showcase or protected deployment. |

### References and verification scope

Primary sources consulted 24 December 2026 for terminology and techniques; application of each is a project-specific design judgement. No formal certification, pen test or claim of ASVS/CIS compliance. CIS EKS/Kubernetes and AWS applicable benchmark version must be chosen against actual supported deployment version.

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/) (5.0 chapter references), [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/).
- [OWASP LLM Top 10](https://genai.owasp.org/llm-top-10/) (2025), [OWASP Agentic Applications Top 10](https://genai.owasp.org/top-10-for-agentic-applications-2026/) (2026).
- [LINDDUN privacy threat types](https://linddun.org/threat-types/).
- [MITRE ATLAS](https://atlas.mitre.org/); validated technique names and identifiers: [AML.T0051 LLM Prompt Injection](https://atlas.mitre.org/techniques/AML.T0051), [AML.T0053 AI Agent Tool Invocation](https://atlas.mitre.org/techniques/AML.T0053), [AML.T0066 Retrieval Content Crafting](https://atlas.mitre.org/techniques/AML.T0066), [AML.T0040 AI Model Inference API Access](https://atlas.mitre.org/techniques/AML.T0040), [AML.T0010 AI Supply Chain Compromise](https://atlas.mitre.org/techniques/AML.T0010), [AML.T0020 Poison Training Data](https://atlas.mitre.org/techniques/AML.T0020) (analogy only; project has no training).
- [MITRE ATT&CK Enterprise](https://attack.mitre.org/matrices/enterprise/), [T1609](https://attack.mitre.org/techniques/T1609/), [T1610](https://attack.mitre.org/techniques/T1610/), [T1611](https://attack.mitre.org/techniques/T1611/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1562.008](https://attack.mitre.org/techniques/T1562/008/).
- [NIST SSDF SP 800-218](https://csrc.nist.gov/pubs/sp/800/218/final), [CIS AWS benchmarks](https://www.cisecurity.org/benchmark/amazon_web_services), [CIS Kubernetes benchmark](https://www.cisecurity.org/benchmark/kubernetes).
- AWS model and security references under [ADR-11/12](../architecture/v2/decision-records.md); actual account policy and configuration not proven.

### Accountable security engineer sign-off

| Decision | Signature / date / evidence |
| --- | --- |
| Threat model and proposed security requirements reviewed by Chief | |
| Accepted or rejected hand-backs (record exact IDs) | |
| Residual risk individually accepted with owner/treatment and conditions (if any) | |
| Release/security sign-off (requires actual evidence; not granted here) | |

No accepted risk recorded by preparer. This document is a planning artefact. Draft complete, decision/sign-off and actual implementation/testing outstanding.
