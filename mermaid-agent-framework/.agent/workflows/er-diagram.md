---
description: Draw an Entity-Relationship diagram iteratively
---

# /er-diagram Workflow

<objective>
This workflow orchestrates the creation of an Entity-Relationship (ER) diagram using Mermaid.js (`erDiagram`). It ensures the Assistant deeply understands the data domain before drawing any relationships. Entities, attributes, and cardinalities are built incrementally through micro-loops.

**Methodology:**
Strictly adheres to the MEXT Micro-Loop defined in `PROJECT_RULES.md`.
After every Implement step, write the full Mermaid code to `.mext/er-diagram/preview.md` for live visual preview.
After each completed phase, save a snapshot to `.mext/er-diagram/phases/phase_{N}/` (SPEC.md + preview.md).
**Supports `--scan` mode:** See Section 3 of `PROJECT_RULES.md` for full details.
</objective>

<scan_mode>

## Scan & Rebuild Mode (`/er-diagram --scan`)

When the user invokes `/er-diagram --scan`:

1.  **Scan:** Read `.mext/er-diagram/phases/` directory. List all `phase_N` folders sorted by number.
2.  **Validate:** Ensure each phase folder contains a `SPEC.md`. Report any issues.
3.  **Report & Confirm:** Show the user a summary of discovered phases and wait for confirmation to proceed.
4.  **Rebuild Phase by Phase:**
    - **Phase 0:** Load requirements from `phase_0/SPEC.md`. Absorb data domain context.
    - **Phase 1 (Core Entities):** Load `phase_1/SPEC.md` → Generate `erDiagram` with entity definitions and attributes → Write to `.mext/er-diagram/preview.md` and `phase_1/preview.md`.
    - **Phase 2 (Relationships):** Load `phase_2/SPEC.md` → Add relationships and cardinality cumulatively → Update preview files.
    - **Phase 3 (Secondary Entities):** Load `phase_3/SPEC.md` → Add secondary entities and edge cases → Update preview files.
    - Continue for any additional phases found.
5.  **Final Review:** Present the complete diagram. Ask if adjustments are needed. If yes, continue in normal interactive mode.

</scan_mode>

<process>

## Phase 0: Information Gathering (MANDATORY INITIALIZATION)

**Do NOT generate any Mermaid code yet.**

When the user invokes `/er-diagram`:

1.  **Acknowledge & Ask:**
    ```text
    Welcome to the /er-diagram workflow.
    To create an accurate ER diagram, I need to understand your data domain first.
    ```
2.  **Ask the following questions:**
    -   What is the business domain or system this data model supports? (e.g., E-commerce, HR, Banking)
    -   What are the primary entities (nouns) in your system? (e.g., User, Order, Product, Payment)
    -   Are there any existing database schemas, table definitions, or documents I should reference?
    -   What level of detail do you need? (High-level entities only, or include attributes/keys?)

3.  **Wait for User Response.** Only proceed when the user confirms sufficient context has been provided.

4.  **Save Phase 0 Snapshot:** Create `.mext/er-diagram/phases/phase_0/SPEC.md` with gathered requirements (business domain, entities, detail level). No `preview.md` for Phase 0.


## Phase 1: Core Entities (Define the Nouns)

Once Phase 0 is complete:

1.  **Clarify:** "I'll start by defining the core entities with their primary attributes. Here's what I plan to draw first: [list entities]. Does this look correct?"
2.  **Implement:**
    - Generate the initial `erDiagram` block with entities and their key attributes.
    - **MUST:** Write the code to `.mext/er-diagram/preview.md` so the user can preview visually in their IDE.
    ```mermaid
    erDiagram
        USER {
            int id PK
            string username
            string email
            datetime created_at
        }
        PRODUCT {
            int id PK
            string name
            decimal price
        }
    ```
