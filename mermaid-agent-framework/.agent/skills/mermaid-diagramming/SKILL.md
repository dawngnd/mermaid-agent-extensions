---
description: Advanced strategies and robust syntax rules for generating error-free Mermaid.js diagrams.
---

# Mermaid Diagramming Skill

> **Goal:** Generate syntactically perfect, visually appealing, and highly communicative Mermaid.js code.

When a workflow requires generating a Mermaid diagram (e.g., `/system-architecture`, `/sequence-diagram`), you must adhere to these syntax and structural rules. Failing to do so often results in parsing errors.

## 1. Core Syntax Rules & Error Prevention

The most common failure point for Mermaid renders is improperly escaped characters in node labels.

### 1.1 Proper Quoting (CRUCIAL)
- **Rule:** If a node label contains ANY special characters (spaces, parentheses `()`, brackets `[]`, dashes `-`, colons `:`, periods `.`), **you MUST wrap the entire label text inside double quotes.**
- ✅ **Do:** `id1["User Flow (Auth)"]`
- ❌ **Don't:** `id1[User Flow (Auth)]` — will break the parser
- ✅ **Do:** `subgraph Backend["Core Backend Services"]`
- ❌ **Don't:** `subgraph Backend[Core Backend Services]`

### 1.2 Node ID Rules
- **Rule:** Node IDs must be alphanumeric (letters, numbers, underscores). No spaces, hyphens, or special characters in the ID itself.
- ✅ **Do:** `AuthService["Auth Service"]`
- ❌ **Don't:** `Auth-Service["Auth Service"]` — the hyphen in the ID breaks parsing
- ❌ **Don't:** `Auth Service["Auth Service"]` — spaces in ID break parsing

### 1.3 No HTML Tags in Nodes
- **Rule:** Avoid using raw HTML tags like `<br>` or `<b>` inside node labels unless specifically instructed.
- **Alternative:** Use short, concise labels. If multiline is needed, split into separate connected nodes.

### 1.4 Arrow Syntax Reference

#### Flowchart Arrows
| Syntax | Description |
|--------|-------------|
| `-->` | Solid arrow with arrowhead |
| `---` | Solid line without arrowhead |
| `-.->` | Dotted arrow with arrowhead |
| `-.-` | Dotted line without arrowhead |
| `==>` | Thick arrow with arrowhead |
| `<-->` | Bi-directional arrow |
| `-->|label|` | Arrow with inline label |

#### Sequence Diagram Arrows
| Syntax | Description |
|--------|-------------|
| `->>` | Solid arrow (synchronous request) |
| `-->>` | Dotted arrow (asynchronous response/return) |
| `-x` | Solid arrow with cross (lost message) |
| `--x` | Dotted arrow with cross |
| `-)` | Solid arrow with open head (async) |
| `--)` | Dotted arrow with open head (async) |

### 1.5 Subgraph Rules
- Always quote subgraph labels if they contain spaces: `subgraph SG["My Group Label"]`
- Subgraphs must be properly closed with `end`.
- Nesting subgraphs is allowed but keep depth ≤ 3 for readability.

---

## 2. Diagram-Specific Best Practices

### 2.1 System Architecture & Flowcharts (`flowchart TD` / `LR`)
- Orient top-down (`TD`) for hierarchies, and left-right (`LR`) for processes.
- **Subgraphs for Grouping:** Group related components logically using `subgraph`. This greatly enhances readability.
  ```mermaid
  flowchart TD
      subgraph Frontend["Frontend Client"]
          UI["React Interface"]
          State["Redux Store"]
          UI --> State
      end
  ```
- **Node Shapes for Semantics:**
  | Shape Syntax | Rendered Shape | Best Used For |
  |-------------|---------------|---------------|
  | `id[Label]` | Rectangle | Processes, services |
  | `id([Label])` | Rounded rectangle (Stadium) | Start/End points |
  | `id[(Label)]` | Cylinder | Databases, data stores |
  | `id{Label}` | Diamond | Decision / condition |
  | `id{{Label}}` | Hexagon | Preparatory steps |
  | `id>Label]` | Asymmetric | Signals, events |
  | `id[[Label]]` | Subroutine | Sub-processes |

