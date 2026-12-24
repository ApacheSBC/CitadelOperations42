# Step 17 — AI Security Engineer skill revision

Fictional company for training purposes.
Status: skill/prompt revision only; Step 18 review not run.
Prepared: 23 December 2026.

## Changes and why Citadel needs them

- **Current baseline:** use the requirements version index and v2; preserve v1 as
  superseded. Prevents the review using the wrong requirements.
- **Security-principles pass:** make customer routing, identity, data access,
  human authority and AI boundaries explicit before detailed design.
- **Scope and AI inventory:** record actual model/data/retrieval/tools/history/
  memory and approval boundaries. Provider selection alone does not define them.
- **Story-linked abuse cases and CH findings:** each relevant story gets an
  explicit failure scenario and findings trace to evidence and founder decisions.
- **Threat-model evidence gate:** use actual flows when available; insufficient
  diagrams permit a preliminary review, not a claim of a completed threat model.
- **Proportionate methods:** retain STRIDE, applicable OWASP/ATLAS/provider guidance
  and privacy analysis where needed. Verify exact mappings; no automatic compliance,
  certification or sector obligations from fictional customer names.
- **Explicit defensive baselines:** cover authentication/MFA needs, session/account
  changes, customer resource routing, uploads, report integrity, AI inputs/outputs,
  encryption, keys/secrets, logs, retention/deletion and recovery.
- **Secure delivery and maintenance:** assess real PR/pipeline/dependency paths and
  coding-agent privileges. Propose response targets; do not invent deadlines or
  impose Kubernetes, containers or a production architecture.
- **SR requirements and test plan:** specify linked threats/stories, safeguard,
  priority, expected allowed/denied outcomes and needed evidence. Planned checks
  are not passing tests. Scans are distinct from penetration tests.
- **Risk register and readiness:** record treatment, proposed owner, uncertainty and
  the founder's decisions. Written requirements are distinct from working controls.
- **Data minimisation:** raw prompts/responses need not be logged by default; only
  approved, minimised audit data under a defined access/retention policy.
- **Scope restraint:** use one review document where practical. Do not add a SIEM,
  unrelated frameworks or autonomous capabilities to satisfy a template.

The founder's confirmed architecture and authority are unchanged. No requirements,
diagrams, cloud resources, permissions or external project records were changed.

The complete revised role is in
../../.agents/skills/citadel-security-reviewer/SKILL.md.
The saved run prompt is ../prompts/step-17-ai-security-engineer-run-prompt.md.
