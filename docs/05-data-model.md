# Citadel Operations — logical data model

Revision S3-01, 24 December 2026. Original homework model preserved. Change history: link the Architecture v2 data entity supplement and apply a neutral diagram palette.
See [v2 data entity catalogue](architecture/v2/data-entity-catalogue.md) for deployment, queue and customer-local AI vector entities.
Status: founder-approved logical design on 24 December 2026, following Architect
modelling and Security Engineer ownership/sensitivity checks; detailed physical
implementation and actual tests remain separate. This is not SQL, a migration, a
created database, a new product feature or the Session 3 threat model.

Sources: [01-product.md](01-product.md), [03-requirements.md](03-requirements.md)
(DR-01–05, FR-01–23 and approved LP-01–15), [04-architecture.md](04-architecture.md)
and [Architect response](architecture/architect-response-v2.md) AR-01–10.
Existing Jira: KAN-20/21 for stores, KAN-18 for access/provenance, KAN-16/17 for
identity/admin, KAN-19 for partners, KAN-22 for AI. No new feature tickets needed.

## Storage boundary — the existing separation decision remains

One shared application serves two separate customer databases and private file
stores: Sentinel Defence Systems and Northstar Oil & Gas. Panels C–F below are
instantiated separately in EACH customer database. They are not shared customer
content tables distinguished only by an organisation filter.

Panels A/B describe minimal shared identity, membership and trusted resource-routing
metadata already required by AR-01/02/06. Shared metadata is still sensitive and
requires restricted administration. It contains no observations, document bodies,
findings, report bodies or plaintext credentials. Exact physical identity-service
storage remains an implementation choice; the logical authority relationships
must hold whether a maintained identity provider or application-owned metadata is used.

The shared ORGANISATION registry and each database's local ORGANISATION row share
one immutable customer ID. Each customer database contains only its own root row;
all customer-owned tables link to that local root. A registry route must match
the actual database/file-store owner. These are separate records/constraints,
not a foreign key spanning independent databases. A wrong or missing route denies
access rather than falling back to another customer's database.

## Legend and limits

- PK: primary identifier; FK: relationship to a parent in the same store; UK: unique.
- S: sensitive field, including identifiers/metadata that reveal ownership, activity,
  location or access. Classification is conservative even with fictional fixtures.
  Every displayed customer field is marked S. The only public data is separately
  approved fictional website information; no CMS database is introduced here.
- Types are logical hints, not final PostgreSQL types, lengths, indexes or DDL.
- Repeated entity boxes across panels are the SAME logical table within that plane.
  Panels are split for readability; no diagram contains more than five entities.
- Account references in customer content are opaque trusted references to shared
  identity, not cross-database FKs. They do not prove current permission by themselves.
- No password, MFA secret, raw invitation/session token, partner credential value,
  full AI prompt, conversation history or persistent model memory is stored here.
  Identity/credential storage belongs to the later selected maintained mechanism.

