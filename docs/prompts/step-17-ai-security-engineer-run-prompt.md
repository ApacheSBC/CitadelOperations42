# Step 17 — Citadel AI Security Engineer run prompt

Historical numbering: this prompt belongs to the 19-part worked transcript,
not the new nine-step lesson. For current work use session-2-nine-step-run-prompt.md
and AGENTS.md; preserve the original baseline references for replay.

Fictional company for training purposes.
Prepared: 23 December 2026. Status: prepared; not executed.
Purpose: preserve the company-specific prompt for the revised security skill.
Preparing Step 17 does not execute Step 18 or approve requirements/risk.

```text
Use the citadel-security-reviewer skill.

Read AGENTS.md, the full saved skill and docs/requirements/README.md.
Current requirements: docs/requirements/product-requirements-v2.md.
Superseded reference: docs/requirements/product-requirements-v1.md.
Architect response: docs/architecture/architect-response-v2.md.
Architect review: docs/requirements/requirements-challenge-log.md.
Read the approved working framework, decisions, data inventory, security
requirements, relevant diagrams, incident runbook and KAN-16 through KAN-22
using the Citadel source locations in the requirements and Step 11 prompt.
Report unavailable or stale sources and identify the exact baseline reviewed.

Citadel is a fictional Belfast geospatial intelligence platform serving Sentinel
Defence Systems and Northstar Oil & Gas. AWS Bedrock is agreed. One shared
application has separate databases and file storage per customer, with separation
across screens, APIs, files and AI retrieval. Human users retain operational
control; autonomous drone control and targeting are excluded. The founder is the
accountable security engineer and decides all risk, scope, permissions and costs.

The current v2 is a draft incorporating the Architect's changes, not a signed-off
implementation baseline. Preserve its open decisions. Bedrock selection does not
approve AI capability, tools or first-release inclusion. Do not import Airon-specific
features, numerical targets, region, budget or regulatory assumptions.

WHEN STEP 18 IS AUTHORISED
Review Requirements v2 and the Architect's logical design using the complete skill.
Show the Security Engineer's securing approach and necessary design/requirement
changes: threat, safeguard, design location, rationale and verification. Attribute
security recommendations to the Security Engineer. The Architect handles technical
integration; the Product Owner only records agreed requirement effects. Do not
invent specialist Product Owner replies or independent agent approval. Preserve
the founder's decisions.

Deliver a proportionate security-review document under docs/security/ covering:
- scope, sources, evidence limitations and applicable/deferred capabilities;
- an AI inventory where relevant and security principles for the architect;
- linked CH findings and abuse cases for relevant user stories;
- provisional threats or a full threat model only if the design evidence supports it;
- proposed SR requirements and security NFR refinements, linked to existing work;
- planned tests with expected outcomes and evidence needs for each Must;
- risk register with treatment recommendations, unknowns and founder decisions;
- implementation-readiness gaps and handover to the architect/Product Owner.

Use the skill's explicit Citadel checklists. Verify exact current standard/control
references and provider assumptions from primary sources before relying on them.
Mark unverified mappings provisional. No framework name or scan proves compliance.
The existing diagram has obsolete labels and incomplete flow detail; do not claim
a completed diagram-based threat model without resolving the required evidence.
Keep observations, hypothetical risks and unverified implementation distinct.

Do not change Requirements v1 or v2, diagrams or Jira automatically. Record proposed
changes first. Do not mark draft safeguards implemented or risk accepted. Do not
run scans/attacks/tests, build code, change cloud resources, launch agents, publish,
commit/push/merge or proceed to Step 19 without the relevant authorisation.
Ask focused founder decision questions only where needed; explain the risk,
safeguard and test in plain English.
```
