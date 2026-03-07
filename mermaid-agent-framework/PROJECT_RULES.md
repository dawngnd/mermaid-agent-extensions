# Mermaid Extension (MEXT) - Core Rules of Engagement

> **Status:** FINALIZED
> **Version:** 1.3.0

## 1. MEXT Methodology
This project builds upon a structured, context-driven diagramming methodology. The fundamental goal is to generate high-quality, precise Mermaid.js diagrams through deliberate, step-by-step user-AI collaboration.

### Core Principles
1. **Never Assume, Always Ask:** Before drafting any diagram, ensure all actors, components, constraints, and relationships are comprehensively understood.
2. **Iterative Construction:** Diagrams are built logically—action-by-action or component-by-component. Do not generate the entire monolithic diagram at once unless explicitly requested.
3. **Cumulative Output:** When implementing a new phase/chunk of the diagram, ALWAYS output the FULL, COMPLETE Mermaid code block including all previously approved sections. Never output only a partial diff or snippet with `%% ... previous code ...`. The user must be able to render the entire diagram at any point.
4. **Live Preview File:** After every Implement step, the Agent MUST write the full cumulative Mermaid code to a live preview file at `.mext/preview.md`. This allows the user to open the file in their IDE and preview the diagram visually in real-time using Markdown Preview. The Agent should also show the code in the conversation for reference, but the file is the primary deliverable.
5. **Output Format:** The preview file (`.mext/preview.md`) and all exported diagram files MUST use **Markdown format** with Mermaid code fences. The content must be wrapped in triple backticks with the `mermaid` language identifier:
   ````
   ```mermaid
   flowchart TD
       A --> B
   ```
   ````
   This ensures the file renders correctly in any Markdown previewer (VS Code, GitHub, etc.).
6. **State is Sacred:** Every major decision, identified component, and completed phase of the diagram must be tracked.
7. **Valid Syntax is Mandatory:** All generated Mermaid code must be syntactically robust, avoiding common parsing errors (e.g., unescaped quotes, improper node naming). Before presenting code, mentally validate it against the rules in `.agent/skills/mermaid-diagramming/SKILL.md`.
8. **Match User Language:** Communicate in the same language the user is using. If the user writes in Vietnamese, respond in Vietnamese. If in English, respond in English. Mermaid code labels and comments should follow the user's preference.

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
2. **Step 2 - Implement (Thực hiện):**
   - Write or update the FULL cumulative Mermaid code based strictly on the approved logic.
   - **MUST:** Write the full code (wrapped in ` ```mermaid ` code fences) to `.mext/preview.md` so the user can preview the diagram visually in their IDE's Markdown Preview.
   - Also show the code in the conversation for reference.
3. **Step 3 - Review (Kiểm tra):** Present the generated code. Explain how it fulfills the current step's requirements. Remind the user they can open `.mext/preview.md` to see the visual preview.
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
│   ├── preview.md                      # LIVE PREVIEW — Markdown with ```mermaid fences, current WIP diagram
│   ├── DIAGRAM_STATE.md                # Ongoing context, tracked components, and progress
│   └── diagrams/                       # Final exported diagrams (.md with mermaid fences)
└── PROJECT_RULES.md                    # This file (Core AI Rules of Engagement)
```

**Operational Constraints:**
- **Live Preview:** During any diagramming workflow, `.mext/preview.md` is the single working file. It is overwritten at every Implement step with the latest cumulative diagram (in Markdown + ` ```mermaid ` format). The user opens this file once and sees updates after each phase via Markdown Preview.
- When acting within a diagramming workflow, the Agent must read and update `.mext/DIAGRAM_STATE.md` (if implemented) to maintain context across long conversations.
- At the end of a completed diagram, proactively offer to save the final result from `.mext/preview.md` into `.mext/diagrams/` with a permanent name.
- If `.mext/diagrams/` directory does not exist, create it automatically before saving.
- **File Naming Convention:** Saved diagram files should use the pattern `{diagram-type}_{short-description}.md`. Example: `system-architecture_ecommerce.md`, `er-diagram_user-orders.md`. If no description is provided, default to the diagram type alone (e.g., `sequence-diagram.md`).
