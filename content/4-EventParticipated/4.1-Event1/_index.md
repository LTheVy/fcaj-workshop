---
title: "Event 1"
date: 2026-12-05
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Event Report: “AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City”

### 1. General Information

- **Event:** AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City
- **Format:** Offline watch party combining a keynote viewing, technical session and mini-hackathon
- **Date:** December 5, 2026
- **Time:** 09:00–12:00
- **Venue:** 26th floor, Bitexco Financial Tower, Ho Chi Minh City
- **Organization:** AWS Student Builder Group HUFLIT
- **Role:** Participant and hackathon team member

### 2. Event Objectives

- Explore technology trends announced at AWS re:Invent 2026
- Understand how AI can support the complete software development lifecycle (**AI-SDLC**) rather than only code generation
- Experience **Kiro** across requirements, planning, implementation and testing
- Practice rapid full-stack application development under a 90-minute constraint

### 3. Key Highlights

#### Kiro and AI-SDLC

The technical session presented Kiro as a development process tool rather than a conventional chat model. Three concepts were used:

- The **model** is the chef's brain.
- The **harness** is the kitchen, recipes and tools.
- **Kiro** is the harness around the model, providing the environment and tools needed to execute development tasks.

This analogy shows that useful outcomes depend not only on the model but also on context management, tools, verification processes and execution around the model.

#### AI-DLC

The speaker introduced **AI-DLC (AI Development Life Cycle)**:

1. AI analyzes requirements and creates an implementation plan.
2. The user clarifies or approves the plan.
3. AI executes the plan.

The loop preserves human decision-making for important steps. AI can accelerate planning and implementation, but people must verify goals, scope, assumptions and results before accepting changes.

#### Agent Harness and Kiro Crew

The **agent harness** allows different models to perform specialized tasks in a **Kiro crew**, such as planning, implementation or testing. The session highlighted the need for coordination, shared context and output control when several agents work together.

#### Kiro Bot

The opening introduction explained that Kiro bot can create separate sessions for individual tasks. Session isolation keeps context focused and prevents one task from affecting another.

### 4. Mini-hackathon Experience

After the watch party and technical session, participants joined the **Take Ownership Build Challenge**. The goal was to build an e-commerce store for refurbished laptops, phones and tablets within 90 minutes.

The solution used **React, TypeScript, FastAPI and SQLite** and included:

- Product search, category and condition filters, and battery information
- Shopping cart, checkout and automatic shipping calculation
- An admin page for products and orders
- Tests with **Vitest, pytest and Playwright** for end-to-end validation

Project repository: https://github.com/LTheVy/Kiro-AWS-hackathon2026

The most memorable experience was using **AI agents, Kiro and AgentWorks** to connect requirements, design, implementation and testing in a continuous workflow. Instead of asking AI for isolated code snippets, we used it to analyze requirements, propose plans, implement features and support testing. This demonstrated the difference between “AI writing code” and “AI participating in a development process with verification.”

### 5. Lessons Learned

- A good harness can be as important as the model because it controls context, tools and verification.
- AI-DLC does not remove human decision-making; people still clarify plans, approve significant changes and verify outputs.
- Multi-agent systems require clear responsibilities, shared context and output control.
- Separate sessions help manage context across independent tasks.
- A 90-minute build requires focused scope, a clear workflow and prioritization of core journeys.
- Testing remains essential in AI-assisted development because it detects drift and protects quality.

### 6. Applications

- Apply an AI-DLC workflow: convert requirements into a plan, implement in stages, review changes and run tests before approval.
- Split large tasks into sessions or agents with clear responsibilities.
- Build a project harness containing coding guidelines, requirements, build commands, tests and logs.
- Maintain unit, integration and end-to-end tests for AI-assisted projects.
- Keep human responsibility for code review, integration and final decisions.

### Event Photos

![Event photo](/images/4-EventParticipated/4.1-Event1/event1.jpg)
