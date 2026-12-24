# Deployment profiles and demo operation

Version 2.1 | 24 December 2026 | Status: reviewed design, proposed configuration and estimates; nothing deployed.

| Version | Change |
| --- | --- |
| 2.0 | Introduce one production design, on-demand demo, static showcase and local learning profile. ADR-02/05/08/11/14–16. |
| 2.1 | Record Chief-approved separate production log archive, 30-day minimised demo audit survival, and open run-specific demo risk. ADR-14. |

![One architecture and deployment profiles](diagrams/deployment-profiles-v2.png)

[Editable source](diagrams/deployment-profiles-v2.drawio)

## Deployment profiles

All active protected functions must enforce equivalent security requirements and tests: Keycloak MFA and revocation, verified caller/customer/role, data-layer isolation, encryption, safe file intake, restricted audit, least privilege and secrets. No demo-auth bypass, broad demo IAM role, shared customer DB, public customer storage or disabled guardrail. Production/demo share Terraform modules, app artefacts and security policy. Local uses the same application and Keycloak policy with offline adapters; it cannot prove AWS-specific IAM, endpoints, KMS or account separation. Showcase contains ONLY public synthetic content; no live auth/data/API/AI feature to weaken or bypass.

| Setting | Production (documented) | Demo (on demand) | Why demo differs / risk decision |
| --- | --- | --- | --- |
| Region | eu-west-2 | Same | No residency exception |
| Accounts / log archive | Workload and separate log-archive account (confirmed) | One demo account; distinct archive role, protected bucket/key, no app write/delete privilege except event delivery | Lower account management burden. Account compromise/isolation is not identical; residual risk requires explicit founder acceptance before run. If unacceptable use separate log account for demo; never silently disable evidence protection. |
| EKS cluster / API | One private API cluster, multiple AZ node group | Same EKS modules/private access; standard-supported version, smallest validated EC2 node capacity | Lower costs. Fewer replicas/nodes reduce availability; no change to identity, isolation or network policy. |
| FastAPI / Keycloak pods | Proposed at least two replicas per required long-lived workload across AZs | One replica per required workload, sized after memory/load preflight | Reduced redundancy; demonstration outage risk pending review. Identical authorisation/MFA and policies. Same codebase, deployed role-specific units. |
| RDS | Dedicated instance per customer + platform-only instance; propose Multi-AZ standby/encrypted backup | Same independent instances/DB roles, smaller single-AZ classes; not pooled | Reduced failure tolerance, possible data loss within agreed window. No customer separation weakening; review cost before run. |
| VPC, ALB/WAF, TLS, IAM, secrets, KMS | Private workers and isolated data, restricted egress, private endpoints | Same restrictions, fewer AZ endpoint instances only if network availability acceptable | Cost and availability trade-off only. No public private-tier services. |
| Queues, Lambda, S3 | Per-customer queues, roles, buckets; validated intake | Same per-customer protection, smaller provisioned capacity and fixture volumes | Lower throughput; same owner/scoped validation/DLQ. |
| AI | Design included, enabled only after separate agreed build/evals/model/spend | Design shown; no live model now | Feature not implemented in either profile. When introduced, same direct regional guard/filter/authorisation policy, capped demo usage. No fake live AI. |
| Audit and recoverability | Protected archive, backups, exact periods and RPO/RTO TBD | Same protected events and fail-closed behaviour; synthetic reset, retained minimised audit outside workload run for maximum 30 days (confirmed; no customer content) | Production recovery objective cannot be proven from demo. One-account residual risk requires Chief decision for each run; production retention remains open. |
| Data/retention | Full designed lifecycle; real-data policy not approved; synthetic only for this project | Synthetic fixtures only, destroy customer workload/material at approved end; protect still-required audit | No real data. Local existing 30-day dataset, 30-day audit, 7-day backup limits unchanged. |
| Limits and cost | Production targets/sizing to be approved; quotas, budget alerts | Lower quotas/capacity, fixed approved window, budget/preflight, no automatic AI retries | Smaller volume/higher failure chance, no weaker security checks. |
| Operating mode | Designed, not deployed | Authorised per run; teardown verified | No uptime or production operation claim. |

