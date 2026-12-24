# Step 15 — Citadel requirements review and challenge

Historical numbering: this prompt belongs to the 19-part worked transcript,
not the new nine-step lesson. For current work use session-2-nine-step-run-prompt.md
and AGENTS.md; preserve the original baseline references for replay.

Status: ready for founder review; not executed.
Prepared: 23 December 2026.
Fictional company for training purposes.

```text
Use the citadel-architect skill to carry out only Step 15: review and challenge
Citadel Operations' current product requirements before detailed design.

Read AGENTS.md, the full saved architect skill and
docs/requirements/product-requirements-v1.md.
Use docs/prompts/step-11-enterprise-architect-run-prompt.md for the source locations
and confirmed project context. Check current relevant records when needed. Report
anything inaccessible; do not replace evidence with assumptions.

Review all 10 FRs, 16 NFRs, 9 infrastructure needs, 10 stories, personas, decisions
and open assumptions, using the skill's explicit Step 15 checklist. Do not require
sign-off of the draft before reviewing it. Do not import Airon-specific features,
targets, budget or technology choices. Preserve Citadel's agreed architecture and
founder authority. Check additional outcomes hidden inside broad requirements.

Produce:
0. The Architect response: describe the proportionate logical solution, how its
   components and flows meet the requirements, and technical changes needed.
   Save it at docs/architecture/architect-response-v2.md when addressing the
   current v2 baseline. Preserve this prompt's v1 references for historical replay;
   a current execution must name the actual current baseline explicitly.
   Hand the design response to the Security Engineer; no application code.
1. A requirements challenge log at
   docs/requirements/requirements-challenge-log.md, marked Draft / founder review.
   Each RC-xx entry records affected IDs, evidence, finding type, impact, proposed
   treatment, blocker yes/no and its scope, status and founder decision required.
2. In that same document, the requirements that materially drive architecture,
   ranked blocking assumptions and the coverage of the reviewed requirements.
3. A plain-English summary of the important findings, with recommendations
   clearly distinguished from agreed decisions. Ask one focused decision question
   at a time where required.

Reuse existing facts, security tickets and decisions. Document why a suggested
change is necessary for Citadel; do not add work merely to satisfy a template.
A theoretical risk is not a verified vulnerability. An open target is a gap to
explain, not permission to choose a number. The founder decides scope, privileges,
costs and risk. Do not rewrite the requirements baseline or mark any challenge
resolved merely because a recommendation was supplied.

Do not perform Step 16 requirements revisions, detailed architecture drawings,
the Step 18 security review, application coding, cloud changes or testing.
No external writes, commits, pushes or merges without the required approval.
Do not launch agents or continue into another stage automatically.
```
