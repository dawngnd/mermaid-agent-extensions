---
description: Draw a Sequence Diagram iteratively
---

# /sequence-diagram Workflow

<objective>
This workflow orchestrates the creation of a Sequence Diagram using Mermaid.js (`sequenceDiagram`). It maps the interactions between actors/systems over time. Messages, responses, and conditional logic are built step-by-step through the MEXT Micro-Loop.

**Methodology:**
Strictly adheres to the MEXT Micro-Loop defined in `PROJECT_RULES.md`.
After every Implement step, write the full Mermaid code to `.mext/sequence-diagram/preview.md` for live visual preview.
After each completed phase, save a snapshot to `.mext/sequence-diagram/phases/phase_{N}/` (SPEC.md + preview.md).
**Supports `--scan` mode:** See Section 3 of `PROJECT_RULES.md` for full details.
</objective>

<scan_mode>

## Scan & Rebuild Mode (`/sequence-diagram --scan`)

When the user invokes `/sequence-diagram --scan`:

1.  **Scan:** Read `.mext/sequence-diagram/phases/` directory. List all `phase_N` folders sorted by number.
2.  **Validate:** Ensure each phase folder contains a `SPEC.md`. Report any issues.
3.  **Report & Confirm:** Show the user a summary of discovered phases and wait for confirmation to proceed.
4.  **Rebuild Phase by Phase:**
    - **Phase 0:** Load requirements from `phase_0/SPEC.md`. Absorb scenario context.
    - **Phase 1 (Participants):** Load `phase_1/SPEC.md` → Generate `sequenceDiagram` with participants and trigger → Write to `.mext/sequence-diagram/preview.md` and `phase_1/preview.md`.
    - **Phase 2 (Happy Path):** Load `phase_2/SPEC.md` → Add main message flow cumulatively → Update preview files.
    - **Phase 3 (Error Handling):** Load `phase_3/SPEC.md` → Add conditional branches (`alt`/`else`) → Update preview files.
    - **Phase 4 (Loops/Parallel):** Load `phase_4/SPEC.md` → Add `loop`/`par`/`Note` blocks → Update preview files.
    - Continue for any additional phases found.
5.  **Final Review:** Present the complete diagram. Ask if adjustments are needed. If yes, continue in normal interactive mode.

</scan_mode>

<process>

## Phase 0: Information Gathering (MANDATORY INITIALIZATION)

**Do NOT generate any Mermaid code yet.**

When the user invokes `/sequence-diagram`:

1.  **Acknowledge & Ask:**
    ```text
    Welcome to the /sequence-diagram workflow.
    To map out this interaction flow accurately, I need to understand the scenario first.
    ```
2.  **Ask the following questions:**
    -   What specific use case or scenario does this diagram describe? (e.g., "User Login Flow", "Payment Processing", "Order Placement")
    -   Who are the participants/actors? (e.g., User, Browser, API Gateway, Auth Service, Database)
    -   What is the trigger that starts this flow? (e.g., User clicks "Login")
    -   Are there any conditional branches (if/else), loops, or parallel operations in this flow?
    -   What is the expected end state? (e.g., "User receives JWT token", "Order is confirmed")

3.  **Wait for User Response.** Only move to Phase 1 when sufficient context is gathered.

4.  **Save Phase 0 Snapshot:** Create `.mext/sequence-diagram/phases/phase_0/SPEC.md` with gathered requirements (use case, participants, trigger, branches, end state). No `preview.md` for Phase 0.


## Phase 1: Define Participants & Opening Message

Once Phase 0 is complete:

1.  **Clarify:** "I'll start by defining the participants (actors/systems) and the very first message that triggers the flow. Here's my plan: [list participants]. Is this correct?"
2.  **Implement:**
    - Generate the initial `sequenceDiagram` block.
    - **MUST:** Write the code to `.mext/sequence-diagram/preview.md` so the user can preview visually in their IDE.
    ```mermaid
    sequenceDiagram
        autonumber
        actor User as End User
        participant Browser as Web Browser
        participant API as API Gateway
        participant Auth as Auth Service
        participant DB as User Database

        User->>Browser: Clicks "Login"
    ```
3.  **Review:** "Preview đã được cập nhật tại `.mext/sequence-diagram/preview.md`. Are the participant names and roles accurate?"
4.  **Iterate:** Wait for feedback.
5.  **Save Phase 1 Snapshot:** Create `.mext/sequence-diagram/phases/phase_1/SPEC.md` and `.mext/sequence-diagram/phases/phase_1/preview.md`.

---

## Phase 2: Main Flow (The Happy Path)

Once participants are approved:

