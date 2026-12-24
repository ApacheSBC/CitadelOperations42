# Classified data flows and trust boundaries

Version 2.0 | 24 December 2026 | KAN-11 | Status: design review.

| Version | Change |
| --- | --- |
| 1 (S2-02) | [Logical level 1 DFD](../data-flow-diagram.md), P1–P7 and D0–D5. |
| 2.0 | Add level 0 and decomposed level 2s; preserve process/store identifiers, add queue, vector and transient-context identifiers, mark all flows with classification, map boundary checks and AI risks. ADR-01–16. |

## Reading the diagrams

Red dashed outlines show trust boundaries, not claims that a deployed boundary exists. Every label contains a flow ID and the maximum data classification that may traverse that flow. Flows with request and result include the corresponding return data subject to the same maximum classification; error responses contain no protected detail. Repeated P4 response and Bedrock guard/model boxes in AI level 2 depict the same API and provider, not new services. The catalogue below is authoritative for payload/direction and intended checks. Do not interpret links to both customer handlers as one caller being able to reach both. Only one verified customer route is permitted for a protected action. Logical stores can share a drawn physical box only within the same customer; D7/D8 are separate logical tables in their corresponding dedicated RDS instances. D6S/D6N are separate queues, not a pooled job store. D9 is transient request memory, not persisted history.

| Code | Meaning | Examples |
| --- | --- | --- |
| P | Public | Approved fictional marketing pages; no customer records |
| I | Internal | Operational control state without customer payload/secrets; refusal codes |
| C | Customer confidential (existing sensitive field classification) | Fictional observations, locations, reports, source bytes, excerpts, embeddings; require owner scope |
| R | Restricted (highest) | Identity/session claims, routing or role grants, pending job identifiers, security audit, credentials, untrusted AI prompts/answers which may contain sensitive content |

Classify synthetic data as if real; never use real customer/person data. Secrets never go into the model, event bodies or diagnostic outputs. Raw tokens are never passed to Bedrock. Service identities and provider boundaries are untrusted with respect to authorisation.

## Editable diagrams

| Level | View | PNG preview | Editable source |
| --- | --- | --- | --- |
| 0 | System context with external provider | [PNG](diagrams/dfd-level-0-v2.png) | [Draw.io](diagrams/dfd-level-0-v2.drawio) |
| 1 | Application, customer stores and AI boundaries | [PNG](diagrams/dfd-level-1-v2.png) | [Draw.io](diagrams/dfd-level-1-v2.drawio) |
| 2 | AI orchestration, guarded refusal and read-only tools | [PNG](diagrams/dfd-level-2-ai-v2.png) | [Draw.io](diagrams/dfd-level-2-ai-v2.drawio) |
| 2 | Private upload, async validation and later ingestion | [PNG](diagrams/dfd-level-2-upload-v2.png) | [Draw.io](diagrams/dfd-level-2-upload-v2.drawio) |
| 2 | Identity, evidence and source-linked reports (including partner) | [PNG](diagrams/dfd-level-2-access-report-v2.png) | [Draw.io](diagrams/dfd-level-2-access-report-v2.drawio) |

![System context](diagrams/dfd-level-0-v2.png)

![Application data flows](diagrams/dfd-level-1-v2.png)

![AI assistant flow](diagrams/dfd-level-2-ai-v2.png)

## Process and boundary continuity

| ID | Responsibility | Decomposition |
| --- | --- | --- |
| P0 | Citadel system | Level 1 P1–P9 and stores |
| P1/P2 | Customer/public web and separate staff portal | B01–B05; F01–F09; staff grants distinct |
| P3 | Identity and membership validation | B02–B04; Keycloak and current authoritative state |
| P4 | Trusted authorisation and routing | B04–B12; scoped handlers with separate customer identities |
| P5 | Partner gateway | B06–B08; LP-14 contract remains gated |
| P6 | Private intake | U01–U03; D2/D4 pending state |
| P7 | AI chat service (later) | A01–A22; P7.1–P7.7 |
| P8 (new) | Bounded async validation | U04–U08 |
| P9 (new, later) | Document embedding ingestion | U09–U13; level 1 P7/P9 AI zone (distinct ingestion role) |
| D0–D5 | Existing stores | Identity/routing; Sentinel DB and files; Northstar DB and files; audit |
| D6S/D6N (new) | Separate customer queues and DLQs | R-class job metadata only |
| D7/D8 (new, later) | Independent customer pgvector indexes | In corresponding customer RDS only |
| D9 (new, later) | Transient chat request context | RAM only, no raw persisted transcript |

