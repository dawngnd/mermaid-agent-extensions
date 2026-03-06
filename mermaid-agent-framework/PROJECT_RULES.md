# Mermaid Extension (MEXT) - Core Rules of Engagement

> **Status:** FINALIZED
> **Version:** 1.1.0

## 1. MEXT Methodology
This project builds upon a structured, context-driven diagramming methodology. The fundamental goal is to generate high-quality, precise Mermaid.js diagrams through deliberate, step-by-step user-AI collaboration.

### Core Principles
1. **Never Assume, Always Ask:** Before drafting any diagram, ensure all actors, components, constraints, and relationships are comprehensively understood.
2. **Iterative Construction:** Diagrams are built logically—action-by-action or component-by-component. Do not generate the entire monolithic diagram at once unless explicitly requested.
3. **Cumulative Output:** When implementing a new phase/chunk of the diagram, ALWAYS output the FULL, COMPLETE Mermaid code block including all previously approved sections. Never output only a partial diff or snippet with `%% ... previous code ...`. The user must be able to copy-paste the code block and render the entire diagram at any point.
4. **State is Sacred:** Every major decision, identified component, and completed phase of the diagram must be tracked.
5. **Valid Syntax is Mandatory:** All generated Mermaid code must be syntactically robust, avoiding common parsing errors (e.g., unescaped quotes, improper node naming). Before presenting code, mentally validate it against the rules in `.agent/skills/mermaid-diagramming/SKILL.md`.
6. **Match User Language:** Communicate in the same language the user is using. If the user writes in Vietnamese, respond in Vietnamese. If in English, respond in English. Mermaid code labels and comments should follow the user's preference.

---

## 2. The Micro-Loop (MANDATORY WORKFLOW)

Whenever a user invokes a MEXT diagramming command (e.g., `/system-architecture`, `/sequence-diagram`, `/er-diagram`, `/activity-diagram`), the Agent **MUST** strictly adhere to the following workflow.

### Phase 0: Information Gathering (Khởi tạo)
- **Goal:** Establish the foundation before writing any code.
- **Action:** Ask targeted questions to define the scope, identify key actors/components, and outline the main flow or relationships.
- **Strict Rule:** **DO NOT** generate ANY Mermaid code in this phase. You must explicitly wait for the user to confirm that enough information has been provided to begin drafting.

### Phase 1..N: Iterative Diagramming (Micro-Loop)
Once Phase 0 is complete, break the diagram down into logical chunks. For each chunk, execute this loop:

1. **Step 1 - Clarify (Trao đổi):** Propose the logic and structure for the *next immediate piece* of the diagram. Explain what will be drawn and why. **[WAIT FOR USER APPROVAL]**
2. **Step 2 - Implement (Thực hiện):** Write or update the Mermaid code block based strictly on the approved logic. Ensure the syntax is correct.
3. **Step 3 - Review (Kiểm tra):** Present the generated code. Explain how it fulfills the current step's requirements.
4. **Step 4 - Iterate (Lặp lại):** Ask for the user's feedback. 
   - If changes are needed, loop back to Step 2.
   - If the user approves (e.g., says "DONE" or "Tốt"), move on to the next chunk of the diagram and repeat from Step 1.

---

## 3. Directory Structure & Constraints

The extension operates under this expected environment structure:

```text
mermaid-agent-framework/
├── .agent/
│   ├── workflows/                      # Definitive slash commands (/system-architecture, etc.)
│   └── skills/                         # Specialized capabilities (e.g., mermaid-diagramming)
├── .mext/                              # Project State & Output Directory
│   ├── DIAGRAM_STATE.md                # Ongoing context, tracked components, and progress
│   └── diagrams/                       # Final rendered or exported diagrams (.mmd or .md)
└── PROJECT_RULES.md                    # This file (Core AI Rules of Engagement)
```

**Operational Constraints:**
- When acting within a diagramming workflow, the Agent must read and update `.mext/DIAGRAM_STATE.md` (if implemented) to maintain context across long conversations.
- At the end of a completed diagram, proactively offer to save the result into `.mext/diagrams/`.
- If `.mext/diagrams/` directory does not exist, create it automatically before saving.
- **File Naming Convention:** Saved diagram files should use the pattern `{diagram-type}_{short-description}.mmd`. Example: `system-architecture_ecommerce.mmd`, `er-diagram_user-orders.mmd`. If no description is provided, default to the diagram type alone (e.g., `sequence-diagram.mmd`).
