# OctoAcme Project Management Docs

Welcome! This directory contains the documentation for OctoAcme's project management practices. Use the overview below to understand our end-to-end workflows, and follow the index links to jump straight into any process area.

## Overview

OctoAcme uses a lightweight but structured project lifecycle designed to keep delivery iterative and customer-focused while maintaining clear ownership. Projects begin with **Initiation**, where teams validate the business need and define measurable outcomes using a **Project One-pager** (problem statement, SMART goal, success metrics), identify stakeholders and champions, outline a high-level timeline, and capture initial risks and resource needs. A **decision gate** (go/no-go) confirms stakeholder alignment, priority, and team availability before investment in detailed planning.

During **Planning**, an approved initiative is converted into an executable delivery plan. The team holds a kickoff, breaks work into shippable increments, builds a **prioritized backlog** with explicit **acceptance criteria**, estimates scope (T-shirt sizing or story points), and documents a **Definition of Done**. Dependencies and integration points are surfaced early, milestones and a release plan are mapped, and an initial QA/test approach is drafted. Risks and dependencies are tracked continuously via a **Risk Register** (impact, likelihood, owner, mitigation, status) and reviewed throughout delivery.

In **Execution & Tracking**, OctoAcme relies on a consistent operating rhythm and visible workflow management. Teams use a project board (Backlog → Ready → In Progress → In Review → QA → Done), run regular standups to surface blockers, and hold weekly delivery syncs to review status and flagged risks. Engineering quality is reinforced through a PR workflow that favors small changes, links PRs to issues and acceptance criteria, runs CI checks before review, and requires at least one approval before merge. After each sprint or release, **Retrospectives** convert learnings into owned, time-bound improvement actions tracked in the backlog.

Roles and communication are treated as first-class practices. **Project Managers** coordinate schedules, risks, and stakeholder communications; **Product Managers** define the "what/why," prioritize the backlog, and measure outcomes; **Developers** design, build, test, and review; **QA/Testing** validates acceptance and quality; and **Stakeholders** provide input and approvals. Communication is supported by set cadences (PM + PdM weekly alignment, team standups, stakeholder updates) and templates for weekly status reports and incident updates with escalation paths. Release gates require acceptance criteria to be met, passing CI/security scans, release notes, a rollback plan, smoke tests, and post-deploy verification before a release is considered complete.

## Docs Index

| Document | Description |
|---|---|
| [Project Management Overview](./octoacme-project-management-overview.md) | High-level overview of OctoAcme's project management approach |
| [Project Initiation](./octoacme-project-initiation.md) | Starting a new project: one-pager, stakeholder alignment, and go/no-go gate |
| [Project Planning](./octoacme-project-planning.md) | Backlog building, estimation, milestones, and Definition of Done |
| [Execution and Tracking](./octoacme-execution-and-tracking.md) | Operating rhythm, board management, PR workflow, and delivery metrics |
| [Risks and Communication](./octoacme-risks-and-communication.md) | Risk register, communication cadences, templates, and escalation paths |
| [Release and Deployment](./octoacme-release-and-deployment.md) | Release gates, staged deployments, and post-deploy verification |
| [Retrospective and Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) | Sprint/release/incident retros and follow-through on improvement actions |
| [Roles and Personas](./octoacme-roles-and-personas.md) | Responsibilities and expectations for each role on the team |
