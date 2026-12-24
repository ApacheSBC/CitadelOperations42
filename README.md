# Citadel Operations

Citadel Operations is a fictional dual-use geospatial intelligence company based in Belfast, Northern Ireland. Its mission is to combine satellite intelligence, drone operations and AI-driven analysis to support surveillance, operational decisions and critical infrastructure protection.

The planned Citadel Geospatial Intelligence Platform helps defence contractors and energy organisations monitor geographical areas, analyse satellite/drone information and prepare operational or intelligence reports. Its two fictional customers are **Sentinel Defence Systems** and **Northstar Oil & Gas**, whose information must remain strictly separated.

Platform roles are **Customer Analyst**, **Customer Administrator** and **Citadel Platform Administrator**. The reference design includes a public website and customer application with secure login, a separate admin portal, application and public partner APIs, a database, a private imagery/document store and an AI chatbot. AWS Bedrock is the agreed AI provider; implementation remains outstanding.

Company facts follow the user-supplied Company Summary. Data categories, AI capabilities and priority risks remain proposals. This is a planning exercise; no live product, deployment or passing security test is claimed.

## Session 1 workspace

- [Confluence: Citadel Operations](https://citadeloperations42.atlassian.net/wiki/spaces/CIT)
- [Session 1 epic — KAN-4](https://citadeloperations42.atlassian.net/browse/KAN-4)
- [Session 2 epic — KAN-5](https://citadeloperations42.atlassian.net/browse/KAN-5): older title/description does not authorise application coding; current work is requirements and design.
- [Company story](https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/458754)
- [Team roles](https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/131217)
- [Data inventory](https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/557057)
- [Architecture](https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/589825)
- [Security requirements](https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/589842)
- [Decisions log](https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/491555)
- [Incident runbook](https://citadeloperations42.atlassian.net/wiki/spaces/CIT/pages/622593)

## Editable diagrams

Open these files in draw.io / diagrams.net:

- [Organisation chart](docs/org-chart.drawio) — KAN-8. The user is the only security engineer; AI assistants support the product owner, UX, architecture/full-stack, data, AI engineering, QA and delivery roles.
- [Architecture](docs/architecture.drawio) — KAN-11. This is a logical reference design with application, data and external AI trust boundaries. AWS Bedrock is the agreed AI provider; implementation remains outstanding.

The same editable diagrams and rendered previews are attached to their Confluence pages. They do not establish that the draw.io Confluence app has been installed or tested.

## Working rules

- Use fictional data only; never real customers, people or employer systems.
- Never commit credentials, tokens, passwords or other secrets.
- Repository is PUBLIC by founder decision on 24 December 2026, an explicit exception to the lesson’s private-repository instruction.
- Start commit messages with the relevant Jira ticket key and link evidence from Jira.
- Preserve undecided choices explicitly. Proposed risk appetite needs founder acceptance.
- Session 1 contains no application code, deployment or passing security-test claims.

## Current Session 2 documents

- [Shared company context](company.md)
- [Product, roles and approved MVP scope](docs/01-product.md)
- [Customer and staff flow drafts](docs/02-user-flows.md)
- [Consolidated working requirements](docs/03-requirements.md)
- [Proposed architecture](docs/04-architecture.md)
- [Confirmed decisions and stack proposals](decisions.md)
- [Nine-step status and remaining gates](docs/session-2-status.md)
- [Jira proposals](docs/session-2-jira-proposals.md)

These are local reviewable planning drafts until approved and published. The
founder has authorised the role skills and current documentation preparation;
older README/diagram-only scope text is historical, not a ban on this approved
work. No application implementation, deployment or passing security test is claimed.
Original requirement v1/v2 and review history are retained. The older draw.io
architecture is a legacy reference with known outdated labels; the numbered
Mermaid document is the current proposal, not a claim that draw.io was updated.

The tracked pre-commit hook is enabled locally and its synthetic blocked/clean
commit checks passed. See the proof and status record for scope and limitations.
Repository remains public by explicit founder exception to the lesson rule.
The founder’s existing App register company-summary post is confirmed by the
screenshot supplied on 24 December 2026: posted 9 November, with Charlie Banyard’s
reply on 11 November. KAN-15 and Session 1 planning KAN-4 are Done. No duplicate
post was sent by this agent.

Based on the Cyber Agoge Project Build Room starter, adapted for Citadel Operations.

## Session 2 close-out — 24 December 2026

Founder-approved MVP includes the evidence-to-report workflow, login, private
uploads, customer/staff administration, JSON security events, AWS Bedrock and
partner API. Selected stack: FastAPI/PostgreSQL/simple web front end/Docker Compose.
Budget and outbound integration were explicitly deferred. LP-01–15 learning grants/targets are approved; remaining deployment contracts
stay gated. No implementation or release approval follows from these decisions.
See docs/session-2-status.md and docs/session-2-jira-proposals.md.

### Enable the tracked secret-scanning hook after cloning

Install gitleaks, then run `git config --local core.hooksPath .githooks`.
The hook blocks commits if gitleaks is unavailable. A synthetic blocked-commit
and clean-commit test passed on 24 December 2026 using a temporary repository;
see docs/security/secret-scanning-proof.json. No real credentials were used.
Local Git hooks can be bypassed and do not provide an absolute no-secret guarantee.

## Homework after Session 2 and before Session 3

This is a separate stage, not unfinished Session 2 work. See
[feature coverage and necessary corrections](docs/pre-session-3-homework.md),
[expanded user flows](docs/02-user-flows.md) and
[logical data model](docs/05-data-model.md). Existing requirements/Jira records are
reused. The homework logical model/flows and reviewed tracker housekeeping were approved
by the founder on 24 December 2026. No Session 3 STRIDE, application coding or
cloud work is included.
