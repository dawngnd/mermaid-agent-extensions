# Mermaid Extension (MEXT) - Core Rules of Engagement

> **Status:** FINALIZED
> **Version:** 1.6.0

## 1. MEXT Methodology
This project builds upon a structured, context-driven diagramming methodology. The fundamental goal is to generate high-quality, precise Mermaid.js diagrams through deliberate, step-by-step user-AI collaboration.

### Core Principles
1. **Never Assume, Always Ask:** Before drafting any diagram, ensure all actors, components, constraints, and relationships are comprehensively understood.
2. **Iterative Construction:** Diagrams are built logically—action-by-action or component-by-component. Do not generate the entire monolithic diagram at once unless explicitly requested.
3. **Cumulative Output:** When implementing a new phase/chunk of the diagram, ALWAYS output the FULL, COMPLETE Mermaid code block including all previously approved sections. Never output only a partial diff or snippet with `%% ... previous code ...`. The user must be able to render the entire diagram at any point.
4. **Live Preview File:** After every Implement step, the Agent MUST write the full cumulative Mermaid code to the workflow's live preview file at `.mext/{workflow-name}/preview.md`. This allows the user to open the file in their IDE and preview the diagram visually in real-time using Markdown Preview. The Agent should also show the code in the conversation for reference, but the file is the primary deliverable.
5. **Output Format:** All preview and exported diagram files MUST use **Markdown format** with Mermaid code fences. The content must be wrapped in triple backticks with the `mermaid` language identifier:
   ````
   ```mermaid
   flowchart TD
       A --> B
   ```
   ````
   This ensures the file renders correctly in any Markdown previewer (VS Code, GitHub, etc.).
6. **Phase History:** After completing each phase (including Phase 0), the Agent MUST create a snapshot folder at `.mext/{workflow-name}/phases/phase_{number}/` containing:
   - `SPEC.md` — A record of the Clarify discussion for that phase: what was proposed, what the user said, what was decided.
   - `preview.md` — A snapshot of the cumulative Mermaid diagram at the end of that phase (same format as the live preview). For Phase 0, this file is omitted since no diagram exists yet.
   
   This provides a complete audit trail of decisions and diagram evolution across all phases.
7. **Workflow Isolation:** Each workflow (e.g., `/system-architecture`, `/er-diagram`) stores its data in its own subfolder under `.mext/`. This allows users to run multiple different workflows in the same project without conflicts. Each workflow has its own `preview.md` and `phases/` directory.
8. **State is Sacred:** Every major decision, identified component, and completed phase of the diagram must be tracked.
9. **Valid Syntax is Mandatory:** All generated Mermaid code must be syntactically robust, avoiding common parsing errors (e.g., unescaped quotes, improper node naming). Before presenting code, mentally validate it against the rules in `.agent/skills/mermaid-diagramming/SKILL.md`.
10. **Match User Language:** Communicate in the same language the user is using. If the user writes in Vietnamese, respond in Vietnamese. If in English, respond in English. Mermaid code labels and comments should follow the user's preference.

---

## 2. The Micro-Loop (MANDATORY WORKFLOW)

Whenever a user invokes a MEXT diagramming command (e.g., `/system-architecture`, `/sequence-diagram`, `/er-diagram`, `/activity-diagram`), the Agent **MUST** strictly adhere to the following workflow.

**Note:** Replace `{workflow-name}` below with the actual workflow identifier (e.g., `system-architecture`, `er-diagram`, `sequence-diagram`, `activity-diagram`).

### Phase 0: Information Gathering (Khởi tạo)
- **Goal:** Establish the foundation before writing any code.
- **Action:** Ask targeted questions to define the scope, identify key actors/components, and outline the main flow or relationships.
- **Strict Rule:** **DO NOT** generate ANY Mermaid code in this phase. You must explicitly wait for the user to confirm that enough information has been provided to begin drafting.
- **On Completion:** Create `.mext/{workflow-name}/phases/phase_0/SPEC.md` containing a summary of all gathered requirements, actors, components, and constraints discussed.

### Phase 1..N: Iterative Diagramming (Micro-Loop)
Once Phase 0 is complete, break the diagram down into logical chunks. For each chunk, execute this loop:

