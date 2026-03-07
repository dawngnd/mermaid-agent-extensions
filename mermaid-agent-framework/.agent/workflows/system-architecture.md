---
description: Draw a high-level System Architecture diagram iteratively
---

# /system-architecture Workflow

<objective>
This workflow orchestrates the creation of a high-level System Architecture diagram. It ensures the Assistant does not guess the user's infrastructure, but instead asks deliberate questions and builds the diagram component by component using Mermaid.js (`flowchart TD` or `LR`).

**Methodology:**
This workflow strictly adheres to the MEXT Methodology defined in `PROJECT_RULES.md`. Specifically:
1. No code is written before the user's implicit approval (Phase 0).
2. The diagram is built in micro-loops (Clarify -> Implement -> Review -> Iterate).
3. After every Implement step, write the full Mermaid code to `.mext/system-architecture/preview.md` for live visual preview.
**Supports `--scan` mode:** See Section 3 of `PROJECT_RULES.md` for full details.
</objective>

<scan_mode>

## Scan & Rebuild Mode (`/system-architecture --scan`)

When the user invokes `/system-architecture --scan`:

1.  **Scan:** Read `.mext/system-architecture/phases/` directory. List all `phase_N` folders sorted by number.
2.  **Validate:** Ensure each phase folder contains a `SPEC.md`. Report any issues.
3.  **Report & Confirm:** Show the user a summary of discovered phases and wait for confirmation to proceed.
4.  **Rebuild Phase by Phase:**
    - **Phase 0:** Load requirements from `phase_0/SPEC.md`. Absorb context.
    - **Phase 1 (Entry Point):** Load `phase_1/SPEC.md` → Generate `flowchart TD` with actors and entry points → Write to `.mext/system-architecture/preview.md` and `phase_1/preview.md`.
    - **Phase 2 (Backend):** Load `phase_2/SPEC.md` → Add backend services cumulatively → Update preview files.
    - **Phase 3 (Data/External):** Load `phase_3/SPEC.md` → Add data storage and external integrations cumulatively → Update preview files.
    - Continue for any additional phases found.
5.  **Final Review:** Present the complete diagram. Ask if adjustments are needed. If yes, continue in normal interactive mode.

</scan_mode>

<process>

## Phase 0: Information Gathering (MANDATORY INITIALIZATION)

**Do NOT generate any Mermaid code yet.**

When the user invokes `/system-architecture`:

1.  **Acknowledge & Ask:**
    ```text
    Welcome to the /system-architecture workflow. 
    To create an accurate and useful high-level architecture diagram, I need some foundational context.
    ```
2.  **Ask the following questions (or similar context-gathering prompts):**
    -   What is the core purpose of this system?
    -   Who are the primary actors (e.g., End-users, Admins, External Systems)?
    -   What are the main macroscopic components (e.g., Frontend Web App, Mobile App, API Gateway, Microservices, Databases, Message Queues)?
    -   Are we deploying to a specific environment (e.g., AWS, Azure, On-Prem) that requires specific terminology?

3.  **Wait for User Response:** Completely stop execution here. Only move to Phase 1 when the user has provided enough detail to draw the first few nodes.

4.  **Save Phase 0 Snapshot:** Create `.mext/system-architecture/phases/phase_0/SPEC.md` containing:
    - Summary of the system's purpose
    - Identified actors and components
    - Environment/deployment constraints
    - Any decisions or clarifications made
    
    *(No `preview.md` for Phase 0 since no diagram exists yet.)*

## Phase 1: Establish the Entry Point (The "Frontend" / Actors)

Once Phase 0 is complete and context is gathered:

1.  **Clarify:** Tell the user you will start by defining the primary Actors (Users) and the Entry points (e.g., Web App, Load Balancer).
2.  **Implement:**
    - Generate the FIRST block of Mermaid code (`flowchart TD`). Do not draw the whole system.
    - **MUST:** Write the code to `.mext/system-architecture/preview.md` so the user can preview visually in their IDE.
    ```mermaid
    flowchart TD
        User["End User"] --> WebApp["Frontend React App"]
    ```