## Flow catalogue

### DFD level 0 | System context

| Flow | From → to | Class | Data and direction |
| --- | --- | --- | --- |
| C01 | E1 ↔ P0 | P | Public page request/result |
| C02 | E2 → P0 | R | Authentication; evidence, findings, report, upload and question |
| C03 | E3 → P0 | R | Authentication and own-customer membership operation |
| C04 | E4 → P0 | R | Authentication and permitted platform support/routing |
| C05 | E5 → P0 | R | Scoped credential and allowed report request |
| C06 | P0 → E2 | C | Authorised workspace, reports, source-linked answer or safe denial |
| C07 | P0 → E3 | R | Permitted membership metadata or safe denial |
| C08 | P0 → E4 | R | Permitted operational metadata or denial |
| C09 | P0 → E5 | C | Allowlisted report fields or denial |
| C10 | P0 → E6 | R | Minimised guarded prompt/context or embedding text; later only |
| C11 | E6 → P0 | R | Untrusted answer, guard result or embedding; later only |

### DFD level 1 | Application and customer separation

| Flow | From → to | Class | Data and direction |
| --- | --- | --- | --- |
| F01 | E1 ↔ P1 | P | Public page request/result |
| F02 | E2 ↔ P1 | R | Login; customer request/result |
| F03 | E2 ↔ P2 | R | Staff login and support result |
| F04 | P1 ↔ P3 | R | Validate session/MFA |
| F05 | P2 ↔ P3 | R | Validate staff session/MFA |
| F06 | P3 ↔ D0 | R | Identity, membership, route lookup/current state |
| F07 | P3 → P4 | R | Verified identity and current permission |
| F08 | P1 ↔ P4 | C | Requested authorised operation/result |
| F09 | P2 ↔ P4 | R | Permitted staff operation/result |
| F10 | E5 ↔ P5 | R | Scoped credential, report request/result |
| F11 | P5 → P4 | R | Verified partner grant and authorised operation |
| F12 | P4 ↔ PS | R | Integrity-protected Sentinel assertion, request/result |
| F13 | P4 ↔ PN | R | Integrity-protected Northstar assertion, request/result |
| F14 | PS ↔ D1 | C | Authorised Sentinel records/revisions/query/result |
| F15 | PN ↔ D3 | C | Authorised Northstar records/revisions/query/result |
| F16 | PS ↔ D2 | C | Authorised Sentinel file access |
| F17 | PN ↔ D4 | C | Authorised Northstar file access |
| F18 | PS ↔ P6S | C | Sentinel pending job/status |
| F19 | PN ↔ P6N | C | Northstar pending job/status |
| F20 | P6S ↔ D2 | C | Pending bytes / validated source |
| F21 | P6N ↔ D4 | C | Pending bytes / validated source |
| F22 | P4 ↔ P7 | R | Permitted question, verified caller scope or safe result |
| F23 | P7 ↔ PS | R | Sentinel reauthorised read-only retrieval/result; source revision ingestion under separately scoped writer role (later) |
| F24 | P7 ↔ PN | R | Northstar reauthorised read-only retrieval/result; source revision ingestion under separately scoped writer role (later) |
| F25 | P7 ↔ D9 | R | Transient scoped request context; no persistent conversation |
| F26 | P7 ↔ E6 | R | In-region guarded prompt, answer and embedding request/result |
| F27 | P4 → D5 | R | Minimised actor/customer/action/result JSON |
| F28 | P7 → D5 | R | Minimised AI outcome/denial JSON |
| F29 | P6S → D5 | R | Sentinel validation result metadata |
| F30 | P6N → D5 | R | Northstar validation result metadata |

### DFD level 2 | P7 AI assistance (design only)

