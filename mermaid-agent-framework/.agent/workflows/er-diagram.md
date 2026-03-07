---
description: Draw an Entity-Relationship diagram iteratively
---

# /er-diagram Workflow

<objective>
This workflow orchestrates the creation of an Entity-Relationship (ER) diagram using Mermaid.js (`erDiagram`). It ensures the Assistant deeply understands the data domain before drawing any relationships. Entities, attributes, and cardinalities are built incrementally through micro-loops.

**Methodology:**
Strictly adheres to the MEXT Micro-Loop defined in `PROJECT_RULES.md`.
After every Implement step, write the full Mermaid code to `.mext/preview.md` for live visual preview.
</objective>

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

---

## Phase 1: Core Entities (Define the Nouns)

Once Phase 0 is complete:

1.  **Clarify:** "I'll start by defining the core entities with their primary attributes. Here's what I plan to draw first: [list entities]. Does this look correct?"
2.  **Implement:**
    - Generate the initial `erDiagram` block with entities and their key attributes.
    - **MUST:** Write the code to `.mext/preview.md` so the user can preview visually in their IDE.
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
3.  **Review:** "Preview đã được cập nhật tại `.mext/preview.md`. Are the attribute names and types accurate? Should I add or remove any?"
4.  **Iterate:** Wait for feedback. Loop back to Step 2 if changes needed.

---

## Phase 2: Relationships & Cardinality (Draw the Lines)

Once entities are approved:

1.  **Clarify:** "Now I'll add the relationships between entities. Based on your description, here's what I understand:
    -   A USER can create many ORDERs (1-to-many)
    -   An ORDER contains many PRODUCTs (many-to-many via ORDER_ITEM)
    
    Does this match your business rules?"

2.  **Implement:**
    - Output the FULL cumulative diagram (entities from Phase 1 + new relationships).
    - **MUST:** Overwrite `.mext/preview.md` with the full cumulative code.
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

---

## Phase 3: Secondary Entities & Edge Cases

Once core relationships are approved:

1.  **Clarify:** "Are there any secondary entities we haven't covered? For example:
    -   Lookup/reference tables (e.g., CATEGORY, STATUS)
    -   Audit/log tables (e.g., AUDIT_LOG)
    -   Junction tables for many-to-many relationships"
2.  **Implement:**
    - Add remaining entities and their relationships to the FULL cumulative diagram.
    - **MUST:** Overwrite `.mext/preview.md` with the full cumulative code.
3.  **Review & Iterate:** "Preview đã cập nhật tại `.mext/preview.md`." Continue until user says "DONE."

---

## Phase 4: Final Polish & Export

Once the user approves the complete ER diagram:

1.  **Syntax Validation:** Run through the Common Pitfalls Checklist in `.agent/skills/mermaid-diagramming/SKILL.md` (Section 3). Additionally verify:
    -   Entity names are UPPERCASE.
    -   Attributes include PK/FK markers where applicable.
    -   Relationship labels are quoted if they contain special characters.
2.  **Present Final Diagram:** Update `.mext/preview.md` with the validated code. Show the FULL, COMPLETE, unified `erDiagram` code block.
3.  **Offer to Save:**
    ```text
    The /er-diagram is complete.
    The final preview is at `.mext/preview.md`.
    Would you like me to save a permanent copy to `.mext/diagrams/`?
    Suggested filename: er-diagram_{short-description}.md
    ```
4.  **If saving:** Create `.mext/diagrams/` directory if it doesn't exist, then copy the content to the final `.md` file.

</process>