| Other profile | Setting | Limits |
| --- | --- | --- |
| Showcase | Static public front end and recorded synthetic walkthrough, always available when separately authorised | No API, customer data, identities, uploads, private sources or AI calls. Publish static materials only after privacy/secret review; no simulated uptime/real traffic claims. Prefer static hosting existing authorised service; exact hosting choice/cost pending. |
| Local | Docker Compose, same application/Keycloak policies and independent local PostgreSQL/customer file stores; deterministic stub for unavailable cloud dependencies | £0 incremental paid cloud usage; local encryption/TLS/permissions/tests; AWS service/IAM/account controls require actual cloud verification. No local security bypass or fabricated Bedrock response presented as real inference. |

## Planned Terraform module contract

No Terraform or application code is currently implemented. This layout is a design contract for later linked approved stories, not a command that runs today.

| Module | Inputs / responsibility |
| --- | --- |
| modules/network | Region, AZ list, CIDRs, public/private/isolated subnets, VPC endpoints and limited management egress. |
| modules/identity-keys | Per-workload IAM roles/policies, KMS, secret references, permissions boundaries; no credentials in tfvars. |
| modules/eks | Private cluster and managed node groups, add-ons, deployment identity, RBAC/bootstrap; no unreviewed public API. |
| modules/ingress | ALB / WAF / TLS, route surfaces and rate policies. |
| modules/customer-data | Stable verified customer ID; one dedicated RDS, customer S3/policies, keys, per-customer queues/DLQ and scoped roles; separate module invocation for each customer. |
| modules/platform-data | Platform RDS, separate identity and routing databases/roles; independent backup access. |
| modules/processing | Per-customer Lambda job handling; later embedding worker only after approved feature build. |
| modules/audit | Restricted CloudWatch/CloudTrail delivery, independent log archive bucket/key and protected retention; account alias is configuration. |
| modules/delivery-cost | ECR, short-lived pipeline role, budget notification thresholds, cost allocation tags and lifecycle boundaries. |

Use the same cloud root composition and module source for `profiles/production.tfvars` and `profiles/demo.tfvars` (non-secret safe examples only). Restrict actual state to an independent encrypted, access-controlled backend with locks, never in the repository; separate state keys/accounts and reviewer-scoped deployment role. Separate long-lived budget/archive/state bootstrap from ephemeral demo workload so destroy does not erase audit or control records. Validate exact allowed values for region, profile, account, customer separation, MFA, public access, encryption, audit and trust restrictions; reject an invalid plan. Application policy is a shared artefact, not profile flags. The local adapter and showcase scope are explicit, not cloud parity evidence.

## Cost model and guard rails

