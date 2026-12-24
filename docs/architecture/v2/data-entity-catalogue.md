# Data entity catalogue and lifecycle

Version 2.1 | 24 December 2026 | Status: reviewed design extension to [logical data model](../../05-data-model.md).

| Version | Change |
| --- | --- |
| 2.0 | Preserve approved logical entities and relationships, map physical ownership and classifications, add bounded queue/index/transient request entities; no persistent chat history or live-connection entity. ADR-04–11, ADR-14. |
| 2.1 | Record Chief-approved 30-day minimised demo audit retention and no persistent conversations; production retention remains open. ADR-09/14. |

The approved v1 logical model remains authoritative for existing fields, primary keys and relationships. This is its deployment/AI supplement, not DDL. Each customer record has the immutable `organisation_id` as customer key; record/source/report references remain customer-qualified within the corresponding database. Restricted identity/routing database contains no customer evidence. Separate Keycloak database contains credential/MFA material under the identity service's access boundary, not the application registry. All user data is simulated; apply the same classification and controls.

| Entity family (existing unless marked new) | Owner / location | Classification | Customer key | Retention and deletion |
| --- | --- | --- | --- | --- |
| ACCOUNT, PLATFORM_GRANT, identity session/credential state (physical Keycloak state new) | Identity service; platform RDS, separate logical DB | R | Trusted account ID; customer memberships in registry, platform-only grants explicit | Production account/session/recovery and credential lifecycle TBD. LP-05 approved idle 30 min, absolute 8 h; next-request revocation. No token material in app/audit. |
| ORGANISATION, MEMBERSHIP, INVITATION, customer resource route | Platform registry, authorised administration only | R | Immutable organisation_id; scoped account/membership | Production retention TBD; demo/local 30-day synthetic dataset; LP-05 invitation expires 24 h, single use; revoke on removal. Minimal expiry/root evidence under policy. |
| Customer-local ORGANISATION, location/asset, observation | Owning customer RDS | C | organisation_id | Production record/expiry TBD; local synthetic dataset 30 days, demo expiry no later than end of authorised run. |
| Source and source revision; imagery/document metadata, source bytes | Owning RDS + private S3 | C | organisation_id and immutable source/revision refs | Same dataset lifecycle; protect historical report links, expire/deletion includes bytes, versions and derived copies. |
| Finding/revision, report/revision, report evidence | Owning RDS | C | organisation_id + exact source/finding/revision references | Production retention TBD; local 30-day whole-dataset policy; no independent deletion breaking retained source-linked report. |
| Partner grant/report entitlement | Owning registry/DB as approved contract; no direct store access | R | organisation_id and approved report ID/role | Expire/revoke on current grant; precise credential lifecycle TBD; no raw partner token persisted in app logs. |
| AUDIT_EVENT and archive records D5 | Security reviewer only; restricted event store/archive | R | organisation_id where known; null for anonymous no-customer event | LP-11: local minimised audit 30 days; confirmed demo maximum 30 days, retained outside teardown with no customer content; cost still to review; production retention TBD; no raw transcripts, credentials or body data; tamper-protected. |
| Recovery copies and key metadata | Recovery operators, isolated backup and key boundary | R | Owner-associated copy/backup identifiers | LP-11: local backup seven days; demo proposed no retained customer snapshot after approved teardown; production backup retention/RPO/RTO TBD. Reapply current access and expiry before restored service. |
| D6S/D6N queue job / DLQ (new) | Per-customer file worker and queue | R | Owner-scoped job ID + organisation_id + exact source revision | Proposed shortest feasible bounded processing window; DLQ disposition and exact TTL TBD. No bytes or tokens in message. Delete expired/rejected/duplicate job refs safely. |
| D7/D8 document chunk, vector, index metadata (new, later) | Owning customer RDS pgvector; scoped ingestion/retrieval roles | C (same as source) | organisation_id, source_id, immutable source_revision | Inherit source expiry; remove on source revoke/delete/reset, reindex only approved versions; prove no result from expired or revoked revisions. No global embedding corpus. |
| D9 chat request context and tool results (new, later) | Owning chat worker request memory | R | Verified caller + organisation_id, request correlation | Transient, discard on completion/error/revocation; no persistent chat conversation/history. LP-13 30-second timeout, no automatic retry; retention of any future conversational memory requires founder decision. |
| AI outcome event (new event type in D5, later) | Security reviewer/archive | R | organisation_id, actor reference, correlation, model/guard version, outcome and bounded usage | Audit retention policy; do not store raw questions/answers, retrieved text, tool outputs or credentials in logs. |
| Live-update connection/subscription | Not selected | N/A | N/A | No live feature requirement or connection store under ADR-08. If later approved, define owner and expiry before design. |

## Questions before implementation

1. Production customer/source/revision and personal identity data retention (and any deletion hold) are not agreed. Owner: Chief / Product Owner, with Security Engineer challenge. Recommend explicitly scoped periods by data purpose rather than permanent retention.
2. Production audit, backups, RPO/RTO and demo retained-audit/backup exceptions are not agreed. Demo minimised audit retention maximum 30 days is confirmed; recommend production finite purpose-based periods and verified deletion/restore criteria. Preserve investigation evidence without retaining customer contents after demo.
3. Precise queue/DLQ TTL and failure/recovery retention remain design settings to approve with worker acceptance. No assumption of permanent failed-job history.
4. No persistent chat history is confirmed for the future assistant; reauthorised read-only lookup and fail-closed checks required. Confirm any future need before adding a conversation store.