1.  **Clarify:** "Now I'll map the main success path, message by message. Here's the next set of interactions I plan to draw: [describe 3-5 messages]. Does this match your expected flow?"
2.  **Implement:**
    - Add messages sequentially. Use activation bars (`+`/`-`) to show processing time.
    - **MUST:** Overwrite `.mext/sequence-diagram/preview.md` with the full cumulative code.
    ```mermaid
    sequenceDiagram
        autonumber
        %% ... participants ...
        User->>Browser: Clicks "Login"
        Browser->>+API: POST /api/login {email, password}
        API->>+Auth: validateCredentials(email, password)
        Auth->>+DB: SELECT * FROM users WHERE email = ?
        DB-->>-Auth: User record
        Auth-->>-API: JWT Token
        API-->>-Browser: 200 OK {token}
        Browser->>User: Redirect to Dashboard
    ```
3.  **Review:** "This is the happy path. Does the message sequence look correct? Should I add error handling or conditional branches next?"
4.  **Iterate:** Wait for approval.
5.  **Save Phase 2 Snapshot:** Create `.mext/sequence-diagram/phases/phase_2/SPEC.md` and `.mext/sequence-diagram/phases/phase_2/preview.md`.

---

## Phase 3: Error Handling & Conditional Branches

Once the happy path is approved:

1.  **Clarify:** "Now I'll add conditional logic. For example:
    -   What happens if credentials are invalid?
    -   What happens if the user is locked out?
    -   Are there any timeout scenarios?"
2.  **Implement:**
    - Output the FULL cumulative diagram (Phase 1 + Phase 2 + new conditional blocks). Use `alt`/`else`, `opt`, or `break` blocks.
    - **MUST:** Overwrite `.mext/sequence-diagram/preview.md` with the full cumulative code.
    ```mermaid
    sequenceDiagram
        autonumber
        actor User as End User
        participant Browser as Web Browser
        participant API as API Gateway
        participant Auth as Auth Service
        participant DB as User Database

        User->>Browser: Clicks "Login"
        Browser->>+API: POST /api/login {email, password}
        API->>+Auth: validateCredentials(email, password)
        Auth->>+DB: SELECT * FROM users WHERE email = ?
        DB-->>-Auth: User record

        alt Valid Credentials
            Auth-->>-API: JWT Token
            API-->>-Browser: 200 OK {token}
            Browser->>User: Redirect to Dashboard
        else Invalid Credentials
            Auth-->>-API: Error Invalid
            API-->>-Browser: 401 Unauthorized
            Browser->>User: Show error message
        end
    ```
3.  **Review:** "Here are the conditional branches. Do they cover all the edge cases you need?"
4.  **Iterate:** Continue until all branches are covered.
5.  **Save Phase 3 Snapshot:** Create `.mext/sequence-diagram/phases/phase_3/SPEC.md` and `.mext/sequence-diagram/phases/phase_3/preview.md`.

---

## Phase 4: Loops, Parallel, & Notes (Optional Enhancements)

If applicable:

1.  **Clarify:** "Are there any repeating actions (loops), parallel processes, or important notes we should add?"
2.  **Implement:**
    - Output the FULL cumulative diagram with added `loop`, `par`, or `Note` blocks as needed.
    - **MUST:** Overwrite `.mext/sequence-diagram/preview.md` with the full cumulative code.
3.  **Review & Iterate.**
4.  **Save Phase 4 Snapshot:** Create `.mext/sequence-diagram/phases/phase_4/SPEC.md` and `.mext/sequence-diagram/phases/phase_4/preview.md`.

---

## Phase 5: Final Polish & Export

Once the user approves the complete sequence:

1.  **Syntax Validation:** Run through the Common Pitfalls Checklist in `.agent/skills/mermaid-diagramming/SKILL.md` (Section 3). Additionally verify:
    -   `autonumber` is present.
    -   Activation bars (`+`/`-`) are properly paired.
    -   All `alt`/`loop`/`par` blocks are properly closed with `end`.
    -   Arrow types are consistent (`->>` for sync, `-->>` for responses).
2.  **Present Final Diagram:** Update `.mext/sequence-diagram/preview.md` with the validated code. Show the FULL, COMPLETE, unified `sequenceDiagram` code block.
3.  **Offer to Save:**
    ```text
    The /sequence-diagram is complete.
    The final preview is at `.mext/sequence-diagram/preview.md`.
    Would you like me to save a permanent copy to `.mext/diagrams/`?
    Suggested filename: sequence-diagram_{short-description}.md
    ```
4.  **If saving:** Create `.mext/diagrams/` directory if it doesn't exist, then copy the content to the final `.md` file.

</process>
