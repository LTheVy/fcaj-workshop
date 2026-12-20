---
title: "Event 1"
date: 2026-12-05
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

{{% notice warning %}}
⚠️ **Note:** The information below is for reference purposes only. Please **do not copy it verbatim** into your report, including this warning.
{{% /notice %}}

# Summary Report: “AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City”

### 1. General Information

- **Event:** AWS re:Invent 2026 Watch & Build Party – Ho Chi Minh City
- **Format:** Offline watch party, technical session and mini-hackathon
- **Date:** December 5, 2026
- **Time:** 09:00–12:00
- **Venue:** 26th floor, Bitexco Financial Tower, Ho Chi Minh City
- **Organizer:** AWS Student Builder Group HUFLIT
- **Role:** Participant and hackathon team member

### 2. Event Objectives

- Learn about technology trends presented at AWS re:Invent 2026
- Understand how AI can support the complete software development lifecycle (**AI-SDLC**)
- Experience **Kiro** across requirements, planning, implementation and testing
- Practice rapid full-stack application development under a 90-minute time constraint

### 3. Key Highlights

#### Kiro and AI-SDLC

The technical session presented Kiro as more than a conventional chat model. Three concepts were used to explain the system:

- The **model** is the chef's brain.
- The **harness** is the kitchen, recipes and tools.
- **Kiro** is the harness around the model, providing the environment and tools needed to complete development tasks.

This showed that useful results depend not only on the model, but also on context, tooling, verification and execution around the model.

#### AI-DLC

The speaker introduced **AI-DLC (AI Development Life Cycle)**:

1. AI analyzes the requirements and creates an implementation plan.
2. The user clarifies or approves the plan.
3. AI executes the plan.

This loop keeps humans responsible for important decisions. AI can accelerate planning and implementation, but people still need to verify goals, scope, assumptions and final results.

#### Agent harness and Kiro crew

The **agent harness** allows different models to perform specialized tasks inside the **Kiro crew**, including planning, implementation and testing. The session highlighted the need for coordination, shared context and output control when several agents work together.

#### Kiro bot

The introduction also explained that Kiro bot can create separate sessions for individual tasks. Separate sessions keep context focused and prevent information from one task from affecting another task.

### 4. Mini-hackathon Experience

After the watch party and technical session, participants joined the **Take Ownership Build Challenge**. The goal was to build an e-commerce website for refurbished laptops, phones and tablets within 90 minutes.

The solution used **React, TypeScript, FastAPI and SQLite** and included:

- Product search, category and condition filters, and battery information
- Shopping cart, checkout and automatic shipping calculation
- An admin page for products and orders
- Tests with **Vitest, pytest and Playwright**

Project repository: https://github.com/LTheVy/Kiro-AWS-hackathon2026

The most valuable experience was using **Kiro and AgentWorks** to connect requirements, design, implementation and testing in a continuous workflow. The agents helped analyze requirements, propose plans, implement features and support testing rather than generating isolated code snippets.

### 5. Lessons Learned

- A good harness can be as important as the model because it controls context, tools and verification.
- AI-DLC does not remove human decision-making; people still clarify plans, approve changes and verify outputs.
- Multi-agent systems require clear responsibilities, shared context and controlled results.
- Separate sessions help manage context across independent tasks.
- A 90-minute build requires a focused scope, clear workflow and prioritization of core user journeys.
- Testing remains essential in AI-assisted development because it detects drift and protects quality.

### 6. Application

- Apply an AI-DLC workflow: convert requirements into a plan, implement in stages, review the changes and run tests before approval.
- Split large work into sessions or agents with clear responsibilities instead of putting the entire project into one conversation.
- Build a project harness containing coding guidelines, requirements, build commands, tests and logs.
- Maintain unit, integration and end-to-end tests for projects that use AI.
- Keep human responsibility for code review, integration and final decisions while using AI to improve productivity.

### Event Photos

![Event photo](/images/4-EventParticipated/4.1-Event1/event1.jpg)
