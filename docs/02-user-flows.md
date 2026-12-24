# Citadel Operations — core-feature user flows

Fictional company for training purposes. Revision S2-02, 24 December 2026.
Status: approved planning baseline — core and LP-01–15 permissions; not implemented. Source: 01-product.md,
Requirements v2 and the Architect/Security Engineer responses. These are design
flows, not implemented screens. Every protected operation also requires trusted
customer and action checks; the diagram is not itself access control.

## Customer flow — approved evidence-to-report workflow

```mermaid
flowchart TD
  C0["Open customer application"] --> C1["Sign in"]
  C1 --> C2{"Credentials valid?"}
  C2 -->|"No"| C3["Show safe error; no customer data"]
  C3 -->|"Retry within limits"| C1
  C2 -->|"Yes"| C4{"Permitted customer and action?"}
  C4 -->|"No"| C5["Deny; record JSON security event"]
  C4 -->|"Yes"| C6["Select authorised observations and imagery"]
  C6 --> C7{"Upload needed and permitted?"}
  C7 -->|"No"| C11["Review evidence and save findings"]
  C7 -->|"Yes"| C8["Upload to private pending intake"]
  C8 --> C9{"Required validation succeeds?"}
  C9 -->|"No"| C10["Safe rejection or failure; no processing access"]
  C10 -->|"Choose permitted source or retry"| C6
  C9 -->|"Yes"| C11
  C11 --> C12{"AI included and requested?"}
  C12 -->|"No"| C16["Prepare report with source revisions"]
  C12 -->|"Yes"| C13["Retrieve only authorised context; call Bedrock"]
  C13 --> C14{"Grounded answer available?"}
  C14 -->|"No"| C15["Explain limitation; analyst continues manually"]
  C14 -->|"Yes"| C17["Analyst reviews answer and sources"]
  C15 --> C16
  C17 --> C16
  C16 --> C18{"Save conflicts with another edit?"}
  C18 -->|"Yes"| C19["Show conflict; preserve existing version"]
  C19 -->|"Review and resolve"| C16
  C18 -->|"No"| C20["Save permitted report revision; record required events"]
  C20 --> C21["View report as human decision support"]
```

Bedrock is now included in the founder-approved MVP; the analyst may choose whether
to request assistance on a particular report. Historical observation timestamps
must not be misrepresented as live/current feed freshness. Upload and report
formats, action grants and limits follow approved LP-01–15.

## Staff/admin flow — support the same workflow without implied content access

The agreed platform administrator manages configuration and availability. It has
no automatic right to perform the analyst's content work. The draft therefore
shows permitted operational support; a staff content-analysis role would require
an explicit product/permission decision rather than being invented for the lesson.

```mermaid
flowchart TD
  A0["Open separate admin portal"] --> A1["Authenticate with required strength"]
  A1 --> A2{"Permitted admin operation?"}
  A2 -->|"No"| A3["Deny; record JSON event"]
  A2 -->|"Yes"| A4["Inspect permitted membership or processing metadata"]
  A4 --> A5{"Customer-content access requested?"}
  A5 -->|"Yes; no explicit grant"| A6["Deny content access; use authorised support route"]
  A5 -->|"No; permitted operation"| A7["Apply approved onboarding, suspension or support operation"]
  A7 --> A8{"Required service and audit available?"}
  A8 -->|"No"| A9["Apply approved failure policy; no false success"]
  A8 -->|"Yes"| A10["Record actor, customer, action and result as JSON"]
  A10 --> A11["Confirm outcome without exposing customer content"]
```

## Flow review status

Wrong password, denied permission, failed upload, unavailable/ungrounded AI and
conflicting saves are represented. Core/MVP and the LP-01–15 staff permissions are approved. Both Mermaid flows were rendered and inspected on GitHub on 24 December 2026.
This verifies diagram rendering, not application execution or working safeguards.
