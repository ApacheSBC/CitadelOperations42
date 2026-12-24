# Traceability, gaps and security handover

Version 2.0 | 24 December 2026 | KAN-11 | Status: proposed architecture review.

| Version | Change |
| --- | --- |
| 2.0 | Map all 75 canonical requirements, existing decisions and infrastructure needs, identify smallest changes and security handover; leave open policy/risk with Chief. |

Baseline verified: GitHub main commit 05c1bd523e4e02da058bbeb0061511cb2bc1cf45; 51 blobs (47 non-empty files). PR #4 and PR #5 merged. Existing codebase at this point is documentation, role skills, environment example and Gitleaks hook; no application, Terraform modules, deployment pipeline or application tests were present. Existing Gitleaks historical proof is limited to the reported earlier synthetic test; new scan not run in this environment. No existing environment-specific security bypass code was identified, because no environment/runtime implementation exists; this is not proof of security.

## Combined change / gap review (Prompts 01–04)

| Existing artefact | Gap | Smallest fix and proposed files | Changes approved decision? |
| --- | --- | --- | --- |
| v1 logical HLD/level 1 DFD and archived diagram | Physical production topology, level 0/2 and classified trust-boundary flows absent | New [HLD](README.md), [DFDs](data-flow-diagrams.md) and editable diagrams/PNG; status line only on prior HLD/DFD; index and README links | Yes: incorporates approved EKS, dedicated RDS, Keycloak, London; prior app code/IDs retained |
| Logical data model, v2 earlier review | New AI and async entities, ownership, retention not mapped | [Entity catalogue](data-entity-catalogue.md); no schema rebuild, no persistent transcript/connection feature | No source entity IDs replaced; proposed queue/vector lifecycles and transient chat |
| Stack comparison and decision log | No dedicated ADRs, cloud choices open | [ADR-01–16](decision-records.md) and version line in decisions.md, historical candidates preserved | Founder-approved changes distinguished from architect proposals |
| No Terraform/app code; example env, tracked hook only | No reusable IaC, profile contract or delivery gates; security parity not yet provable | [Deployment profiles](deployment-profiles.md) module design, no cloud or code before approved linked story; later CI and security tests | Production-on-demand principle confirmed; profile risk proposals not accepted |
| LP-04 and SR-01 admin MFA only | Analyst MFA unresolved | Update canonical LP-04/SR-01 wording and acceptance, keep numbered IDs and original requirements v1/v2 | Yes, founder approved MFA for all human users |
| No cost figures, budget deferred, no teardown | Need full profile estimate and guard rails, no permanent demo | Deployment profiles: example estimates, AWS Budgets notifications, tags, guarded teardown and preflight; actual price/cap approval remains | No spend/risk acceptance; dedicated RDS cost review preserved |
| No deployed service or recorded demo | Need live script, preflight/smoke/fallback and verification | Deployment profiles runbook; actual implementation/test/recording later | No new feature or test claim |
| Existing AI adapter, LP-13 | Needs chat trust boundary, model placement, vectors, read-only tools, guard/refusal/audit | AI DFD and ADR-09–11; model candidate gated. Chat remains design only | Confirmed scope timing; existing provider retained |
| Historical NFR-06 and INF-09 | No live or high-volume feed requirement | ADR-08 not selected: no Kinesis, WebSockets or connection store | No unapproved new feature or technology |
| Existing README and historical review artefacts | Need two-minute employer view consistent with v2; legacy formatting/approval narration | New README and active index links; presentation-only clean active docs; preserve historical evidence/IDs. Do not silently rewrite past approval records | None |
| Existing public repo and historical evidence | Historical record contains personal name and project tracker links; public exposure review | Avoid personal details and private endpoints in new material; propose separately reviewing historical records and any public exposure; do not rewrite history or delete evidence without permission | Public repo exception remains, not personal-data approval |
| Security assessment, security tasks, requirements | No complete architecture-v2 threat analysis, release proof or signoff | After architecture review, Prompt 05 creates dated threat model (see handover); reuse tickets/IDs | No risk accepted or control marked met |

## Requirements-to-design trace

