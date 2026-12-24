# Citadel Operations — Security Engineer securing approach

Fictional company for training purposes.
Date: 24 December 2026. Status: security recommendations for founder review.
Inputs: Requirements v2 and ../architecture/architect-response-v2.md.
Detailed findings, controls and planned checks: security-review-v2.md, CH-01–14,
SR-01–24 and ST-01–24. No control is implemented or test executed by this record.

## Responsibility

The Security Engineer recommends how to secure the Architect's proposed design
and identifies necessary design/requirement changes. The Architect addresses
technical integration. The Product Owner records agreed requirement changes and
business effects; it does not choose MFA, encryption, key management or risk
acceptance. The founder is the accountable Security Engineer and retains sign-off.

## Where security applies to the design

| Architect area | Security Engineer recommendation and location | Necessary change / check | Traceability |
| --- | --- | --- | --- |
| AR-01 Identity/membership | Require approved authentication strength; recommend MFA for both administrator roles. Protect recovery and sensitive changes; validate caller context at trusted services. | Complete recovery/step-up and session/revocation contracts before their acceptance. Test required versus insufficient authority. | CH-01/02; SR/ST-01–04; SNFR-01/02 |
| AR-02 API/customer data | Resolve customer resources only from verified membership; enforce object/action/field access in the service/data boundary, including actual worker/cache/search paths. | Deny missing/invalid mapping; no other-customer fallback. Reject prohibited field changes and validate query/output handling. | CH-02/03/05; SR/ST-05/07/08/10 |
| AR-03 Record/source model | Derive owner/author context from trusted services; preserve provenance and apply scoped data/service privileges. Protect stored content and its connection paths. | Enforce ownership and permitted metadata changes; distinguish untrusted source content from trusted attribution. | CH-05/06/12; SR/ST-05/07/10–13/23 |
| AR-04 File intake | Keep private pending objects inaccessible to analysis/AI until required checks complete. Constrain parser permissions, outbound access and workload to approved needs. | Define checks for actual formats, safe rejection/cleanup and authorised download/preview. Any delegated grants need scope/lifetime/revocation treatment. | CH-02/04/08; SR/ST-06/09/10/15 |
| AR-05 Findings/reports | Authorise every source/version/amendment path, protect history and encode/validate actual display/export formats. | No silent overwrite, forged author/source or cross-customer version reference. No new signature/approval system assumed. | CH-03/12; SR/ST-05/07/13/23 |
| AR-06 Administration | Apply privileged authentication and operation checks at admin APIs; separately restrict routing/configuration writes and service credentials. | Platform administration grants no implicit content access. Sensitive changes need required audit and revocation effects. | CH-01/02/05/07; SR/ST-01–05/08/10/13/14 |
| AR-07 AI adapter, if included | Keep retrieval permissions outside model control; scope actual indexes/cache/history, minimise context and verify provider processing. Treat retrieved/model text as untrusted. | Add intake/output evaluation and change gates; no unapproved tools/actions. Define bounded use and insufficient-evidence behaviour. | CH-08/10/11; SR/ST-19–22; SNFR-06 |
| AR-08 Partner API, if included | Verify client and customer scope before shared application operations; reject revoked/over-scoped credentials and validate schema/resource bounds. | Explicit integration contract and limits; no unscoped alternate data path. | CH-02/08; SR/ST-03–05/07/12/15 |
| AR-09 Audit/failure | Restrict audit readers/writers, minimise event content and protect evidence against unauthorised alteration. Define essential signals and response. | Specify safe failure by operation; no blanket fail-open permission, no raw-document/prompt logging by default. | CH-07; SR/ST-12–14; SNFR-05 |
| AR-10 Recovery/delivery | Protect key/secret and recovery privileges separately from ordinary application access. Use reviewed build/dependency/configuration changes and risk-based maintenance. | Test restore ownership/history/deletion; define environment authority, workload/cost limits and vulnerability response. | CH-05/06/08/09/13/14; SR/ST-10–18/24; SNFR-03–06 |

## Security decisions and design feedback

The controls above are the Security Engineer's recommendations, not Product Owner
choices. Exact numerical targets, authentication methods, recovery authorities,
key ownership, response deadlines and residual-risk acceptance are still proposed
or Open where not agreed. Give the founder a concrete recommendation and its
consequences before asking for a decision; do not move technical choices to the
Product Owner or label a missing business answer as a substitute for analysis.

If a safeguard changes a flow, service privilege, store or user interaction, the
Architect must show that integration and any trade-off before the design is
claimed complete. The Product Owner then updates the documented requirements
when authorised, preserving specialist attribution and stable identifiers.

Existing source-version and permission clauses in v2 are retained. The purpose
is to secure the intended workflow, not add unrelated capabilities or paperwork.

## Limits and status

This maps the security review's recommendations to the new logical architecture
response. Detailed/current DFDs, actual services/settings, exact privileges and
policy values remain unverified. It is not a full component/flow threat model,
independent review, test run, sign-off or approval to implement. Nothing was
silently removed from v2 or declared mitigated. Existing v1/v2 remain unchanged.
