# Citadel Operations

Citadel Operations is a fictional Belfast-based geospatial intelligence company developing a secure platform for the defence and energy sectors.

The platform enables authorised analysts to review satellite and drone evidence, record findings and prepare source-linked intelligence reports. Sentinel Defence Systems and Northstar Oil & Gas are its fictional customers, each with a separate database and private file store.

**Project phase:** Requirements and approved logical design complete; implementation is pending. Session 1, Session 2 and the between-session homework are complete.

## Platform scope

- Public website, secure sign-in and customer analyst workspace
- Private evidence uploads, findings and source-linked reports
- Customer user administration and a separate Citadel staff portal
- Structured JSON security events
- AWS Bedrock-assisted analysis with authorised source retrieval
- Controlled partner API

## Technology and security

| Layer | Selected design |
| --- | --- |
| Application | Python / FastAPI |
| User interface | Simple web front end |
| Data | PostgreSQL, separate database per customer |
| Files | Separate private file storage per customer |
| AI | AWS Bedrock |
| Local deployment | Docker Compose |

**Secure by Design:** enforce customer isolation, least privilege and trusted authorisation across the application, APIs, storage and AI retrieval. Use synthetic data only. Security acceptance checks are defined in the requirements; implementation and verification are pending.

Cloud hosting services, region, identity provider, Bedrock model and the partner contract remain implementation decisions. Numerical cloud budget and outbound integration are deferred.

## Architecture and diagrams

| Document | Purpose |
| --- | --- |
| [High-level design (HLD)](docs/04-architecture.md) | Platform components, integrations and logical trust boundaries |
| [Data flow diagram (DFD)](docs/architecture/data-flow-diagram.md) | Data movement between actors, processes, customer stores and external services |
| [Logical data model (ER diagrams)](docs/05-data-model.md) | Customer ownership, entities, relationships and sensitive fields |
| [User flow diagrams](docs/02-user-flows.md) | Customer, staff and feature workflows |
| [Organisation chart](docs/org-chart.drawio) | Company roles (editable in diagrams.net) |

See the [architecture index](docs/architecture/README.md) for diagram scope and preserved references.

## Project documentation

| Document | Purpose |
| --- | --- |
| [Company context](company.md) | Mission, roles and agreed foundation |
| [Product](docs/01-product.md) | Approved MVP scope and roles |
| [Requirements](docs/03-requirements.md) | Functional, non-functional, data and security acceptance baseline |
| [Decision log](decisions.md) | Confirmed decisions, rationale and open gates |
| [Security reviews](docs/security/README.md) | Specialist reviews and planned safeguards |
| [Requirements history](docs/requirements/README.md) | Prior versions and review evidence |
| [Session 2 close-out](docs/session-2-status.md) | Delivery and verification records |
| [Between-session homework](docs/pre-session-3-homework.md) | Feature coverage, logical model and tracker evidence |

## Project tracking

- [Jira — KAN project](https://citadeloperations42.atlassian.net/jira/software/projects/KAN/boards/2)
- [Confluence — Citadel Operations](https://citadeloperations42.atlassian.net/wiki/spaces/CIT)
- [Session 2 close-out and homework — PR #4](https://github.com/ApacheSBC/CitadelOperations42/pull/4)

## Repository setup

Install Gitleaks and enable the tracked pre-commit hook after cloning:

```bash
git config --local core.hooksPath .githooks
```

The hook checks staged changes for secrets. It is not a substitute for review or other security controls. See the [verification record](docs/security/secret-scanning-proof.json) and [repository working instructions](AGENTS.md).

Based on the Cyber Agoge Project Build Room starter, adapted for Citadel Operations.