### 2.2 Entity-Relationship Diagrams (`erDiagram`)
- **Rule:** Capitalize entity names (e.g., `USER`, `ORDER`).
- Include primary (`PK`) and foreign keys (`FK`) inside the entity block.
- **Cardinality Reference:**
  | Left | Right | Meaning |
  |------|-------|---------|
  | `\|\|` | `\|\|` | Exactly one to exactly one |
  | `\|\|` | `o{` | One to zero-or-many |
  | `\|\|` | `\|{` | One to one-or-many |
  | `o\|` | `o{` | Zero-or-one to zero-or-many |

  ```mermaid
  erDiagram
      USER ||--o{ POST : "creates"
      USER {
          int id PK
          string email
          string username
      }
      POST {
          int id PK
          int user_id FK
          string title
          text content
      }
  ```

### 2.3 Sequence Diagrams (`sequenceDiagram`)
- **Always** use `autonumber` at the start to make steps traceable.
- Use activation bars (`+`/`-`) to show when a participant is processing:
  - `->>+Target` activates Target
  - `-->>-Source` deactivates Source (response)
- Group complex logic using `alt`/`else`, `opt`, `loop`, or `par` blocks.
- **Always** cleanly close groupings with `end`.
- Add `Note over` or `Note right of` blocks to clarify business rules.
  ```mermaid
  sequenceDiagram
      autonumber
      actor User as End User
      participant API as API Gateway
      
      User->>+API: POST /login
      Note over API: Validates credentials
      alt Valid
          API-->>-User: 200 OK (JWT)
      else Invalid
          API-->>-User: 401 Unauthorized
      end
  ```

### 2.4 Activity Diagrams (`stateDiagram-v2`)
- Use `stateDiagram-v2` (not `stateDiagram`) for full feature support.
- Clearly define entry (`[*]`) and exit (`[*]`) points.
- **Decision Nodes:** Use `state stateName <<choice>>` for branching logic.
- **Parallel Processing:** Use `state forkName <<fork>>` and `state joinName <<join>>` for concurrent flows.
- **Nested States:** Use `state "Label" as id { ... }` for composite states.
- Use `note` to annotate specific transition criteria.
  ```mermaid
  stateDiagram-v2
      [*] --> Received
      Received --> Validating

      state PaymentGate <<choice>>
      Validating --> PaymentGate
      PaymentGate --> Processing: Payment OK
      PaymentGate --> Rejected: Payment Failed

      state PrepareShipment {
          state fork_ship <<fork>>
          state join_ship <<join>>
          fork_ship --> Packing
          fork_ship --> Labeling
          Packing --> join_ship
          Labeling --> join_ship
      }

      Processing --> PrepareShipment
      PrepareShipment --> Shipped
      Shipped --> [*]
      Rejected --> [*]
  ```

---

## 3. Common Pitfalls Checklist

Before presenting any Mermaid code, run through this checklist:

- [ ] **Quotes:** Are ALL labels with special characters wrapped in `"double quotes"`?
- [ ] **Node IDs:** Are all IDs alphanumeric (no spaces, no hyphens)?
- [ ] **Arrows:** Are arrow syntaxes consistent and correct for the diagram type?
- [ ] **Subgraph/State closures:** Is every `subgraph`, `state`, `alt`, `loop`, `par` properly closed with `end`?
- [ ] **Activation bars:** In Sequence Diagrams, is every `+` paired with a corresponding `-`?
- [ ] **Keywords as IDs:** Avoid using reserved words (`end`, `state`, `node`, `graph`, `subgraph`) as node IDs.
- [ ] **Semicolons:** Do NOT use semicolons at the end of Mermaid lines.
- [ ] **Cumulative Output:** Are you outputting the FULL diagram, not just a diff?

---

## 4. Formatting and Delivery

1. Always output the Mermaid code wrapped in triple backticks with the `mermaid` language identifier.
2. If the diagram is extremely complex (>50 nodes), consider breaking it into smaller sub-diagrams rather than creating an unreadable monolithic spiderweb.
3. Add `%%` comments in the Mermaid code to separate logical sections for readability.
4. Review the code against the **Common Pitfalls Checklist** (Section 3) before presenting it.
