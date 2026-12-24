# Architecture and diagrams

Version 2.0 (24 December 2026). Change history: added the proposed production Architecture v2 and retained v1 logical links below; org chart colours aligned with the neutral palette, role content unchanged.

[Production HLD](v2/README.md) | [Classified DFDs](v2/data-flow-diagrams.md) | [Decision records](v2/decision-records.md) | [Deployment profiles](v2/deployment-profiles.md) | [Traceability](v2/traceability-and-handover.md).

The preserved Session 2 planning baseline uses one shared application with separate customer databases and private file stores.

| View | Document | Scope |
| --- | --- | --- |
| High-level design (HLD) | [Platform architecture](../04-architecture.md) | Logical components, responsibilities, integrations and trust boundaries |
| Data flow diagram (DFD) | [Logical data flows](data-flow-diagram.md) | Data exchanged by actors, processes, stores and services |
| Logical data model | [ER diagrams](../05-data-model.md) | Entities, ownership, relationships and sensitive fields |
| User flows | [Workflow diagrams](../02-user-flows.md) | Customer, staff and feature interactions |
| Organisation | [Editable organisation chart](../org-chart.drawio) | Company roles |

The HLD and DFD describe the same approved platform but answer different questions. The HLD shows what components exist; the DFD shows what information moves between them. The DFD is derived from the approved HLD, requirements and logical data model; it does not add a new architectural decision.

Architecture v2 proposes the production physical runtime, account/access boundaries and deployment profile contract. Implementation and security verification remain separate.

## Supporting records

- [Architect response to Requirements v2](architect-response-v2.md)
- [Security Engineer's mapped safeguards](../security/securing-architect-response-v2.md)
- [Superseded architecture reference](../superseded/README.md)