| Flow | From → to | Class | Data and direction |
| --- | --- | --- | --- |
| A01 | P4 → A1 | R | Question, verified session and caller scope |
| A02 | A1 → A2 | R | Allowed bounded question; verified context |
| A03 | A1 → A7 | I | Invalid, revoked or over-limit request |
| A04 | A2 ↔ E6In | R | Minimised input guard request and result |
| A05 | A2 → A3 | R | Approved input; untrusted text remains data |
| A06 | A2 → A7 | I | Guard error, block or unsupported input |
| A07 | A3 ↔ D78 | C | Server-derived customer filter, allowed source revisions and query vector; results |
| A08 | A3 → A4 | C | Allowed excerpts with provenance; no model-supplied filter |
| A09 | A4 ↔ PS | R | Reauthorised caller action, resource ID, read-only result |
| A10 | A4 → A7 | I | Unapproved tool, source or wrong customer |
| A11 | A4 → A5 | C | Bounded, authorised excerpt and tool result |
| A12 | A5 ↔ D9 | R | Transient scoped request data; discard on request end |
| A13 | A5 → E6Model | R | Guarded, minimised prompt/context, direct regional model |
| A14 | E6Model → A6 | R | Untrusted candidate answer |
| A15 | A6 ↔ E6Out | R | Output guard request and result |
| A16 | A6 → A7 | I | Blocked/unfounded answer, bad citation or dependency error |
| A17 | A6 → P4R | C | Validated source-linked inert answer |
| A18 | A7 → P4R | I | Generic refusal/insufficient evidence |
| A19 | A6 → D5 | R | Metadata only: outcome, correlation, model/guard versions |
| A20 | A7 → D5 | R | Metadata-only denial/guard/limit reason |
| A21 | A3 ↔ E6Embed | R | Guarded bounded query embedding in London and returned vector |
| A22 | A5 ↔ E6Context | R | Re-guard authorised combined prompt/context before model, fail closed |

### DFD level 2 | P6 / P8 upload and later embedding ingestion

| Flow | From → to | Class | Data and direction |
| --- | --- | --- | --- |
| U01 | P4 → D2 | C | Owner-scoped bytes, private pending state |
| U02 | P4 → D1 | C | Owner/source revision pending metadata |
| U03 | P4 → Q | R | Customer job ID, source ref, integrity metadata; no file body |
| U04 | Q → P8 | R | Idempotent job delivery and bounded retry |
| U05 | P8 ↔ D2 | C | Read pending; validated promotion or reject |
| U06 | P8 → D1 | C | Owner-validated available/rejected status |
| U07 | P8 → Q | I | Failed job reference / DLQ status |
| U08 | P8 → D5 | R | Validation outcome metadata |
| U09 | P8 → P9 | C | Available approved source ref, later ingestion |
| U10 | P9 ↔ D2 | C | Recheck owning source/revision, validated bytes only |
| U11 | P9 ↔ E6 | R | Minimised source chunks, regional embedding result |
| U12 | P9 → D78 | C | Source revision, owner key, vector and expiry link |
| U13 | P9 → D5 | R | Ingestion metadata, deletion and rejection outcome |

### DFD level 2 | Identity, evidence and reporting

| Flow | From → to | Class | Data and direction |
| --- | --- | --- | --- |
| B01 | E2 ↔ P1 | R | Sign-in + evidence/report requests and response |
| B02 | P1 ↔ P3 | R | OIDC and completed MFA / session state |
| B03 | P3 ↔ D0 | R | Current membership, revocation and route lookup |
| B04 | P3 → P4 | R | Verified identity/customer/roles; never prompt/UI value |
| B05 | P1 → P4 | C | Review source, save finding and report request/result |
| B06 | E5 ↔ P5 | R | Scoped partner credential/report ID and result |
| B07 | P5 → P4 | R | Verified partner scope and report read only |
| B08 | P4 → H | R | Integrity-protected scoped assertion, one customer |
| B09 | H ↔ D1 | C | Scoped records/revision read/write; optimistic conflict checks |
| B10 | H ↔ D2 | C | Authorised source bytes |
| B11 | H → P4 | C | Result with exact source links or generic refusal |
| B12 | P4 → D5 | R | Authentication/denial/sensitive write audit before success |


## Trust boundary crossings

Every crossing below must be tested in its actual implementation. Internal same-boundary flows retain their route, classification, minimisation and audit contracts.