1. **Step 1 - Clarify (Trao đổi):** Propose the logic and structure for the *next immediate piece* of the diagram. Explain what will be drawn and why. **[WAIT FOR USER APPROVAL]**
2. **Step 2 - Implement (Thực hiện):**
   - Write or update the FULL cumulative Mermaid code based strictly on the approved logic.
   - **MUST:** Write the full code (wrapped in ` ```mermaid ` code fences) to `.mext/{workflow-name}/preview.md` so the user can preview the diagram visually in their IDE's Markdown Preview.
   - Also show the code in the conversation for reference.
3. **Step 3 - Review (Kiểm tra):** Present the generated code. Explain how it fulfills the current step's requirements. Remind the user they can open `.mext/{workflow-name}/preview.md` to see the visual preview.
4. **Step 4 - Iterate (Lặp lại):** Ask for the user's feedback. 
   - If changes are needed, loop back to Step 2.
   - If the user approves (e.g., says "DONE" or "Tốt"), move on to the next chunk of the diagram and repeat from Step 1.
5. **Step 5 - Save Phase Snapshot:** When the user approves and before moving to the next phase, create `.mext/{workflow-name}/phases/phase_{N}/` containing:
   - `SPEC.md` — Record of the Clarify discussion: what was proposed, user feedback, and final decision.
   - `preview.md` — Snapshot of the cumulative diagram at this phase's completion.

---

## 3. Scan & Rebuild Mode (`--scan`)

Any workflow command can be invoked with the `--scan` flag (e.g., `/er-diagram --scan`, `/system-architecture --scan`).

### Purpose
Rebuild a diagram automatically from previously saved Phase SPECs, without re-asking the user all the questions from scratch. This is useful for:
- **Resuming work** across different sessions
- **Regenerating diagrams** after editing a SPEC manually
- **Quick rebuilds** without repeating the entire conversation

### Scan Workflow

When a user invokes `/{workflow-name} --scan`:

1. **Scan:** Read the `.mext/{workflow-name}/phases/` directory. List all `phase_N` folders sorted by number.
2. **Validate:** Check that each phase folder contains a `SPEC.md`. Report any missing or malformed specs to the user.
3. **Report:** Show the user a summary of discovered phases:
   ```text
   🔍 Scan Results for /{workflow-name}:
   Found N phases:
     - phase_0: [brief summary from SPEC.md]
     - phase_1: [brief summary from SPEC.md]
     - phase_2: [brief summary from SPEC.md]
     - ...
   
   Ready to rebuild. Proceed? [Y/n]
   ```
4. **Wait for User Confirmation.** The user must approve before the rebuild begins.
5. **Rebuild Phase by Phase:**
   - **Phase 0:** Load `SPEC.md` → Read and absorb the requirements. No diagram generated.
   - **Phase 1..N:** For each subsequent phase:
     a. Load `SPEC.md` → Read the Clarify decisions from the spec.
     b. **Implement:** Generate the cumulative Mermaid diagram based on the loaded spec and all previous phases.
     c. **Write Preview:** Overwrite `.mext/{workflow-name}/preview.md` with the latest cumulative diagram.
     d. **Write Phase Snapshot:** Overwrite `.mext/{workflow-name}/phases/phase_{N}/preview.md` with the diagram at this point.
     e. **Brief Status Update:** Tell the user which phase was completed (no need to wait for approval during scan rebuild).
6. **Final Review:** After all phases are rebuilt:
   - Present the complete, final diagram.
   - Remind the user the preview is at `.mext/{workflow-name}/preview.md`.
   - Ask if any adjustments are needed. If yes, continue in normal interactive Micro-Loop mode from the last phase.

### Key Differences from Normal Mode

| Aspect | Normal Mode | Scan Mode (`--scan`) |
|--------|-------------|----------------------|
| Phase 0 | Ask questions interactively | Load from `phase_0/SPEC.md` |
| Clarify Step | Propose & wait for approval | Read from saved `SPEC.md` |
| User Interaction | Required at every step | Only at scan report + final review |
| SPEC.md | Created new | Read existing (not overwritten unless user requests changes) |
| preview.md | Updated per phase | Regenerated per phase from specs |

---

## 4. Directory Structure & Constraints

The extension operates under this expected environment structure:

```text
mermaid-agent-framework/
├── .agent/
│   ├── workflows/                          # Definitive slash commands
│   └── skills/                             # Specialized capabilities
├── .mext/                                  # Project State & Output Directory
│   ├── system-architecture/                # Data for /system-architecture workflow
│   │   ├── preview.md                      # Live preview for this workflow
│   │   └── phases/
│   │       ├── phase_0/
│   │       │   └── SPEC.md                 # Requirements gathered
│   │       ├── phase_1/
│   │       │   ├── SPEC.md                 # Clarify discussion
│   │       │   └── preview.md              # Diagram snapshot
│   │       └── ...
│   ├── er-diagram/                         # Data for /er-diagram workflow
│   │   ├── preview.md
│   │   └── phases/...
│   ├── sequence-diagram/                   # Data for /sequence-diagram workflow
│   │   ├── preview.md
│   │   └── phases/...
│   ├── activity-diagram/                   # Data for /activity-diagram workflow
│   │   ├── preview.md
│   │   └── phases/...
│   └── diagrams/                           # Final exported diagrams (all workflows)
└── PROJECT_RULES.md                        # This file
```

**Operational Constraints:**
- **Workflow Isolation:** Each workflow operates in its own `.mext/{workflow-name}/` folder. Multiple workflows can run in parallel without conflicts.
- **Live Preview:** Each workflow has its own `preview.md` that is overwritten at every Implement step with the latest cumulative diagram. The user opens `.mext/{workflow-name}/preview.md` to see updates via Markdown Preview.
- **Phase Snapshots:** Each completed phase creates a snapshot in `.mext/{workflow-name}/phases/phase_{N}/`. This allows the user to review the entire decision history and diagram evolution at any time.
- **Scan & Rebuild:** Use `--scan` flag to rebuild a diagram from existing phase specs without re-asking questions.
- At the end of a completed diagram, proactively offer to save the final result into `.mext/diagrams/` with a permanent name.
- If any directory does not exist, create it automatically before saving.
- **File Naming Convention:** Saved diagram files should use the pattern `{workflow-name}_{short-description}.md`. Example: `system-architecture_ecommerce.md`, `er-diagram_user-orders.md`. If no description is provided, default to the workflow name alone (e.g., `sequence-diagram.md`).
