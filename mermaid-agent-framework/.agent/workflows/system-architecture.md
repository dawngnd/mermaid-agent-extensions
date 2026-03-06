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
</objective>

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

---

## Phase 1: Establish the Entry Point (The "Frontend" / Actors)

Once Phase 0 is complete and context is gathered:

1.  **Clarify:** Tell the user you will start by defining the primary Actors (Users) and the Entry points (e.g., Web App, Load Balancer).
2.  **Implement:** Generate the FIRST block of Mermaid code (`flowchart TD`). Do not draw the whole system.
    ```mermaid
    flowchart TD
        User["End User"] --> WebApp["Frontend React App"]
    ```
3.  **Review & Iterate:** Ask the user: "Does this accurately represent the entry point of your system? Shall we move on to the backend/API layer?"
4.  **Wait for User Approval ("DONE" or similar).**

---

## Phase 2: Core Processing & Services (The "Backend")

Once the entry point is approved:

1.  **Clarify:** Propose the next layer (e.g., an API Gateway routing to specific microservices or a monolithic backend).
2.  **Implement:** Output the FULL cumulative Mermaid code (including Phase 1). Use Subgraphs to group related services if appropriate.
    ```mermaid
    flowchart TD
        User["End User"] --> WebApp["Frontend React App"]
        
        subgraph Backend["Core Backend Services"]
            WebApp --> APIGateway["API Gateway"]
            APIGateway --> AuthSvc["Auth Service"]
            APIGateway --> CoreSvc["Core Business Service"]
        end
    ```
3.  **Review & Iterate:** "I've added the backend services. Do the connections and groupings look correct? Shall we add the data storage layer next?"
4.  **Wait for User Approval.**

---

## Phase 3: Data Storage & External Integrations

Once the core processing is approved:

1.  **Clarify:** Propose adding databases, caches, message queues, and external APIs (e.g., Payment Gateway).
2.  **Implement:** Output the FULL cumulative diagram (including Phase 1 + Phase 2) with new additions.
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
3.  **Review & Iterate:** "Here is the data and external integration layer. Does this cover the entire macroscopic architecture?"
4.  **Wait for User Approval.**

---

## Phase 4: Final Polish & Export

Once the user approves the entire structure:

1.  **Syntax Validation:** Run through the Common Pitfalls Checklist in `.agent/skills/mermaid-diagramming/SKILL.md` (Section 3). Fix any issues before presenting.
2.  **Present Final Diagram:** Show the final, unified, COMPLETE Mermaid code block.
3.  **Offer to Save:**
    ```text
    The /system-architecture diagram is complete.
    Would you like me to save this to `.mext/diagrams/`?
    Suggested filename: system-architecture_{short-description}.mmd
    ```
4.  **If saving:** Create `.mext/diagrams/` directory if it doesn't exist, then write the `.mmd` file.

</process>
