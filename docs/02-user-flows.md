# Citadel Operations — core-feature user flows

Fictional company for training purposes. Revision S3-02, 24 December 2026.
Change history: S3-01 neutral diagram palette; S3-02 clarifies existing all-user MFA and deferred chatbot implementation without changing approved workflow IDs.
Status: approved planning baseline — core and LP-01–15 permissions; not implemented. Source: 01-product.md,
Requirements v2 and the Architect/Security Engineer responses. These are design
flows, not implemented screens. Every protected operation also requires trusted
customer and action checks; the diagram is not itself access control.

## Customer flow — approved evidence-to-report workflow

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
flowchart TD
  C0["Open customer application"] --> C1["Sign in"]
  C1 --> C2{"Password and MFA valid?"}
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
  C11 --> C12{"Future AI enabled and requested?"}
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

Bedrock stays in the approved production design; the assistant is not part of immediate implementation. Once separately approved, an analyst may request assistance on a report. Historical observation timestamps
must not be misrepresented as live/current feed freshness. Upload and report
formats, action grants and limits follow approved LP-01–15.

## Staff/admin flow — support the same workflow without implied content access

The agreed platform administrator manages configuration and availability. It has
no automatic right to perform the analyst's content work. The draft therefore
shows permitted operational support; a staff content-analysis role would require
an explicit product/permission decision rather than being invented for the lesson.

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
flowchart TD
  A0["Open separate admin portal"] --> A1["Authenticate with MFA"]
  A1 --> A2{"Permitted admin operation?"}
  A2 -->|"No"| A3["Deny; record JSON event"]
  A2 -->|"Yes"| A4["Inspect permitted membership or processing metadata"]
  A4 --> A5{"Customer-content access requested?"}
  A5 -->|"Yes; no explicit grant"| A6["Deny content access; use authorised support route"]
  A5 -->|"No; permitted operation"| A7["Prepare approved onboarding, suspension or support operation"]
  A7 --> A8{"Required service and audit available?"}
  A8 -->|"No"| A9["Apply approved failure policy; no false success"]
  A8 -->|"Yes"| A10["Apply permitted change with required JSON audit outcome"]
  A10 --> A11["Confirm outcome without exposing customer content"]
```

## Flow review status

Wrong password, denied permission, failed upload, unavailable/ungrounded AI and
conflicting saves are represented. Core/MVP and the LP-01–15 staff permissions are approved. Both Mermaid flows were rendered and inspected on GitHub on 24 December 2026.
This verifies diagram rendering, not application execution or working safeguards.

## Between-session homework flows

Prepared 24 December 2026 for the homework AFTER Session 2 and BEFORE Session 3.
These extend the two approved flows above without reopening scope. They are
Architect design drafts against approved LP-01–15, not working controls or a
Session 3 STRIDE exercise. External provider/partner choices remain explicit gates.

### H1 — Website, sign-in, invitation, recovery and logout

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
flowchart TD
  L0["Open public website"] --> L1{"Protected access requested?"}
  L1 -->|"No"| L2["Show approved public information only"]
  L1 -->|"Yes"| L3{"Sign in, activate invitation or recover?"}
  L3 -->|"Invitation"| L4{"Authorised, single-use, unexpired invitation?"}
  L3 -->|"Recovery"| L5["Established identity recovery; no extra rights"]
  L4 -->|"Yes"| L6["Complete required authentication"]
  L4 -->|"No"| L8["Generic error; throttle failures; JSON event"]
  L5 --> L6
  L3 -->|"Sign in"| L6
  L6 --> L7{"Identity, membership and required MFA valid?"}
  L7 -->|"No"| L8["Generic error; throttle failures; JSON event"]
  L7 -->|"Yes"| L9["Open permitted customer workspace"]
  L9 --> L10{"Logout, expiry or rights removed?"}
  L10 -->|"Yes"| L11["Reject old authority on next protected request"]
  L10 -->|"No"| L12["Recheck permission for each operation"]
  L12 --> L9
```

### H2 — Private file lifecycle

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
flowchart TD
  U0["Analyst selects own-customer upload or download"] --> U1{"Current authority and correct customer?"}
  U1 -->|"No"| U2["Deny; no file bytes; JSON event"]
  U1 -->|"Upload"| U3["Create private pending source revision"]
  U3 --> U4{"PDF, JPEG or PNG; at most 10 MiB; content valid?"}
  U4 -->|"No or validation failure"| U5["Rejected or unavailable; no analysis or AI access"]
  U4 -->|"Yes"| U6["Mark available; retain owner and provenance"]
  U1 -->|"Download"| U7{"Source revision available and still permitted?"}
  U7 -->|"No"| U2
  U7 -->|"Yes"| U8["Return private validated file through authorised path"]
  U6 --> U9["Record minimised outcome and show accurate state"]
  U8 --> U9
```

### H3 — Customer membership, last administrator and removal

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
flowchart TD
  M0["Customer Administrator completes MFA"] --> M1{"Own-customer operation and role allowed?"}
  M1 -->|"No"| M2["Deny; no change; JSON event"]
  M1 -->|"Invitation"| M3["Prepare authorised 24-hour single-use invitation"]
  M1 -->|"Role change or removal"| M4{"Would final active administrator be lost?"}
  M4 -->|"Yes"| M5["Refuse; activate replacement before transfer"]
  M4 -->|"No"| M6{"Current version and required audit available?"}
  M6 -->|"No"| M7["Conflict or safe failure; preserve current membership"]
  M6 -->|"Yes"| M8["Save permitted change; record JSON event"]
  M8 --> M9["Removed rights denied on next protected request"]
  M3 --> M6
  M8 -->|"Invitation"| M10["Activation uses validated invitation and required authentication"]
```

