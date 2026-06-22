# OctoAcme Project Management Documentation

Welcome to the OctoAcme Project Management Docs! This folder contains comprehensive guidance on how OctoAcme runs projects, manages teams, and delivers products consistently and predictably.

## Quick Overview

OctoAcme follows a structured, five-phase project lifecycle that emphasizes **customer value**, **iterative delivery**, and **clear ownership**. Our approach is grounded in five core principles:

- **Customer-first**: Prioritize customer value and usability
- **Iterative delivery**: Deliver small, testable increments
- **Clear ownership**: Each project has a named Project Manager (PM) and Product Lead
- **Data-informed decisions**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning

### Project Lifecycle

Projects progress through five phases:

1. **Initiation** — Validate business need, align stakeholders, create a lightweight plan
2. **Planning** — Break work into shippable increments, identify dependencies and risks
3. **Execution** — Build, test, review, iterate with daily standups and clear workflows
4. **Release** — Deploy to production with checklists, rollback plans, and verification
5. **Close & Retrospective** — Capture learnings and convert them into actionable improvements

### Key Roles

- **Developers** — Design, build, test, and deliver software components while collaborating on design and risk identification
- **Product Managers** — Define what should be built, prioritize the backlog, and measure outcomes through success metrics
- **Project Managers** — Coordinate delivery, manage schedules and risks, and ensure transparent stakeholder communication

### Communication Cadence

- **Daily standups** — Focus on progress, blockers, and dependencies (15 min)
- **Weekly PM-to-PdM sync** — Alignment between project and product leadership
- **Twice-weekly team standups** — Delivery team coordination
- **Weekly delivery sync** — Show progress, updates, and flagged risks
- **Monthly stakeholder updates** — High-level status to leadership
- **Ad-hoc escalations** — For business-impacting issues

### Execution & Quality

Teams use project boards (e.g., GitHub Projects) with standardized columns: Backlog, Ready, In Progress, In Review, QA, Done. The pull request workflow emphasizes small, reviewable PRs (≤400 lines) with clear issue links and acceptance criteria. Quality is ensured through:

- Unit tests for new logic
- Integration tests where applicable
- End-to-end smoke tests for critical flows
- Security scanning in CI
- Manual QA for feature acceptance when needed

### Risk Management & Communication

A **Risk Register** is maintained throughout the project with ID, description, impact, likelihood, owner, mitigation plan, and status—reviewed at weekly syncs. Stakeholder communication uses a consistent template (progress, next steps, risks & blockers, decisions needed) and a single source of truth in project documentation.

---

## Documentation Index

### Core Guidance

- **[Project Management Overview](octoacme-project-management-overview.md)** — Introduction to OctoAcme's approach, roles, key artifacts, and lifecycle
- **[Roles & Personas](octoacme-roles-and-personas.md)** — Detailed definitions of Developers, Product Managers, and Project Managers with responsibilities and communication patterns

### Phase-Specific Guides

- **[Project Initiation Guide](octoacme-project-initiation.md)** — Steps to validate and authorize work, align stakeholders, and create a lightweight plan
  - Includes Project One-pager template and initiation checklist

- **[Project Planning](octoacme-project-planning.md)** — Turn an approved initiative into an actionable plan and backlog
  - Covers backlog prioritization, sprint planning, Definition of Done, and risk/dependency management

- **[Execution & Tracking](octoacme-execution-and-tracking.md)** — Manage day-to-day execution and track progress toward milestones
  - Includes team rhythm, workflows, quality standards, metrics, and blocker escalation paths

- **[Risk Management & Communication](octoacme-risks-and-communication.md)** — Identify, manage, and communicate risks and dependencies
  - Covers risk register, risk lifecycle, stakeholder communication templates, and escalation paths

- **[Release & Deployment Guide](octoacme-release-and-deployment.md)** — Standardize how OctoAcme releases features to production
  - Includes release types, pre-release requirements, deployment checklist, rollback playbook, and release notes template

- **[Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)** — Capture learnings and convert them into actionable improvements
  - Covers retrospective structure, action item tracking, and continuous improvement culture

---

## How to Use These Docs

1. **New to OctoAcme?** Start with the [Project Management Overview](octoacme-project-management-overview.md) and [Roles & Personas](octoacme-roles-and-personas.md).

2. **Starting a new project?** Follow the [Project Initiation Guide](octoacme-project-initiation.md) to validate and set up your project.

3. **Planning a project?** Use the [Project Planning](octoacme-project-planning.md) guide to create your backlog and timeline.

4. **During execution?** Reference [Execution & Tracking](octoacme-execution-and-tracking.md) for workflows, quality standards, and escalation paths.

5. **Managing risks?** Use [Risk Management & Communication](octoacme-risks-and-communication.md) to maintain your risk register and communicate with stakeholders.

6. **Preparing to release?** Follow the [Release & Deployment Guide](octoacme-release-and-deployment.md) for checklists and best practices.

7. **After a sprint or release?** Run a retrospective using [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md).

---

## Templates & Checklists

Key templates and checklists are embedded within each guide. Common ones include:

- **Project One-pager** — Problem, Goal, Success Metrics, Stakeholders, Timeline, Risks, Team/Roles
- **Backlog Item** — Title, Description, Acceptance Criteria, Priority, Estimate, Owner, Related Docs
- **Risk Register** — ID, Description, Impact, Likelihood, Owner, Mitigation, Status
- **Weekly Status** — Progress, Next Steps, Risks & Blockers, Ask/Decisions
- **Definition of Done** — Acceptance criteria met, PRs merged, CI passing, tests green, reviewed
- **Deployment Checklist** — Pre-deployment verification, staging test, production deploy, post-deploy verification, stakeholder announcement

---

## Contributing to Process Docs

To propose updates, additions, or new content to these process documents:

1. Open an issue using the **"Add Content to Project Management Process Docs"** issue template (in `.github/ISSUE_TEMPLATE/`)
2. Describe the update, rationale, and suggested content
3. Create a pull request referencing the issue
4. Have the update reviewed by stakeholders or team leads before merging

---

## Questions or Feedback?

If you have questions about these processes or suggestions for improvement, please:

- Open an issue in the repository
- Reach out to the Project Manager or Product Manager for your project
- Contribute improvements via pull request

---

**Last updated**: June 2026  
**Maintained by**: OctoAcme Project Management Team
