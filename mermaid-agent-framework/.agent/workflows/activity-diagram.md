---
description: Draw an Activity Diagram iteratively
---

# /activity-diagram Workflow

<objective>
This workflow orchestrates the creation of an Activity Diagram using Mermaid.js (`stateDiagram-v2`). It models the flow of activities, decisions, and states within a process or business workflow. Each state, transition, and decision fork is built incrementally through the MEXT Micro-Loop.

**Methodology:**
Strictly adheres to the MEXT Micro-Loop defined in `PROJECT_RULES.md`.
After every Implement step, write the full Mermaid code to `.mext/activity-diagram/preview.md` for live visual preview.
After each completed phase, save a snapshot to `.mext/activity-diagram/phases/phase_{N}/` (SPEC.md + preview.md).
**Supports `--scan` mode:** See Section 3 of `PROJECT_RULES.md` for full details.
</objective>

<scan_mode>

## Scan & Rebuild Mode (`/activity-diagram --scan`)

When the user invokes `/activity-diagram --scan`:

1.  **Scan:** Read `.mext/activity-diagram/phases/` directory. List all `phase_N` folders sorted by number.
2.  **Validate:** Ensure each phase folder contains a `SPEC.md`. Report any issues.
3.  **Report & Confirm:** Show the user a summary of discovered phases and wait for confirmation to proceed.
4.  **Rebuild Phase by Phase:**
    - **Phase 0:** Load requirements from `phase_0/SPEC.md`. Absorb process/workflow context.
    - **Phase 1 (Start State):** Load `phase_1/SPEC.md` → Generate `stateDiagram-v2` with entry point and first activity → Write to `.mext/activity-diagram/preview.md` and `phase_1/preview.md`.
    - **Phase 2 (Decisions):** Load `phase_2/SPEC.md` → Add decision points (`<<choice>>`) cumulatively → Update preview files.
    - **Phase 3 (Parallel):** Load `phase_3/SPEC.md` → Add fork/join parallel activities → Update preview files.
    - **Phase 4 (End States):** Load `phase_4/SPEC.md` → Add terminal states and edge cases → Update preview files.
    - Continue for any additional phases found.
5.  **Final Review:** Present the complete diagram. Ask if adjustments are needed. If yes, continue in normal interactive mode.

</scan_mode>

<process>

## Phase 0: Information Gathering (MANDATORY INITIALIZATION)

**Do NOT generate any Mermaid code yet.**

When the user invokes `/activity-diagram`:

1.  **Acknowledge & Ask:**
    ```text
    Welcome to the /activity-diagram workflow.
    To model this process accurately, I need to understand the business flow first.
    ```
2.  **Ask the following questions:**
    -   What business process or workflow does this diagram represent? (e.g., "Order Fulfillment", "Leave Approval", "CI/CD Pipeline")
    -   What is the starting event or trigger? (e.g., "Customer places an order")
    -   What is the desired end state? (e.g., "Order is delivered", "Leave is approved/rejected")
    -   Are there any decision points (if/else forks) in this process?
    -   Are there any parallel activities (things that happen simultaneously)?
    -   Who are the responsible actors at each stage? (Optional: for swimlane consideration)

3.  **Wait for User Response.** Only proceed when the user confirms enough context.

4.  **Save Phase 0 Snapshot:** Create `.mext/activity-diagram/phases/phase_0/SPEC.md` with gathered requirements (process, trigger, end state, decision points, parallel activities). No `preview.md` for Phase 0.


## Phase 1: Define Start State & Initial Activity

Once Phase 0 is complete:

1.  **Clarify:** "I'll start by defining the entry point and the very first activity in the process. Here's what I plan: [describe]. Does this match?"
2.  **Implement:**
    - Generate the initial `stateDiagram-v2` block.
    - **MUST:** Write the code to `.mext/activity-diagram/preview.md` so the user can preview visually in their IDE.
    ```mermaid
    stateDiagram-v2
        [*] --> OrderReceived: Customer places order
        OrderReceived --> ValidatingOrder: System validates

        state OrderReceived {
            [*] --> CheckInventory
            CheckInventory --> CheckPayment
        }
    ```
3.  **Review:** "Preview đã được cập nhật tại `.mext/activity-diagram/preview.md`. Is the entry event and first activity correct?"
4.  **Iterate:** Wait for feedback.
5.  **Save Phase 1 Snapshot:** Create `.mext/activity-diagram/phases/phase_1/SPEC.md` and `.mext/activity-diagram/phases/phase_1/preview.md`.

---

## Phase 2: Main Flow & Decision Points