Current documented price: EKS standard-support control-plane fee US$0.10/cluster-hour ([AWS EKS pricing](https://aws.amazon.com/eks/pricing/)); RDS compute charged by instance time and storage/backup separately ([RDS pricing](https://aws.amazon.com/rds/postgresql/pricing/)). Other rates below are deliberately illustrative planning assumptions, not a verified London quote or a spending decision. Estimate in USD before VAT/exchange; obtain actual eu-west-2 SKU quote, node/DB class sizes, endpoints, retention and taxes before any run. Production has no incurred cost from this design.

| Scenario cost element | Production example (730 h monthly) | Demo example (6 h from creation through teardown) |
| --- | ---: | ---: |
| EKS control plane at published $0.10/h | $73.00 | $0.60 |
| EC2 EKS nodes; illustrative $0.12/h/node, 3 prod, 1 demo | $262.80 | $0.72 |
| 3 RDS including platform, illustrative $0.26/h each Multi-AZ prod, $0.08/h each Single-AZ demo | $569.40 | $1.44 |
| ALB/WAF, network endpoints, egress and IPv4; illustrative aggregate $0.35/h prod, $0.22/h demo | $255.50 | $1.32 |
| Storage, ECR, keys, secrets, audit/backup, queues/Lambda, transfer and residual recurring allowances (illustrative) | $120.00 | $10.00 per demo month plus any retained resources |
| AI | $0 in current design-only stage; later separate usage model | $0, not enabled |
| **Indicative example total** | **$1,280.70/month** | **$14.08 including illustrative monthly retained allowance, or $4.08 ephemeral portion** |

This is a hypothetical sizing example, not a quote: real fixed monthly/WAF/key/secret costs may be billed differently, endpoint counts, traffic, backup, account/region prices and node sizing materially affect totals. Six hours is an estimate, not guaranteed creation/teardown duration. Retained resources must each be verified for recurring cost. Two customer RDS instances are a confirmed choice; a cost-driven change requires new approval, not unilateral database pooling. Showcase: proposed static hosting, illustrative $0–$5/month under low traffic (provider selection and usage unapproved). Local: £0 paid cloud use, existing laptop. Production design actual spend: no resources created by this work.

Set AWS Budgets actual/forecast warnings at proposed 50%, 80%, 100% of a founder-approved numerical cap, notify the accountable owner, and use service quotas, concurrency/rate limits, bounded input/cost checks and a run end time. Budgets alerts can lag and are **not a hard spending cap**. Use resource tags `Project=CitadelOperations`, `Environment`, `Owner=ProjectOwner`, `CostCentre=Learning`, `ManagedBy=Terraform`, `RunId`, `ExpiresAtUTC`; never put real customer or sensitive identity in tags. Before activation verify budget alert delivery and review actual forecast/price. NFR-15 budget and thresholds are open; no AWS call authorised by this draft.

## Proposed one-command teardown

Planned command `make demo-destroy RUN_ID=<approved-run-id>` (not implemented). A later approved implementation will:
1. Verify exact demo account, role, region, run ID and state key, refuse production/shared bootstrap states and require current run-specific explicit approval.
2. Generate/present destroy plan and verify the authorised resource scope; run only the reviewed plan. Retain independent minimised audit for a maximum 30 days and required state/budget records, not workload data.
3. Confirm cloud inventory and cost tags/resource IDs; check EKS/node/ENI, load balancer, NAT/IP, interface endpoint, RDS and snapshots, S3 object versions, DLQs, CloudWatch groups, ECR images, secrets/keys and backups. Flag any residual charge/hold with owner and expected removal. Never delete unrelated resources.
4. Record teardown completion and later billing verification. If teardown fails, alert owner and manually remediate only with run approval. No automatic unapproved deletes.

## Demonstration runbook (future)

| Step | Evidence / action |
| --- | --- |
| Authorise | Review cost estimate, scope, region, run expiry, exact isolated demo account and destroy plan; Chief explicitly approves this run. Validate no real data, credential in repo or unreviewed risk. |
| Preflight | Same approved commit/image, signed images, CI checks/SBOM, Terraform plan review, protected state, IAM / network policies, MFA/revocation, synthetic fixtures, audit/alert delivery, backup/restore criteria, budget and private endpoint readiness. Model and partner remain disabled unless separately authorised and tested. |
| Smoke | Both customer analysts sign in with MFA; own-record and wrong-customer denial checks, no administrator implied content access, approved valid/invalid upload states, finding/report revision with exact source links, denied request audited, dependency/audit safe failure; record pass/fail, do not claim tests not run. |
| Live script | Brief fictional problem, architecture and deployment policy. Show Sentinel login/MFA and evidence-to-report; log out and repeat Northstar context; attempt A/B wrong-record access and show generic refusal plus minimised audit. Show the AI design/refusal sequence as diagram ONLY; do not simulate real inference. |
| Fallback | After a verified functioning demo is authorised, record a synthetic-data walkthrough of the same script and checks with secrets, account details and personal data absent. If the live environment fails, show the recording or clearly labelled architecture diagrams; do not claim live service. No video exists yet. |
| Close | Obtain explicit authorisation to destroy this run; execute the reviewed guarded teardown, verify residual cost and retained audit, record actual cost/time and issues. |

No deployment, smoke test, video or teardown has been executed by this design stage.
