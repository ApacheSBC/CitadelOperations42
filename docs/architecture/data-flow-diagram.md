# Citadel Operations — logical data flow diagram (DFD)

Version 1 historical view. Change history (24 December 2026): superseded by [Architecture v2](v2/data-flow-diagrams.md) following founder design approval on 24 December 2026; original content retained below.

Derived from the approved [HLD](../04-architecture.md), [MVP and roles](../01-product.md), [requirements and LP-01–15](../03-requirements.md), and [logical data model](../05-data-model.md). This is a data-flow view of the existing planning baseline; it is not the Session 3 threat model or a physical deployment design.

## Logical level 1 DFD

```mermaid
flowchart TB
  subgraph EXT["External actors"]
    VIS["Public visitor"]
    CA["Customer Analyst"]
    CM["Customer Administrator"]
    PA["Citadel Platform Administrator"]
    PC["Authorised partner client"]
  end
  subgraph APP["Citadel trusted application boundary"]
    P1(["P1 Website and customer application"])
    P2(["P2 Separate staff portal"])
    P3(["P3 Identity verification and customer membership"])
    P4(["P4 Authorisation, routing and evidence/report API"])
    P5(["P5 Controlled partner API"])
    P6(["P6 Private upload intake and validation"])
    P7(["P7 Authorised AI retrieval and adapter"])
    D0[("D0 Restricted identity, membership and routing metadata")]
    D5[("D5 Restricted JSON security-event records")]
  end
  subgraph SENT["Sentinel private customer boundary"]
    D1[("D1 Sentinel database")]
    D2[("D2 Sentinel private file store")]
  end
  subgraph NORTH["Northstar private customer boundary"]
    D3[("D3 Northstar database")]
    D4[("D4 Northstar private file store")]
  end
  subgraph AI["External AI service boundary"]
    B["AWS Bedrock"]
  end

  VIS -->|"Public information request"| P1
  P1 -->|"Approved public information"| VIS
  CA -->|"Sign-in, evidence, findings, report requests, files and questions"| P1
  P1 -->|"Own-customer evidence, results, reports and controlled AI answers"| CA
  CM -->|"Sign-in and own-customer administration requests"| P1
  P1 -->|"Permitted membership metadata and outcomes"| CM
  PA -->|"Staff sign-in and privileged support requests"| P2
  P2 -->|"Permitted operational metadata and outcomes"| PA

  P1 -->|"Identity and membership verification"| P3
  P2 -->|"Identity and staff privilege verification"| P3
  P3 -->|"Identity and membership lookup"| D0
  D0 -->|"Verified membership and privilege metadata"| P3
  P3 -->|"Verified caller and membership context"| P4
  P1 -->|"Requested authorised operation and data"| P4
  P4 -->|"Permitted result or safe denial"| P1
  P2 -->|"Permitted administration request"| P4
  P4 -->|"Administration result or safe denial"| P2
  P4 <-->|"Authorised membership/routing data and updates"| D0

  PC -->|"Authenticated scoped report request"| P5
  P5 -->|"Scoped report or safe denial"| PC
  P5 -->|"Verified client and allowed operation"| P4
  P4 -->|"Permitted report result or denial"| P5

  P4 <-->|"Authorised Sentinel records, findings and report metadata"| D1
  P4 <-->|"Authorised Northstar records, findings and report metadata"| D3
  P4 <-->|"Authorised Sentinel file/report access"| D2
  P4 <-->|"Authorised Northstar file/report access"| D4
  P4 -->|"Owner-scoped upload or processing request"| P6
  P6 -->|"Validated Sentinel file"| D2
  P6 -->|"Validated Northstar file"| D4
  P6 -->|"Validation/processing outcome"| P4

  P4 -->|"Permitted question and verified customer context"| P7
  P7 <-->|"Authorised Sentinel source requests and records"| D1
  P7 <-->|"Authorised Northstar source requests and records"| D3
  P7 <-->|"Caller-authorised Sentinel private source content"| D2
  P7 <-->|"Caller-authorised Northstar private source content"| D4
  P7 -->|"Minimised authorised context and question"| B
  B -->|"Untrusted candidate answer"| P7
  P7 -->|"Controlled answer and source references"| P4

  P4 -->|"Minimised actor/customer/action/result JSON"| D5
  P6 -->|"Minimised processing/security-result JSON"| D5
```

## Boundary interpretation

- Every protected operation uses verified caller/customer membership and trusted resource routing. The two customer subgraphs show separate databases and file stores; they are not shared customer-content tables or interchangeable destinations.
- Each protected request is scoped to the corresponding customer's resources. Lines to both customer boundaries represent separate permitted contexts, not access to both customers in one request. Customer or staff administration does not grant analyst content access.
- The controlled partner API exposes only contract-authorised own-customer report retrieval; the actual client credential/business contract remains gated.
- The AI adapter retrieves only caller-authorised sources and sends minimised authorised context to Bedrock. Candidate output is untrusted. No state-changing AI tools or autonomous operational decisions are included.
- Identity/routing metadata and structured security events are restricted logical stores; their physical products, credentials and network placement are not selected.
- Outbound business integration is deferred, so no egress destination or active flow is drawn. AWS Bedrock is independently shown as the approved AI service.

Use the [HLD](../04-architecture.md) for component responsibilities and the [logical data model](../05-data-model.md) for ownership and relationships. Detailed physical cloud architecture and threat modelling remain separate.
