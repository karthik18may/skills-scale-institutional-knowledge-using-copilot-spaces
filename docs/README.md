# OctoAcme Project Management Docs

This README provides a summary of the project management approaches used at OctoAcme and links to all process documentation.

## Project Management Process Summary

OctoAcme runs projects with a lightweight, document-driven approach that moves work through a clear lifecycle: **initiation**, **planning**, **execution**, **release**, and **retrospective**. 

**Initiation** centers on a one-pager to capture the problem, measurable success metrics, stakeholders, and a high-level timeline. **Planning** breaks approved initiatives into a prioritized backlog with acceptance criteria, estimates, a Definition of Done, and an explicit release plan. **Execution** uses a project board (Backlog → Ready → In Progress → In Review → QA → Done) and a disciplined PR workflow (small PRs, linked issue and acceptance criteria, CI/lint gating, and at least one approval) to keep changes manageable and reviewable.

Roles and responsibilities are explicit: **Product Managers** define outcomes and measure success, **Project Managers** coordinate delivery, schedules, and risks, and **Developers** implement, test, and document changes; QA/testing validates acceptance criteria. These personas are embedded in the process artifacts (one-pagers, backlog items, risk register, and acceptance criteria templates) so each activity has clear ownership—from capturing risks and dependencies to creating release notes and test plans.

Communication is frequent and structured to reduce ambiguity and enable escalation. The team cadence includes short **daily standups** for progress and blockers, **weekly delivery syncs** for progress and risks, regular **demos** at sprint or milestone end, and **monthly stakeholder updates**. Escalation paths are defined (team → PM → Product Lead → Sponsor) and communication templates (weekly status, incident triage) and a single source of truth (project README or release doc) are used to keep stakeholders aligned.

Quality and release practices emphasize automation plus targeted manual checks: **unit and integration tests**, **security scanning in CI**, and **end-to-end smoke tests** for critical flows. Releases follow type-based requirements (patch/minor/major) with pre-release checks (passing CI, release notes, rollback plan), a deployment checklist (staging smoke tests, production pipeline, post-deploy verifications), and an incident/rollback playbook. **Continuous improvement** is closed-looped through retrospectives that produce prioritized action items tracked back into the backlog and reviewed in weekly PM syncs.

## Core Principles

- **Customer-first & iterative delivery:** Deliver small, testable increments prioritizing customer value and usability.
- **Clear ownership:** Named PM and Product Lead for each project.
- **Defined lifecycle:** Initiation, Planning, Execution, Release, Retrospective.
- **Quality & risk management:** Structured checklists, risk registers, and escalation paths.
- **Transparent communication:** Regular syncs, updates, and single source of truth.

## Process Documentation

- [Project Management Overview](./octoacme-project-management-overview.md) — High-level introduction to OctoAcme's approach, roles, and key artifacts.
- [Project Initiation Guide](./octoacme-project-initiation.md) — Initial steps to validate and authorize work, align stakeholders, and create a lightweight plan.
- [Project Planning](./octoacme-project-planning.md) — Turn an approved initiative into an actionable plan and backlog for delivery.
- [Execution & Tracking](./octoacme-execution-and-tracking.md) — Guidance for managing day-to-day execution and tracking progress toward project milestones.
- [Risk Management & Communication](./octoacme-risks-and-communication.md) — How to identify, manage, and communicate risks and dependencies.
- [Release & Deployment Guide](./octoacme-release-and-deployment.md) — Standardize how OctoAcme releases features to production to reduce risk and improve observability.
- [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) — Capture learnings and convert them into actionable improvements.
- [Roles and Personas](./octoacme-roles-and-personas.md) — Definitions of typical roles and responsibilities used in OctoAcme projects.

## Getting Started

1. **New to OctoAcme projects?** Start with [Project Management Overview](./octoacme-project-management-overview.md).
2. **Starting a new project?** Follow the [Project Initiation Guide](./octoacme-project-initiation.md).
3. **Need process guidance?** Use the links above to find the relevant workflow documentation.
4. **Have feedback or updates?** Open an issue using the [Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) template.

---

For questions or contributions, see the guidelines in this repo.
