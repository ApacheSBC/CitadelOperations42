# Citadel Operations — high-level design (HLD)

Version 1 historical view. Change history (24 December 2026): superseded by [Architecture v2](architecture/v2/README.md) following founder design approval on 24 December 2026; original content retained below.

Fictional company for training purposes. Revision S2-02, 24 December 2026.
Status: approved logical planning baseline; deployment/implementation not authorised.
Sources: company.md, 01-product.md, 02-user-flows.md, 03-requirements.md and
architecture/architect-response-v2.md; controls in security/securing-architect-response-v2.md.

## Whole-platform logical architecture

This HLD explains platform components and responsibilities. For the distinct
logical data-flow diagram, see [DFD](architecture/data-flow-diagram.md). Neither
view selects cloud hosting services or detailed deployment settings.

Bedrock and separate customer databases/file storage are agreed. Other named
components describe logical responsibilities, not selected hosting products.
AI and partner API are in the approved MVP; grants use approved LP-01–15. The outbound destination
node is an explicitly unresolved course requirement, not an invented integration.
All arrows state the information that would cross the proposed boundary.

```mermaid
flowchart TD
  subgraph INTERNET["Internet — untrusted users"]
    CA["Customer Analyst"]
    CM["Customer Administrator"]
    PA["Citadel Platform Administrator"]
    VIS["Public visitor"]
  end
  subgraph APP["Citadel application — trusted services"]
    WEB["Public website and customer application"]
    ADM["Separate admin portal"]
    ID["Verified identity and customer membership"]
    API["Application API and customer-resource routing"]
    PART["Controlled partner API — MVP"]
    ING["Private file intake and bounded processing"]
    AIA["Authorised retrieval and AI adapter — MVP"]
  end
  subgraph DATA["Citadel data — private access"]
    SDB["Sentinel database — records and source metadata"]
    SFS["Sentinel file storage — imagery and reports"]
    NDB["Northstar database — records and source metadata"]
    NFS["Northstar file storage — imagery and reports"]
    AUD["Restricted JSON security events — storage design Open"]
  end
  subgraph AI["Cloud AI service — AWS Bedrock"]
    BED["Selected model and processing settings Open"]
  end
  subgraph PARTNERS["Partners and outbound boundary"]
    PC["Authorised partner client — contract Open"]
    OUT["Outbound destination and purpose NOT SPECIFIED"]
  end
  VIS -->|"Approved public information requests"| WEB
  CA -->|"Sign-in and authorised analysis/report requests"| WEB
  CM -->|"Sign-in and own-customer membership requests"| WEB
  PA -->|"Privileged operational requests"| ADM
  WEB -->|"Session verification request"| ID
  ADM -->|"Session and required privilege verification"| ID
  ID -->|"Verified caller and membership context"| API
  WEB -->|"Records, findings and report operations"| API
  ADM -->|"Permitted admin operations; no implied content access"| API
  PC -->|"Authenticated scoped integration request"| PART
  PART -->|"Verified client and permitted operation"| API
  API -->|"Only authorised Sentinel queries and mutations"| SDB
  API -->|"Only authorised Northstar queries and mutations"| NDB
  API -->|"Owner-scoped upload or processing request"| ING
  ING -->|"Validated Sentinel imagery and documents"| SFS
  ING -->|"Validated Northstar imagery and documents"| NFS
  API -->|"Authorised Sentinel file/report access"| SFS
  API -->|"Authorised Northstar file/report access"| NFS
  API -->|"Minimised actor/customer/action/result JSON"| AUD
  ING -->|"Minimised processing/security-result JSON"| AUD
  API -->|"Permitted question and customer context"| AIA
  AIA -->|"Authorised Sentinel source retrieval only"| SDB
  AIA -->|"Authorised Northstar source retrieval only"| NDB
  AIA -->|"Caller-authorised private source content"| SFS
  AIA -->|"Caller-authorised private source content"| NFS
  AIA -->|"Minimised authorised context and question"| BED
  BED -->|"Untrusted candidate answer"| AIA
  AIA -->|"Controlled answer and source references"| API
  API -.->|"No active flow; destination, trigger and data Open"| OUT
```

The API/adapter can reach each customer's resource only for the corresponding
verified caller and approved operation, not both in one user context. Arrows do
not mean that a shared service identity is automatically approved for broad access.
Actual credential boundaries, network paths and data-layer permissions must be
chosen and verified during detailed design. Audit storage is a restricted logical
responsibility, not a decision to pool readable customer content.

## Outbound integration — decision still needed

The new lesson explicitly asks for an outbound integration. Existing company and
requirements records do not identify one. Define its business purpose, recipient,
trigger, data fields, authentication, failure/retry handling and customer boundary
before treating an egress flow as designed. Bedrock is already shown separately;
do not assume it also satisfies an intended separate business integration.

## Data, administration and recovery details

The Architect response defines source/record relationships, report revisions,
trusted routing, pending upload states and environment/recovery responsibilities.
The Security Engineer's mapped plan specifies access, validation, encryption,
keys, safe output, audit and recovery protections. These remain proposals and
Open decisions where appropriate. No architecture decision is delegated to the
Product Owner; that role records agreed requirement effects.

The [superseded draw.io architecture](superseded/architecture.drawio) is
preserved unchanged as a historical reference with obsolete provider/separation
labels. This document contains the current approved logical HLD; the standalone
[DFD](architecture/data-flow-diagram.md) expresses the data movements separately.
No change to the original Confluence attachment is claimed. Exact deployment, regions, service identities,
network controls remain Open. Stack 1 (FastAPI/PostgreSQL/simple frontend/Compose)
is selected; this does not approve any particular hosting service. The Mermaid architecture rendered successfully on GitHub and was inspected on
24 December 2026. No full diagram-based threat model or passing implementation
test is claimed.

## Between-session data-model handover

[05-data-model.md](05-data-model.md) records the approved logical tables/relationships for
the already-approved requirements. Minimal shared identity/routing metadata is
separated from the customer content model, instantiated independently in each
customer database; file bytes remain in each customer's separate private store.
No database, identity service, new AI memory/index or cloud resource is created.
See [pre-session-3-homework.md](pre-session-3-homework.md) for feature-flow coverage.
The Session 3 STRIDE exercise remains separate.