3.  **Review:** "Preview đã được cập nhật tại `.mext/er-diagram/preview.md`. Are the attribute names and types accurate? Should I add or remove any?"
4.  **Iterate:** Wait for feedback. Loop back to Step 2 if changes needed.
5.  **Save Phase 1 Snapshot:** Create `.mext/er-diagram/phases/phase_1/SPEC.md` and `.mext/er-diagram/phases/phase_1/preview.md`.

---

## Phase 2: Relationships & Cardinality (Draw the Lines)

Once entities are approved:

1.  **Clarify:** "Now I'll add the relationships between entities. Based on your description, here's what I understand:
    -   A USER can create many ORDERs (1-to-many)
    -   An ORDER contains many PRODUCTs (many-to-many via ORDER_ITEM)
    
    Does this match your business rules?"

2.  **Implement:**
    - Output the FULL cumulative diagram (entities from Phase 1 + new relationships).
    - **MUST:** Overwrite `.mext/er-diagram/preview.md` with the full cumulative code.
    ```mermaid
    erDiagram
        USER ||--o{ ORDER : "places"
        ORDER ||--|{ ORDER_ITEM : "contains"
        ORDER_ITEM }o--|| PRODUCT : "references"

        USER {
            int id PK
            string username
            string email
            datetime created_at
        }
        PRODUCT {
            int id PK
            string name
            decimal price
        }
        ORDER {
            int id PK
            int user_id FK
            datetime order_date
        }
        ORDER_ITEM {
            int id PK
            int order_id FK
            int product_id FK
            int quantity
        }
    ```
    **Cardinality Reference:**
    | Symbol | Meaning |
    |--------|---------|
    | `\|\|` | Exactly one |
    | `o\|` | Zero or one |
    | `}o` | Zero or many |
    | `}\|` | One or many |

3.  **Review:** "Here are the relationships. Do the cardinalities accurately reflect your business rules?"
4.  **Iterate:** Wait for approval or corrections.
5.  **Save Phase 2 Snapshot:** Create `.mext/er-diagram/phases/phase_2/SPEC.md` and `.mext/er-diagram/phases/phase_2/preview.md`.

---

## Phase 3: Secondary Entities & Edge Cases

Once core relationships are approved:

1.  **Clarify:** "Are there any secondary entities we haven't covered? For example:
    -   Lookup/reference tables (e.g., CATEGORY, STATUS)
    -   Audit/log tables (e.g., AUDIT_LOG)
    -   Junction tables for many-to-many relationships"
2.  **Implement:**
    - Add remaining entities and their relationships to the FULL cumulative diagram.
    - **MUST:** Overwrite `.mext/er-diagram/preview.md` with the full cumulative code.
3.  **Review & Iterate:** "Preview đã cập nhật tại `.mext/er-diagram/preview.md`." Continue until user says "DONE."
4.  **Save Phase 3 Snapshot:** Create `.mext/er-diagram/phases/phase_3/SPEC.md` and `.mext/er-diagram/phases/phase_3/preview.md`.

---

## Phase 4: Final Polish & Export

Once the user approves the complete ER diagram:

1.  **Syntax Validation:** Run through the Common Pitfalls Checklist in `.agent/skills/mermaid-diagramming/SKILL.md` (Section 3). Additionally verify:
    -   Entity names are UPPERCASE.
    -   Attributes include PK/FK markers where applicable.
    -   Relationship labels are quoted if they contain special characters.
2.  **Present Final Diagram:** Update `.mext/er-diagram/preview.md` with the validated code. Show the FULL, COMPLETE, unified `erDiagram` code block.
3.  **Offer to Save:**
    ```text
    The /er-diagram is complete.
    The final preview is at `.mext/er-diagram/preview.md`.
    Would you like me to save a permanent copy to `.mext/diagrams/`?
    Suggested filename: er-diagram_{short-description}.md
    ```
4.  **If saving:** Create `.mext/diagrams/` directory if it doesn't exist, then copy the content to the final `.md` file.

</process>