Every row of the canonical 75-ID requirements is mapped to the responsibility and corresponding artefact below. These are design homes, not control satisfaction. All acceptance tests and Jira references remain in [03-requirements](../../03-requirements.md). The component definitions and ADRs are in the [HLD](README.md#component-and-service-catalogue) and [decision records](decision-records.md).

| Requirement | Component(s) | Design artefact / check to plan |
| --- | --- | --- |
| FR-01 | C04, C05 | DFD B02–B04; current MFA/revocation/recovery |
| FR-02 | C02, C05, C07 | DFD B05/B08–B11; owner-scoped revision/source checks |
| FR-03 | C02, C05, C07 | DFD B05/B08–B11; owner-scoped revision/source checks |
| FR-04 | C02, C05, C07 | DFD B05/B08–B11; owner-scoped revision/source checks |
| FR-05 | C02, C05, C07 | DFD B05/B08–B11; owner-scoped revision/source checks |
| FR-06 | C08, C09 | DFD U01–U08; private pending/validate/reject |
| FR-07 | C03, C04, C05 | DFD F03–F13; trusted role, onboarding, final-admin checks |
| FR-08 | C03, C04, C05 | DFD F03–F13; trusted role, onboarding, final-admin checks |
| FR-09 | C06 | DFD B06–B08; gated LP-14 contract |
| FR-10 | C10, C11, C12 | DFD A01–A22; guarded retrieval, read-only and refusal (later) |
| FR-11 | C03, C04, C05 | DFD F03–F13; trusted role, onboarding, final-admin checks |
| FR-12 | C03, C04, C05 | DFD F03–F13; trusted role, onboarding, final-admin checks |
| FR-13 | C04, C05 | DFD B02–B04; current MFA/revocation/recovery |
| FR-14 | C04, C05 | DFD B02–B04; current MFA/revocation/recovery |
| FR-15 | C03, C04, C05 | DFD F03–F13; trusted role, onboarding, final-admin checks |
| FR-16 | C02, C05, C07 | DFD B05/B08–B11; owner-scoped revision/source checks |
| FR-17 | C02, C05, C07 | DFD B05/B08–B11; owner-scoped revision/source checks |
| FR-18 | C08, C09 | DFD U01–U08; private pending/validate/reject |
| FR-19 | C07, C08, C11, C14 | Entity catalogue; expiry/deletion/restore |
| FR-20 | C10, C11, C12 | DFD A01–A22; guarded retrieval, read-only and refusal (later) |
| FR-21 | C06 | DFD B06–B08; gated LP-14 contract |
| FR-22 | C02, C09, C14 | DFD U04–U08, A03/A06/A16/A18; dependency fail-closed |
| FR-23 | C01, C02 | DFD C01/F01; public information only |
| NFR-01 | C04, C05, C07, C13 | DFD F06–F17; A/B isolation and permission matrix |
| NFR-02 | C04, C05, C07, C13 | DFD F06–F17; A/B isolation and permission matrix |
| NFR-03 | C14 | Crossing F27–F30; schema, minimisation, audit/incident tests |
| NFR-04 | C02, C15 | Profiles and local LP-08/09 tests; prod targets open |
| NFR-05 | C02, C15 | Profiles and local LP-08/09 tests; prod targets open |
| NFR-06 | C02, C09 | ADR-08 historic timestamps, no live stream |
| NFR-07 | C02, C15 | Profiles and local LP-08/09 tests; prod targets open |
| NFR-08 | C07, C12, C13, C14 | ADR-11/12/14 London and data location gate |
| NFR-09 | C07, C08, C14 | Entity catalogue lifecycle; backup/restore proof |
| NFR-10 | C07, C08, C14 | Entity catalogue lifecycle; backup/restore proof |
| NFR-11 | C01, C02 | LP-10 UI accessibility, device, UTC/time tests |
| NFR-12 | C01, C02 | LP-10 UI accessibility, device, UTC/time tests |
| NFR-13 | C01, C02 | LP-10 UI accessibility, device, UTC/time tests |
| NFR-14 | C14 | Crossing F27–F30; schema, minimisation, audit/incident tests |
| NFR-15 | C15 | Profile estimates, budgets, teardown; spending cap open |
| NFR-16 | C15 | Synthetic fixtures/secret scans; no production credentials |
| NFR-17 | C14 | Crossing F27–F30; schema, minimisation, audit/incident tests |
| DR-01 | C03, C04, C07 | D0 identity/routing and customer owner key |
| DR-02 | C05, C07, C08 | D1–D4 and entity catalogue; provenance and revisions |
| DR-03 | C05, C07, C08 | D1–D4 and entity catalogue; provenance and revisions |
| DR-04 | C05, C07, C08 | D1–D4 and entity catalogue; provenance and revisions |
| DR-05 | C11, C14 | D5, D7–D9 and lifecycle/minimisation |
| SR-01 | C04, C05 | ADR-04; B02–B04; MFA, revocation and recovery |
| SR-02 | C04, C05 | ADR-04; B02–B04; MFA, revocation and recovery |
| SR-03 | C04, C05 | ADR-04; B02–B04; MFA, revocation and recovery |
| SR-04 | C04, C05 | ADR-04; B02–B04; MFA, revocation and recovery |
| SR-05 | C05, C08, C13 | F12–F21; owner and data-layer permission |
| SR-06 | C05, C08, C13 | F12–F21; owner and data-layer permission |
| SR-07 | C02, C05 | B05/B09/B11; parameterised access, CSRF, inert output |
| SR-08 | C02, C05 | B05/B09/B11; parameterised access, CSRF, inert output |
| SR-09 | C08, C09 | U01–U08; bounded validation |
| SR-10 | C13, C07, C08 | Runtime boundary, IAM, encryption and secrets policies |
| SR-11 | C13, C07, C08 | Runtime boundary, IAM, encryption and secrets policies |
| SR-12 | C13, C07, C08 | Runtime boundary, IAM, encryption and secrets policies |
| SR-13 | C14 | F27–F30 and archive; deny/exercise security failure |
| SR-14 | C14 | F27–F30 and archive; deny/exercise security failure |
| SR-15 | C01, C09, C15 | ADR-16; rate/concurrency and scoped budget alerts |
| SR-16 | C15 | ADR-15 pipeline gates, patch/review/triage |
| SR-17 | C15 | ADR-15 pipeline gates, patch/review/triage |
| SR-18 | C07, C14 | Entity catalogue; protected restores and expiry |
| SR-19 | C10, C11, C12 | A01–A22, U09–U13; AI security/regional proof (later) |
| SR-20 | C10, C11, C12 | A01–A22, U09–U13; AI security/regional proof (later) |
| SR-21 | C10, C11, C12 | A01–A22, U09–U13; AI security/regional proof (later) |
| SR-22 | C10, C11, C12 | A01–A22, U09–U13; AI security/regional proof (later) |
| SR-23 | C02, C05, C07 | B09/B11; source version and safe rendering |
| SR-24 | C15 | Security handover and release evidence gate |
| SNFR-01 | C04, C05 | ADR-04; all human MFA and next-request revocation |
| SNFR-02 | C04, C05 | ADR-04; all human MFA and next-request revocation |
| SNFR-03 | C07, C08, C13, C14 | Runtime and catalogue; encryption/protection/lifecycle |
| SNFR-04 | C15 | Delivery review and security vulnerability triage |
| SNFR-05 | C14 | Archive, recovery and incident gates |
| SNFR-06 | C01, C09, C12, C15 | Rate, usage/cost and evaluation gates |

## Previous decisions / infrastructure needs

| Existing identifier | Design disposition |
| --- | --- |
| D-01 | Retained fictional company/customers: HLD scope, DFD, README |
| D-02 | Retained AWS Bedrock: ADR-09–11 |
| D-03 | Retained shared app and separate stores; dedicated RDS instance approval: ADR-01/05/06/10 |
| D-04 | Retained founder authority, no autonomous action: ADR-09, risk release gate |
| D-05 | Historical Session 2 scope preserved; design only now, no coding/provisioning |
| INF-01 | C04, ADR-04 |
| INF-02 | C05/C07, ADR-05 |
| INF-03 | C08/C09, ADR-06/07 |
| INF-04 | C01–C03/C05, ADR-01/03 |
| INF-05 | C06, ADR-13 (contract gated) |
| INF-06 | C10–C12, ADR-09–11 (design only) |
| INF-07 | C13/C14, ADR-12/14 |
| INF-08 | C14/C15, ADR-14–16 |
| INF-09 | C09, justified queue ADR-07; stream/live updates deliberately not selected ADR-08 |

Every new ADR has requirement IDs and at least one linked component or profile decision. Existing AS-01–10, RC/CH/ST/T records, LP-01–15, user stories and Jira links remain; only the specifically approved all-user MFA clause is amended in the active requirements. AS-02 business success metric remains open; use proposed measure: proportion of authorised test scenarios that produce a source-linked report with all required provenance and no customer crossover; target requires approval, no claimed outcome. AS-03 commercial assumptions are not fabricated. AS-05/06 service/retention/recovery budget and AS-08 AI policy/evaluation and AS-10 partner contract remain gated where not resolved.

## Questions, ranked blockers and security review handover

| Priority | Unresolved decision / challenge | Recommendation and gate |
| --- | --- | --- |
| 1 | London-only model compatibility and guardrail tier, data handling | Nova Lite and Titan V2 direct candidate documented; no geographic/global profile; Classic guards. Confirm account entitlement, terms, logging, region deny policy and approved actual model/eval before enabling. |
| 2 | AI tool and retrieval threat isolation | Test reauthorisation using caller context at trusted tool, customer filters enforced outside model, poisoning/deletion, no persistent chat history, redaction/grounding, limits, kill switch. No "model will refuse" as control. |
| 3 | All-human MFA recovery and next-request revocation | Adopt approved Keycloak MFA for analysts/staff/admins; design completed-factor proof, enrolment/recovery and authoritative current membership checks; privileged recovery design must be tested. |
| 4 | Independent RDS instances cost and one-account demo archive | Keep approved dedicated databases; verify exact London SKU estimate. Recommend two-account production and logically isolated archive in single demo as instructed; account-compromise and single-AZ/replica availability risk must be accepted by Chief or design adjusted. |
| 5 | Production data/entity retention, recovery/SLO and capacity | Agree per-entity periods, audit/backup retention, RPO/RTO, actual volumes. Local LP-11/12 does not set production targets. |
| 6 | AWS budget, spending caps and authorised run | NFR-15 remains open. Actual forecast and threshold/cap approval before provisioning even demo; independently confirm teardown and retained cost. |
| 7 | File validation/malware/path controls and queue/DLQ | Threat-model parsers, malformed/oversized files, ownership and idempotent retry; approve validation/scanning and job retention before implementation. |
| 8 | Partner and outbound purpose/credential contract | Preserve inbound partner scope, no real integration or live outgoing flow until Chief confirms purpose, fields and credentials. |
| 9 | IAM, Kubernetes controls and delivery pipeline | Design and verify pod identity, private control plane, network enforcement, signed images, CI checks/SBOM, protected main; cloud and app tests pending. |
| 10 | Public repository history and static showcase | No real personal/customer data or credentials in new materials; historical exposure review and recorded exception without history rewrite. Confirm hosting and privacy before static publication. |

## Prompt 05 handover (do not skip approval)

The next Security Engineer step begins after review of this architecture: scope/assets, company-ending failure, trust boundaries, classification and AI inventory, with recommended questions in rounds of 2–4. Threat analysis must cover STRIDE per DFD element and trust-boundary crossing, LINDDUN personal/simulated data, OWASP LLM Top 10 and agentic threats, MITRE ATLAS and cloud/container ATT&CK, three attack trees and feature abuse cases. Continue existing T/CH/SR/ST numbering after verifying maximum IDs, never renumber. Draft new security requirements as proposals, prevent/detect/respond tests for every must, baselines and deliberate exceptions, risk register with owner/treatment and no implied acceptance, detection/incident and AI kill-switch playbooks. Present hand-backs to Architect/Product Owner for explicit approval. Save the dated threat model under docs/security/ with an empty Chief sign-off; never mark control met without configuration/test evidence. A scan is not a penetration test. No threat model or risk decision is completed by this architecture draft.
