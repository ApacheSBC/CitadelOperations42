# Citadel — current nine-step Session 2 working prompt

Fictional company for training purposes. Prepared: 24 December 2026.
Purpose: reuse existing work against the newly supplied nine-step checklist.
This prompt is saved for continuity, not automatically executed in full.

```text
Read AGENTS.md, company.md, decisions.md and docs/session-2-status.md.
Use docs/01-product.md, docs/02-user-flows.md, docs/03-requirements.md and
 docs/04-architecture.md as the current lesson deliverables.

Keep the role sequence: Product Owner defines customer/business requirements;
Enterprise Architect explains how to build them and changes needed; Security
Engineer explains how to secure the proposed/agreed design and needed changes.
The founder is the accountable Security Engineer and human decision-maker.

Use the supplied nine-step Requirements and design lesson as the deliverable
checklist. Do not confuse its step numbers with the historical 19-part transcript.
Reuse v1/v2, Architect and security reviews; preserve their IDs/history.
AWS Bedrock and separate customer databases/file storage are already agreed.
Use OWASP ASVS 5.0 chapter sources and applicable LLM guidance; no compliance claim.

Complete only the authorised part. Where decisions are missing, give a concrete
reviewable proposal and ask one focused question at a time; do not invent approval.
Core/MVP, exact grants, targets, stack, region, budget and outbound integration
remain Open unless the founder confirms them. Conditional AI/partner rows are not
silently dropped from the overall Build Room specification.

Requirements use one table: ID | Type | Requirement | Feature | Source |
How it's tested | Jira. Preserve original IDs. Jira stays empty until actual
approved work items exist. Three misuse cases link to specific testable controls;
customer isolation is mandatory. NFRs become linked story acceptance, not automatic
tickets; create a task only for actual work. Reuse existing KAN security records.

Show concrete edits/tickets before external writes or commit/push. No code without
a linked approved Jira story and security acceptance attached; no ready-to-build
claim while its material policy/target is undefined. Show each command before an
explicitly authorised hook-installation/blocked-commit demonstration. Gitleaks
being installed does not prove a commit was blocked. Do not create real secrets.

No cloud changes, repository visibility change, Jira changes, external App register
posts, commits/pushes/merges or new background work are authorised by drafting this
prompt. Keep docs/session-2-status.md accurate and explain what's actually checked.
```