Once the starting activity is approved:

1.  **Clarify:** "Now I'll add the main flow including any decision forks. Based on your description:
    -   After [Activity A], the process branches based on [Condition].
    -   Path 1: [Happy path]
    -   Path 2: [Alternative path]
    
    Is this logic correct?"

2.  **Implement:**
    - Output the FULL cumulative diagram (Phase 1 + new decision nodes). Use `state <<choice>>` for decision nodes.
    - **MUST:** Overwrite `.mext/activity-diagram/preview.md` with the full cumulative code.
    ```mermaid
    stateDiagram-v2
        [*] --> OrderReceived: Customer places order
        OrderReceived --> ValidatingOrder: System validates

        state OrderReceived {
            [*] --> CheckInventory
            CheckInventory --> CheckPayment
        }

        ValidatingOrder --> PaymentCheck
        state PaymentCheck <<choice>>
        PaymentCheck --> Processing: Payment Valid
        PaymentCheck --> Rejected: Payment Failed

        Processing --> Shipping
        Rejected --> [*]
    ```
3.  **Review:** "Here are the decision branches. Do they accurately represent the business logic?"
4.  **Iterate:** Wait for approval or corrections.
5.  **Save Phase 2 Snapshot:** Create `.mext/activity-diagram/phases/phase_2/SPEC.md` and `.mext/activity-diagram/phases/phase_2/preview.md`.

---

## Phase 3: Parallel Activities & Concurrent Flows

If the process has simultaneous activities:

1.  **Clarify:** "Are there activities that happen in parallel? For example:
    -   While the warehouse prepares the package, the system sends a confirmation email.
    -   Both must complete before shipping can begin."
2.  **Implement:**
    - Output the FULL cumulative diagram with fork/join to model concurrency.
    - **MUST:** Overwrite `.mext/activity-diagram/preview.md` with the full cumulative code.
    ```mermaid
    stateDiagram-v2
        Processing --> PrepareParallel

        state PrepareParallel {
            state fork_prep <<fork>>
            state join_prep <<join>>
            
            fork_prep --> PackagePrep: Warehouse
            fork_prep --> SendConfirmation: Email Service

            PackagePrep --> join_prep
            SendConfirmation --> join_prep
        }
        
        PrepareParallel --> ReadyToShip
    ```
3.  **Review:** "Here are the parallel activities. Does this correctly represent the concurrent processes?"
4.  **Iterate:** Continue until all parallel paths are covered.
5.  **Save Phase 3 Snapshot:** Create `.mext/activity-diagram/phases/phase_3/SPEC.md` and `.mext/activity-diagram/phases/phase_3/preview.md`.

---

## Phase 4: End States & Edge Cases

Once the main flow and branches are approved:

1.  **Clarify:** "Let's define the end states and handle edge cases:
    -   What are all possible terminal states? (e.g., Delivered, Cancelled, Refunded)
    -   Are there any timeout or retry loops?"
2.  **Implement:**
    - Output the FULL cumulative diagram (all previous phases + terminal states and edge cases).
    - **MUST:** Overwrite `.mext/activity-diagram/preview.md` with the full cumulative code.
3.  **Review:** "Here are the end states and edge cases. Does this cover all the terminal conditions?"
4.  **Iterate:** Wait for final approval.
5.  **Save Phase 4 Snapshot:** Create `.mext/activity-diagram/phases/phase_4/SPEC.md` and `.mext/activity-diagram/phases/phase_4/preview.md`.

---

## Phase 5: Final Polish & Export

Once the user approves the complete activity diagram:

1.  **Syntax Validation:** Run through the Common Pitfalls Checklist in `.agent/skills/mermaid-diagramming/SKILL.md` (Section 3). Additionally verify:
    -   `[*]` is used for start and end states.
    -   All `state` blocks and nested states are properly closed.
    -   `<<choice>>`, `<<fork>>`, and `<<join>>` stereotypes are correctly applied.
    -   Node labels with special characters are properly quoted.
2.  **Present Final Diagram:** Update `.mext/activity-diagram/preview.md` with the validated code. Show the FULL, COMPLETE, unified `stateDiagram-v2` code block.
3.  **Offer to Save:**
    ```text
    The /activity-diagram is complete.
    The final preview is at `.mext/activity-diagram/preview.md`.
    Would you like me to save a permanent copy to `.mext/diagrams/`?
    Suggested filename: activity-diagram_{short-description}.md
    ```
4.  **If saving:** Create `.mext/diagrams/` directory if it doesn't exist, then copy the content to the final `.md` file.

</process>
