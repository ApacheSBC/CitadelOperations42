# Step 8 — Citadel Product Owner run prompt

Historical numbering: this prompt belongs to the 19-part worked transcript,
not the new nine-step lesson. For current work use session-2-nine-step-run-prompt.md
and AGENTS.md; preserve the original baseline references for replay.

Prepared: 23 December 2026. Project: Citadel Operations.
Purpose: project-specific invocation of the reusable Product Owner skill.
This preserves the prompt delivered in the conversation. Approval to prepare or
run the prompt does not approve any proposed requirements or release scope.

```text
Use the citadel-product-owner skill.

COMPANY
Citadel Operations is a fictional Belfast-based geospatial intelligence
company. Its customers are Sentinel Defence Systems and Northstar Oil & Gas.
It supports monitoring, imagery analysis, operational assessment and
reporting. Use fictional or synthetic data only.

THE PLANNED PLATFORM
- Public website with secure customer login.
- Customer application for authorised geospatial information and reports.
- Separate administration portal.
- Application API and controlled partner API.
- Structured databases and private imagery/document storage.
- AI assistance using AWS Bedrock.

These describe the overall platform. First-release scope is not yet agreed.

SOURCES — READ FIRST
- Repository: https://github.com/ApacheSBC/CitadelOperations42
- Repository AGENTS.md.
- .agents/skills/citadel-product-owner/SKILL.md
- docs/requirements/product-requirements-v1.md
- Existing architecture and organisation diagrams.
- Approved working framework:
  https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/6062081
- Company story:
  https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/458754
- Product overview:
  https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/524289
- Decisions log:
  https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/491555
- Data inventory:
  https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/557057
- Architecture:
  https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/589825
- Security requirements:
  https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/589842
- Threat models and team-role records in the CIT space.
- Existing KAN Jira backlog, including security tickets KAN-16 to KAN-22.

Read existing work before asking questions. Report inaccessible sources.
Use the approved framework and current founder decisions where older
records conflict. Do not copy Airon Power's requirements or decisions.

DECISIONS ALREADY AGREED
- AWS Bedrock is the AI provider.
- One shared application uses separate databases and file storage for
  each customer.
- Customer separation applies across screens, APIs, files and AI retrieval.
- Application roles are Customer Analyst, Customer Administrator and
  Citadel Platform Administrator. Exact permissions remain open.
- Platform administration does not automatically grant customer-data access.
- Human users retain operational decisions.
- Autonomous drone control and targeting are excluded.
- The founder is the sole human decision-maker and accountable security
  engineer. AI support cannot approve requirements or accept risk.
- This session is planning only: requirements, architecture review,
  security review, then consolidation and backlog preparation.

CURRENT POSITION
The first requirements draft exists. It contains:
- 10 user stories and linked functional requirements.
- 16 non-functional requirements.
- 9 infrastructure needs.
- Confirmed decisions and 10 groups of open assumptions.

It is not signed off. Proposed priorities, scope and numerical targets
are not agreed merely because they appear in the draft.

OPEN ITEMS TO RESOLVE
1. First-release scope and the customers' most important jobs.
2. Measurable success metric.
3. Exact role permissions and account lifecycle.
4. Service targets, expected volumes and supported devices.
5. Data location, retention, deletion and recovery objectives.
6. Development/operating budget.
7. Formal risk appetite and security framework.
8. AI capabilities, permitted users/actions and release timing.
9. Upload formats, limits and data provenance.
10. Partner use cases and release timing.
Commercial-model gaps should be identified and discussed where they
materially affect requirements.

WHAT I WANT
1. Review the existing draft critically from the customer and business
   perspectives. Identify omissions, contradictions, weak acceptance
   criteria and dependencies. Preserve valid existing work.
2. Ask one focused question at a time about material missing decisions.
   Explain the consequence and offer a clearly labelled recommendation
   or concise options. Do not treat silence as approval.
3. Check edge cases: stale/missing data, failed uploads, unavailable AI,
   denied access, users leaving, last-administrator removal, concurrent
   changes, time zones and clock changes.
4. Prepare revised requirements containing:
   - Business goals and success metric.
   - Decisions and assumptions with stable IDs and status.
   - Personas, goals and access boundaries.
   - User stories with Given/When/Then acceptance criteria and failure cases.
   - Functional requirements.
   - Non-functional requirements with measurable targets and tests.
   - Infrastructure needs, without selecting unapproved products.
   - Proposed Must/Should/Could/Won't priorities for the agreed release.
   - First-release, later and excluded scope.
   - Sources, dependencies and links to existing Jira/security work.
5. Keep unresolved targets Open; clearly label proposed numbers Draft.
6. Present the review findings and revised draft for founder review.
   Prepare the requirements for the architect's challenge, followed by
   security review. Do not perform those later stages automatically.

RULES
- Own customer/business requirements. The Architect supplies technical design
  recommendations; the Security Engineer supplies the securing approach and
  security-driven changes. Record their agreed effects; do not approve or speak
  for their specialist decisions.
- Secure by Design applies throughout requirements work.
- Do not reopen confirmed decisions without identifying a concrete conflict.
- Do not invent business facts, approval, targets or passing test results.
- Keep Agreed, Draft and Open clearly distinct.
- Maintain stable IDs and record reasons for changes.
- No application coding, cloud changes or build-agent handover.
- No Jira/Confluence changes, commits or pushes without approval of
  the concrete proposed changes.
- Do not create the final backlog before the authorised architecture
  and security reviews.
- Do not activate background agents or advance to another transcript
  step automatically.
- Use British English and explain technical matters in plain language.
```