### H4 — Platform onboarding and trusted customer routing

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
flowchart TD
  P0["Open staff portal; complete required MFA"] --> P1{"Explicit platform operation allowed?"}
  P1 -->|"No or customer-content request"| P2["Deny; no content access; JSON event"]
  P1 -->|"Onboarding or routing"| P3["Resolve intended customer and distinct resource handles"]
  P3 --> P4{"Store owner binding and initial administrator consistent?"}
  P4 -->|"No"| P5["Fail closed; do not activate or use another store"]
  P4 -->|"Yes"| P6{"Required audit available?"}
  P6 -->|"No"| P5
  P6 -->|"Yes"| P7["Apply validated onboarding or permitted metadata change"]
  P1 -->|"Approved suspension or support"| P8["Prepare permitted operational metadata change only"]
  P7 --> P9["Record minimised result; no analyst privilege implied"]
  P8 --> P6
```

### H5 — Read-only Bedrock assistance (later design only)

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
flowchart TD
  B0["Analyst requests assistance"] --> B1{"Caller permitted; sources valid and available?"}
  B1 -->|"No"| B2["Deny or explain missing evidence; manual continuation"]
  B1 -->|"Yes"| B3["Retrieve only current caller-authorised source revisions"]
  B3 --> B4{"LP-13 bounds and provider enablement gates satisfied?"}
  B4 -->|"No"| B2
  B4 -->|"Yes"| B5["Send minimised bounded context to approved Bedrock model"]
  B5 --> B6{"Answer available within 30 seconds with supporting evidence?"}
  B6 -->|"No"| B2
  B6 -->|"Yes"| B7["Display inert candidate answer and source revisions"]
  B7 --> B8["Human reviews; no state-changing tools or operational decision"]
  B2 --> B9["Record outcome without raw prompt or document body"]
  B8 --> B9
```

### H6 — Read-only partner access

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
flowchart TD
  K0["Partner requests a report ID"] --> K1{"Purpose, fields, credentials and limits accepted?"}
  K1 -->|"No"| K2["Keep integration disabled; explicit contract gate"]
  K1 -->|"Yes"| K3["Validate current client authority and derive customer scope"]
  K3 --> K4{"Active credential; allowed operation; report allowlisted?"}
  K4 -->|"No"| K5["Deny safely; no content or membership change"]
  K4 -->|"Yes"| K6["Resolve correct customer store and validate report ownership"]
  K6 --> K7{"Permitted fields and approved request bounds?"}
  K7 -->|"No"| K5
  K7 -->|"Yes"| K8["Return approved report fields only"]
  K5 --> K9["Record minimised JSON event"]
  K8 --> K9
```

### H7 — JSON event capture and safe failure

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
flowchart TD
  J0["Prepare operation outcome; sensitive write not yet committed"] --> J1["Construct event from trusted actor, customer and outcome"]
  J1 --> J2["Minimise; exclude credentials, document bodies and raw AI conversations"]
  J2 --> J3{"Schema valid and required event storage available?"}
  J3 -->|"Yes"| J4["Store protected JSON event with correlation reference"]
  J3 -->|"No; security-sensitive write"| J5["Refuse write; report safe failure without false success"]
  J3 -->|"No; other operation"| J6["Use explicit operation-specific failure rule; do not invent success"]
  J4 --> J7{"Reader or alteration request permitted?"}
  J7 -->|"No"| J8["Deny event disclosure or tampering"]
  J7 -->|"Authorised security review"| J9["Show permitted minimised event metadata only"]
```

### H8 — Dataset expiry and controlled recovery

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#f1f5f9","primaryTextColor":"#0f172a","primaryBorderColor":"#334155","lineColor":"#475569","edgeLabelBackground":"#ffffff","textColor":"#0f172a","background":"#ffffff","actorBkg":"#f1f5f9","actorBorder":"#334155","actorTextColor":"#0f172a","signalColor":"#334155","signalTextColor":"#0f172a","noteBkgColor":"#ffffff","noteTextColor":"#0f172a","noteBorderColor":"#334155","attributeBackgroundColorOdd":"#f1f5f9","attributeBackgroundColorEven":"#ffffff"}}}%%
flowchart TD
  D0["Scheduled expiry or authorised recovery request"] --> D1{"Correct customer, current policy and operator authority?"}
  D1 -->|"No"| D2["Deny; no cross-customer fallback"]
  D1 -->|"Expiry"| D3["Expire customer dataset and actual derived copies together"]
  D3 --> D4["Apply 30-day audit and seven-day backup rules separately"]
  D1 -->|"Recovery"| D5["Restore correct customer backup into isolated verification context"]
  D5 --> D6["Reapply current dataset expiry and account permissions"]
  D6 --> D7{"Owner, source revisions and current policy checks pass?"}
  D7 -->|"No"| D8["Keep restored dataset inaccessible; record failure"]
  D7 -->|"Yes"| D9["Permit authorised access; record recovery time and data-loss evidence"]
  D4 --> D10["Verify expired content cannot be read or retrieved by AI"]
```

### Added-flow verification boundary

All ten flow diagrams, including H1–H8 and the two original core/staff flows,
rendered successfully on GitHub on 24 December 2026 with no Mermaid error. This
checks documentation rendering; no application/security test has been run. Feature/requirement/Jira coverage and needed tracker
corrections are in [pre-session-3-homework.md](pre-session-3-homework.md).