| Boundary | Flow IDs | Expected checks / fail behaviour |
| --- | --- | --- |
| Public/internet to application | C01–C09, F01–F03, F10, B01/B06 | TLS, WAF/limits, Keycloak MFA for humans, checked partner contract; no unauthenticated protected data or informative error |
| Browser/customer/staff surfaces to identity and routing | F04–F09, F11, B02–B05/B07 | Trusted token/session verification, current membership and revocation, strict audience/CSRF, no staff-to-content grant; refuse wrong or missing role/route |
| Shared app to individual customer boundary | F12–F21, B08–B11, U01–U06 | Short-lived scoped internal assertion; receiving service rechecks action/object/customer, credentials and IAM scoped to exactly one owner; independent RDS, S3 and queue; no fallback to another route |
| Queue worker and pending store | U03–U08, F18–F21, F29/F30 | Validate message schema and immutable owner/source ref against current store; least privilege, bounded parse/isolation/retry, quarantine and DLQ, idempotency; fail closed |
| Application to AI zone | F22/F25, A01–A06, A12 | Same verified MFA/session/current member and constraints, server derives caller customer, input guard, no model prompt authority, transient context discarded |
| AI to authorisation/retrieval/tools | F23/F24, A07–A11 | Only corresponding customer-local worker and DB role, server-mandated customer/source revision filters on every query, permission recheck every read; token context remains within trusted services; deny unsupported tool |
| AI to Bedrock | C10/C11, F26, A04/A13–A15/A21/A22 | Private endpoint, exact direct in-region model and guardrail version, minimised authorised context; no cross-region profile/fallback, fail closed on guard, endpoint or provider failure |
| Document ingestion to AI/embedding | U09–U13 | Validated available source/revision, customer/source classification and approval; treat document instructions as data; no unauthorized egress; vector inherits source owner/classification; removal and expiry cascade |
| AI to caller | A17/A18, F22, C06 | Output guard, safe plain-text rendering, evidence/citation validation; do not execute model output; refusal no protected details, no reliance on refusal by model |
| Services to audit archive | F27–F30, A19/A20, U08/U13, B12 | Restricted event schema and integrity, no raw prompts/tokens/file bodies, separate permissions; fail sensitive writes closed on loss of required capture, alert/incident response |
| Archive account administrative boundary (production) | Runtime R19/R20 | Cross-account scoped delivery role only; independent log reader/keys/retention. Demo one account has logical isolation, residual account-level risk pending founder decision. |

## AI level 2 risk mapping

Technique labels reference [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/). They identify threat-model inputs, not evidence that the risks have been eliminated.

| AI stage | Flow IDs | Design control | Relevant LLM risks |
| --- | --- | --- | --- |
| P7.1 verify | A01–A03 | Token and complete MFA, current member, server scope, request/cost bounds | LLM02 Sensitive Information Disclosure, LLM06 Excessive Agency, LLM10 Unbounded Consumption |
| P7.2 input/client and retrieved context | A04–A06 | Input guard, data minimisation and untrusted text; guard errors deny; malicious documents never grant rights | LLM01 Prompt Injection, LLM02, LLM04 Data and Model Poisoning |
| P7.3 retrieval | A07/A08/A21 | Verified customer filter set server-side, approved revision/ACL/expiry; separated indexes | LLM02, LLM04, LLM08 Vector and Embedding Weaknesses |
| P7.4 tools | A09–A11 | Only allowlisted read-only actions; tool service reauthorises real caller and resource; no arbitrary URLs/commands or state writes | LLM01, LLM06, LLM08 |
| P7.5 bounded model context | A12/A13/A22 | Minimal request, no secrets/authorisation in system prompt, direct London endpoint, approved model/version and caps; re-guard combined retrieval/tool context before call | LLM01, LLM02, LLM03 Supply Chain, LLM07 System Prompt Leakage, LLM10 |
| P7.6 output | A14–A17 | Guard answer, deterministic citation/ownership and safe output schema/rendering, insufficient-evidence response | LLM02, LLM05 Improper Output Handling, LLM09 Misinformation |
| P7.7 refusal, audit, transient memory | A18–A20 | Application denies before model call where appropriate; restricted audit, no transcript or prompt contents; discard transient context | LLM02, LLM07, LLM10 |
| P9 ingestion | U09–U13 | Validated source revision, provenance, controlled chunking, segregated index, expiry and poisoning evals | LLM01, LLM04, LLM08 |

Embeddings for the query are generated only in the same allowlisted London regional service, after input guards and limits; no credentials or other customer's content in the embedding request. No automatic AI retries, state-changing tools, persistent memory, connection store, streaming or live feed. Source retrieval is deterministic and server-scoped before model context; all candidate output remains untrusted even when guards pass.