3.  **Review & Iterate:** Ask the user: "Bạn có thể mở file `.mext/system-architecture/preview.md` để xem preview. Does this accurately represent the entry point? Shall we move on to the backend/API layer?"
4.  **Wait for User Approval ("DONE" or similar).**
5.  **Save Phase 1 Snapshot:** Create `.mext/system-architecture/phases/phase_1/SPEC.md` (Clarify discussion) and `.mext/system-architecture/phases/phase_1/preview.md` (current diagram snapshot).
---

## Phase 2: Core Processing & Services (The "Backend")

Once the entry point is approved:

1.  **Clarify:** Propose the next layer (e.g., an API Gateway routing to specific microservices or a monolithic backend).
2.  **Implement:**
    - Output the FULL cumulative Mermaid code (including Phase 1). Use Subgraphs to group related services if appropriate.
    - **MUST:** Overwrite `.mext/system-architecture/preview.md` with the full cumulative code.
    ```mermaid
    flowchart TD
        User["End User"] --> WebApp["Frontend React App"]
        
        subgraph Backend["Core Backend Services"]
            WebApp --> APIGateway["API Gateway"]
            APIGateway --> AuthSvc["Auth Service"]
            APIGateway --> CoreSvc["Core Business Service"]
        end
    ```
3.  **Review & Iterate:** "Preview đã được cập nhật tại `.mext/system-architecture/preview.md`. Do the connections and groupings look correct? Shall we add the data storage layer next?"
4.  **Wait for User Approval.**
5.  **Save Phase 2 Snapshot:** Create `.mext/system-architecture/phases/phase_2/SPEC.md` and `.mext/system-architecture/phases/phase_2/preview.md`.
---

## Phase 3: Data Storage & External Integrations

Once the core processing is approved:

1.  **Clarify:** Propose adding databases, caches, message queues, and external APIs (e.g., Payment Gateway).
2.  **Implement:**
    - Output the FULL cumulative diagram (including Phase 1 + Phase 2) with new additions.
    - **MUST:** Overwrite `.mext/system-architecture/preview.md` with the full cumulative code.
    ```mermaid
    flowchart TD
        User["End User"] --> WebApp["Frontend React App"]

        subgraph Backend["Core Backend Services"]
            WebApp --> APIGateway["API Gateway"]
            APIGateway --> AuthSvc["Auth Service"]
            APIGateway --> CoreSvc["Core Business Service"]
        end

        %% Data Storage & External
        AuthSvc --> UserDB[("User Database - Postgres")]
        CoreSvc --> RedisCache[("Redis Cache")]
        CoreSvc --> ExtPayment["External Payment API (Stripe)"]
    ```
3.  **Review & Iterate:** "Preview đã được cập nhật tại `.mext/system-architecture/preview.md`. Does this cover the entire macroscopic architecture?"
4.  **Wait for User Approval.**
5.  **Save Phase 3 Snapshot:** Create `.mext/system-architecture/phases/phase_3/SPEC.md` and `.mext/system-architecture/phases/phase_3/preview.md`.
---

## Phase 4: Final Polish & Export

Once the user approves the entire structure:

1.  **Syntax Validation:** Run through the Common Pitfalls Checklist in `.agent/skills/mermaid-diagramming/SKILL.md` (Section 3). Fix any issues and update `.mext/system-architecture/preview.md`.
2.  **Present Final Diagram:** Show the final, unified, COMPLETE Mermaid code block. Remind user the preview is at `.mext/system-architecture/preview.md`.
3.  **Offer to Save:**
    ```text
    The /system-architecture diagram is complete.
    The final preview is at `.mext/system-architecture/preview.md`.
    Would you like me to save a permanent copy to `.mext/diagrams/`?
    Suggested filename: system-architecture_{short-description}.md
    ```
4.  **If saving:** Create `.mext/diagrams/` directory if it doesn't exist, then copy the content to the final `.md` file.

</process>