## A — shared identity and customer membership

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
erDiagram
  ORGANISATION {
    uuid organisation_id PK "S; immutable customer identity"
    string name "S; internal tenant directory name"
    string status "S; active suspended or expired"
    datetime dataset_expires_at "S; current synthetic dataset expiry"
  }
  ACCOUNT {
    uuid account_id PK "S; stable application identity"
    string identity_subject UK "S; external identity reference not a credential"
    string status "S; enabled or disabled"
    int authorisation_epoch "S; current access-change marker"
  }
  MEMBERSHIP {
    uuid membership_id PK "S"
    uuid organisation_id FK "S; trusted customer binding"
    uuid account_id FK "S"
    string status "S; current membership state"
    int record_version "S; concurrency check"
  }
  ROLE_ASSIGNMENT {
    uuid assignment_id PK "S"
    uuid organisation_id FK "S"
    uuid membership_id FK "S; same organisation"
    string role_code "S; Analyst or CustomerAdministrator"
  }
  INVITATION {
    uuid invitation_id PK "S"
    uuid organisation_id FK "S"
    string provider_invite_ref "S; opaque handle not raw token"
    string requested_role "S; authorised customer role only"
    datetime expires_at "S; 24 hours under LP-05"
    datetime consumed_at "S; nullable until used"
    string status "S; pending consumed revoked or expired"
  }
  ORGANISATION ||..o{ MEMBERSHIP : owns
  ACCOUNT ||..o{ MEMBERSHIP : holds
  ORGANISATION ||..o{ ROLE_ASSIGNMENT : owns
  MEMBERSHIP ||..o{ ROLE_ASSIGNMENT : permits
  ORGANISATION ||..o{ INVITATION : issues
```

A membership can have explicit Analyst and/or Customer Administrator role assignments. A customer admin gains content access only through a separate Analyst grant. Invitation references are opaque; activation must validate the provider-side single-use/expiry/revocation state, not trust the handle alone.

## B — shared routing and platform grants

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
erDiagram
  ORGANISATION {
    uuid organisation_id PK "S; immutable customer identity"
    string name "S; internal tenant directory name"
    string status "S; active suspended or expired"
    datetime dataset_expires_at "S; current synthetic dataset expiry"
  }
  RESOURCE_ROUTE {
    uuid organisation_id PK, FK "S; same customer as resource owner"
    string database_handle "S; trusted opaque route not credentials"
    string file_store_handle "S; distinct private customer store"
    string status "S; pending or validated active route"
    int route_version "S; controlled routing change"
  }
  ACCOUNT {
    uuid account_id PK "S; stable application identity"
    string identity_subject UK "S; external identity reference not a credential"
    string status "S; enabled or disabled"
    int authorisation_epoch "S; current access-change marker"
  }
  PLATFORM_GRANT {
    uuid platform_grant_id PK "S"
    uuid account_id FK "S"
    string role_code "S; PlatformAdministrator only"
    string status "S; not a customer content grant"
  }
  ORGANISATION ||..o| RESOURCE_ROUTE : routes
  ACCOUNT ||..o{ PLATFORM_GRANT : holds
```

A pending organisation need not yet have an active route; at most one current validated route is used. Platform grants have no organisation FK because they confer a global operational role, not ownership of customer content. Shared pre-routing audit events may have no known customer; those events must not be copied into an arbitrary customer store.

## C — customer sources and observations

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
erDiagram
  ORGANISATION {
    uuid organisation_id PK "S; immutable customer identity"
    string name "S; internal tenant directory name"
    string status "S; active suspended or expired"
    datetime dataset_expires_at "S; current synthetic dataset expiry"
  }
  SOURCE {
    uuid source_id PK "S"
    uuid organisation_id FK "S"
    string source_label "S; analyst-visible provenance"
    string created_by_account_ref "S; trusted external account reference"
    datetime created_at "S"
  }
  SOURCE_REVISION {
    uuid source_revision_id PK "S"
    uuid organisation_id FK "S"
    uuid source_id FK "S; same organisation"
    int revision_number "S; unique within source"
    string source_kind "S; file or manually supplied structured evidence"
    string object_ref "S; private customer object reference; null for structured evidence"
    json structured_snapshot "S; immutable supplied evidence; null for file source"
    string media_type "S; file sources only; PDF JPEG or PNG after validation"
    int size_bytes "S; file sources only; at most 10 MiB under LP-06"
    string validation_state "S; pending available rejected or expired"
    datetime ingested_at "S"
  }
  OBSERVATION {
    uuid observation_id PK "S"
    uuid organisation_id FK "S"
    uuid source_revision_id FK "S; available same-customer source"
    datetime observed_at "S; nullable when missing"
    string location_reference "S; supplied asset or location label"
    string observation_text "S; customer evidence"
    datetime ingested_at "S"
  }
  ORGANISATION ||..o{ SOURCE : owns
  ORGANISATION ||..o{ SOURCE_REVISION : owns
  ORGANISATION ||..o{ OBSERVATION : owns
  SOURCE ||..o{ SOURCE_REVISION : versions
  SOURCE_REVISION ||..o{ OBSERVATION : supports
```

For file evidence, SOURCE_REVISION points to bytes in that customer’s separate private file store. For manually supplied structured evidence, it holds an immutable structured snapshot instead; no file upload is required just to create an observation. Exactly one approved evidence representation applies to a revision. Pending/rejected revisions are not readable for analysis or AI. Once available and cited, a changed source creates a new revision; existing citations are not silently retargeted. Observation time can be missing and must be displayed as missing rather than inferred.

## D — customer findings and source provenance

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
erDiagram
  ORGANISATION {
    uuid organisation_id PK "S; immutable customer identity"
    string name "S; internal tenant directory name"
    string status "S; active suspended or expired"
    datetime dataset_expires_at "S; current synthetic dataset expiry"
  }
  FINDING {
    uuid finding_id PK "S"
    uuid organisation_id FK "S"
    string created_by_account_ref "S; trusted author reference"
    int record_version "S; reject stale updates"
  }
  FINDING_REVISION {
    uuid finding_revision_id PK "S"
    uuid organisation_id FK "S"
    uuid finding_id FK "S; same organisation"
    uuid source_revision_id FK "S; exact supporting source revision"
    uuid observation_id FK "S; optional related observation"
    int revision_number "S; unique within finding"
    string finding_text "S; analyst content"
    string author_account_ref "S; trusted author"
    datetime saved_at "S"
  }
  SOURCE_REVISION {
    uuid source_revision_id PK "S"
    uuid organisation_id FK "S"
    uuid source_id FK "S; same organisation"
    int revision_number "S; unique within source"
    string source_kind "S; file or manually supplied structured evidence"
    string object_ref "S; private customer object reference; null for structured evidence"
    json structured_snapshot "S; immutable supplied evidence; null for file source"
    string media_type "S; file sources only; PDF JPEG or PNG after validation"
    int size_bytes "S; file sources only; at most 10 MiB under LP-06"
    string validation_state "S; pending available rejected or expired"
    datetime ingested_at "S"
  }
  OBSERVATION {
    uuid observation_id PK "S"
    uuid organisation_id FK "S"
    uuid source_revision_id FK "S; available same-customer source"
    datetime observed_at "S; nullable when missing"
    string location_reference "S; supplied asset or location label"
    string observation_text "S; customer evidence"
    datetime ingested_at "S"
  }
  ORGANISATION ||..o{ FINDING : owns
  ORGANISATION ||..o{ FINDING_REVISION : owns
  ORGANISATION ||..o{ SOURCE_REVISION : owns
  ORGANISATION ||..o{ OBSERVATION : owns
  FINDING ||..o{ FINDING_REVISION : versions
  SOURCE_REVISION ||..o{ FINDING_REVISION : supports
  OBSERVATION |o..o{ FINDING_REVISION : contextualises
```

A finding revision always cites an available own-customer source revision; an observation reference is optional. When an observation is included, it and the cited source must be consistent. LP-01 allows amendment of the analyst’s own work; prior revisions remain attributable.

## E — customer report revisions and evidence

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
erDiagram
  ORGANISATION {
    uuid organisation_id PK "S; immutable customer identity"
    string name "S; internal tenant directory name"
    string status "S; active suspended or expired"
    datetime dataset_expires_at "S; current synthetic dataset expiry"
  }
  REPORT {
    uuid report_id PK "S"
    uuid organisation_id FK "S"
    string created_by_account_ref "S"
    int record_version "S; reject stale updates"
  }
  REPORT_REVISION {
    uuid report_revision_id PK "S"
    uuid organisation_id FK "S"
    uuid report_id FK "S; same organisation"
    int revision_number "S; unique within report"
    string title "S; report content"
    string body "S; report content"
    string author_account_ref "S; trusted author"
    datetime saved_at "S"
  }
  REPORT_EVIDENCE {
    uuid evidence_link_id PK "S"
    uuid organisation_id FK "S"
    uuid report_revision_id FK "S; fixed report revision"
    uuid finding_revision_id FK "S; fixed finding and source evidence"
  }
  FINDING_REVISION {
    uuid finding_revision_id PK "S"
    uuid organisation_id FK "S"
    uuid finding_id FK "S; same organisation"
    uuid source_revision_id FK "S; exact supporting source revision"
    uuid observation_id FK "S; optional related observation"
    int revision_number "S; unique within finding"
    string finding_text "S; analyst content"
    string author_account_ref "S; trusted author"
    datetime saved_at "S"
  }
  ORGANISATION ||..o{ REPORT : owns
  ORGANISATION ||..o{ REPORT_REVISION : owns
  ORGANISATION ||..o{ REPORT_EVIDENCE : owns
  ORGANISATION ||..o{ FINDING_REVISION : owns
  REPORT ||..o{ REPORT_REVISION : versions
  REPORT_REVISION ||..o{ REPORT_EVIDENCE : cites
  FINDING_REVISION ||..o{ REPORT_EVIDENCE : supports
```

REPORT_EVIDENCE resolves the many-to-many link between exact report and finding revisions. The finding revision links to the exact source revision in panel D. This preserves report → finding revision → source revision provenance without copying source bodies into join tables. No formal report-approval workflow, export format or permanent retention is added.

## F — customer partner grants and restricted events

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
erDiagram
  ORGANISATION {
    uuid organisation_id PK "S; immutable customer identity"
    string name "S; internal tenant directory name"
    string status "S; active suspended or expired"
    datetime dataset_expires_at "S; current synthetic dataset expiry"
  }
  PARTNER_CLIENT {
    uuid partner_client_id PK "S"
    uuid organisation_id FK "S; fixed customer scope"
    string principal_ref "S; approved external principal"
    string credential_handle "S; no credential value"
    string status "S; current active or revoked state"
  }
  PARTNER_REPORT_GRANT {
    uuid grant_id PK "S"
    uuid organisation_id FK "S"
    uuid partner_client_id FK "S; same organisation"
    uuid report_id FK "S; explicitly allowlisted report"
    string read_field_profile_ref "S; accepted field allowlist"
    string status "S; active or revoked"
  }
  REPORT {
    uuid report_id PK "S"
    uuid organisation_id FK "S"
    string created_by_account_ref "S"
    int record_version "S; reject stale updates"
  }
  AUDIT_EVENT {
    uuid event_id PK "S; event identity"
    uuid organisation_id FK "S; required in customer store; nullable only for pre-routing shared events"
    string actor_ref "S; trusted subject or anonymous marker"
    string event_type "S"
    string action "S"
    string target_ref "S; minimised reference not content"
    string result "S"
    datetime occurred_at "S; UTC"
    string correlation_ref "S; restricted operational linkage"
  }
  ORGANISATION ||..o{ PARTNER_CLIENT : scopes
  ORGANISATION ||..o{ PARTNER_REPORT_GRANT : owns
  ORGANISATION ||..o{ REPORT : owns
  ORGANISATION ||..o{ AUDIT_EVENT : scopes
  PARTNER_CLIENT ||..o{ PARTNER_REPORT_GRANT : receives
  REPORT ||..o{ PARTNER_REPORT_GRANT : allows
```

Partner grants allow only the approved report-ID and field scope; the actual purpose, credential mechanism and accepted limits remain a before-implementation gate. AUDIT_EVENT stores minimised metadata, not report/document/prompt bodies. Customer events require the local organisation FK. Unknown-customer login events belong to restricted shared event storage using the same logical event fields, with a nullable organisation reference there only. Actual event storage service remains unselected.

## Required ownership and integrity constraints — design, not implemented proof

1. In every customer store, bind the ORGANISATION root to the immutable owner of
   that database and private file store. Do not insert Northstar content into the
   Sentinel store, even with an apparently valid object ID. Store identity must be
   checked independently of a user-supplied organisation value.
2. Every customer-owned row has a non-null organisation_id referencing its local
   ORGANISATION. Every association (source/revision, finding, report evidence,
   partner grant and event) preserves that same organisation. Use organisation-
   qualified reference constraints for related rows; an ordinary ID-only FK does
   not establish all of this by itself. Shared membership/invitation/route rows
   also reference their shared ORGANISATION root.
3. Where an entity uses an independent primary ID, make the (organisation_id, ID)
   parent key available for same-organisation relationship checks. Revision numbers
   are unique within their own source/finding/report, not globally unique. Prevent
   duplicate membership/role and partner/report grant pairs.
4. ACCOUNT and PLATFORM_GRANT are shared global identity/role metadata, not customer
   content tables. An account's role is checked through current trusted membership
   or explicit platform grant. No cross-database FK or model-generated authorisation
   claim substitutes for those checks. Do not allow arbitrary customer relabelling.
5. Author/customer/time and source links are set or validated by trusted services.
   A stale record_version cannot silently overwrite a finding/report/membership
   update. LP-02's final-active-administrator check must be safe under concurrent
   role removal; the ER relationship alone cannot enforce that business rule.
6. Existing report evidence keeps exact revision references until the approved
   whole-dataset expiry/reset. Revisions used by reports are not individually
   deleted behind those reports. LP-11 expires the synthetic dataset together;
   minimised audit and backup lifetimes are handled separately. Retain the minimal
   organisation root/expiry metadata needed for those checks; dataset expiry does
   not silently cascade-delete audit history still within its approved lifetime.
7. Restores reapply CURRENT authority/routing and dataset-expiry policy before
   access resumes. An expired dataset or revoked membership cannot be resurrected
   simply because an older backup contains an earlier status or expiry date.
8. File-store references are not public URLs or access grants. Retrieval checks
   trusted caller/customer/action, source availability and current expiry before
   serving bytes or putting excerpts into a Bedrock request. An allowlisted report
   ID is not a partner database connection or general source-file permission.

## AI and derived data — deliberately no extra storage feature

The approved AI flow is bounded/read-only and has no persistent conversation or
model-memory requirement. Retrieval uses authorised source revisions and transient
request context. No vector database, embeddings table or document-index service is
introduced for the homework. If a later justified implementation retains an index,
cache or extraction, it must inherit customer/source revision/expiry/permission
boundaries under FR-19 and SR-19; it cannot be enabled as unowned shared content.
Only minimised outcome metadata may reach AUDIT_EVENT under LP-12.

## Planned model/ownership verification — all NOT RUN

| Check | Synthetic fixture and operation | Required result / evidence |
| --- | --- | --- |
| DM-01 — root/route | Create separate A/B fixture stores with distinct owner roots but intentionally matching local observation/report IDs. Attempt wrong-owner insertion and wrong-resource routing. | Reject mismatched ownership; an A request never reads/writes B. Record route binding, store selected and allowed/denied result. DR-01/02; SR-05; KAN-20/18. |
| DM-02 — orphan/cross-owner links | Attempt missing organisation and missing/wrong-owner source, finding, report-evidence or partner-grant references. | Reject all orphan/mismatched links; valid same-customer references work. Retain constraint/access-layer evidence. DR-01–04; KAN-20/21/18. |
| DM-03 — stable evidence | Save report revision R1 citing finding/source revisions F1/S1; create F2/S2 and retrieve R1. | R1 still identifies F1/S1; amendments are visible and do not rewrite old evidence. FR-16/17; SR-23; KAN-45/46/18. |
| DM-04 — authority/concurrency | Disable membership, remove a role, submit stale row versions and concurrently try removing the final administrator. | Next protected request denies removed rights; stale changes do not silently overwrite; one active administrator remains. FR-14/15/17; LP-02/05; KAN-43/44/46. |
| DM-05 — file/provider boundary | Use pending/rejected/expired A/B source revisions and private file references in normal downloads and AI context preparation. | No unavailable or wrong-customer bytes/excerpts reach the user/model; permitted validated own-customer source still works. FR-06/18/20; SR-06/09/19; KAN-21/22. |
| DM-06 — expiry/restore | Expire a synthetic dataset, restore an older backup into isolation, then apply current routing/expiry/membership policy before access. | Expired/deleted content remains unavailable; ownership/report references stay coherent; audit/backups follow their separate approved lifetimes. FR-19; LP-11/12; KAN-48/20/21. |
| DM-07 — audit minimisation | Trigger selected allowed/denied events with synthetic credential/body markers; attempt unauthorised event reads/changes. | Parseable approved event fields without raw body/secret markers; restricted reads and integrity controls verified. NFR-17; SR-12/13; KAN-18. |
| DM-08 — partner allowlist | Configure a fictional client with one allowed report, then request unlisted/other-customer reports, extra fields and revoked credentials. | Only accepted ID/field/customer scope succeeds; revocation blocks the next call; no direct data-store access. LP-14; KAN-19/38/50. |

These are future implementation checks, not SQL or assertions that constraints
already exist. The homework verification checks the design/source coverage and
Mermaid grammar; it does not execute application/security tests or STRIDE.

## Review and next-session boundary

The Product Owner adds no features here. The Architect proposes the entities and
relationships required by existing DR/FR outcomes; Security Engineer checks owner,
reference, provenance, authority and lifecycle controls above. Founder approved this logical homework model on 24 December 2026 and retains
all later implementation/risk decisions. Identity/model/provider/partner implementation contracts remain gated;
cloud spending and outbound integration remain deferred. Session 3 begins with
STRIDE on the architecture, then only separately authorised implementation.

Mermaid syntax reference: https://mermaid.js.org/syntax/entityRelationshipDiagram.html
(primary documentation consulted for ER keys, attributes and cardinality syntax).

## Render verification — 24 December 2026

All six ER panels rendered successfully on GitHub, with sensitive-field comments
and evidence-link entities present and no Mermaid error. This is documentation
verification only; the DM-01–08 application/model checks remain planned/not run.
