---
name: project-scaffold
description: Scaffold any new project with a full PRD, architecture, implementation plan, and AI rules before writing a single line of code. Use when asked to "build an app", "new project", "scaffold", "start a build", "plan a project", "new tool", "new workflow", "new automation", or any task that involves custom development. Must complete all 4 phases with explicit user approval before any code is written.
---

# Project Scaffold: Pre-Development Planning Skill

Before building anything (an app, a tool, a workflow, an automation, a full-stack product), run this skill to produce four planning documents. No code is written until all four are approved by the user.

---

## When This Skill is Triggered

Any time the task involves custom development of a new product, tool, application, or system. This includes but is not limited to:

- New web applications or tools
- New Python scripts with meaningful complexity
- New n8n workflow systems
- New integrations or automation pipelines
- Any project where you'd normally just start coding

**Do NOT skip this.** Do NOT start building and backfill the docs later. The four documents come first.

---

## Gate Rule

Each phase produces one document. After each document, **stop and present it to the user for review**. Do not proceed to the next phase until you receive explicit approval (e.g. "approved", "looks good", "go ahead", "next").

If the user requests changes, revise the document and present it again. Repeat until approved.

```
Phase 1: PRD.md ──→ approved ──→ Phase 2: architecture.md ──→ approved ──→ Phase 3: plan.md ──→ approved ──→ Phase 4: ai-rules.md ──→ approved ──→ BUILD
```

---

## Phase 1: PRD (Product Requirements Document)

### Step 1A: Discovery Questions

Ask these questions in groups. Wait for answers before asking the next group.

If the conversation, a brief or existing files already answer some questions, don't ask them again. Fill those in yourself, say where each answer came from, and ask only the gaps.

#### Group 1: Project Overview

> 1. **What are we building?** (One-sentence description)
> 2. **What problem does this solve?** (Who has this problem and why does it matter?)
> 3. **Who is the end user?** (Role, technical level, how they'll interact with it)
> 4. **What does success look like?** (How will we know this works? Specific outcomes.)

#### Group 2: Core Features

> 5. **List every feature you want in v1.** (Brain-dump, I'll organise them)
> 6. **For each feature, what should a user be able to do?** (Actions, inputs, outputs)
> 7. **Are there any features you explicitly do NOT want?** (Anti-features, scope boundaries)

#### Group 3: Integrations and Dependencies

> 8. **What external services or APIs does this need to connect to?** (CRM, Airtable, n8n, Stripe, etc.)
> 9. **Where does data come from?** (User input, API, database, CSV, etc.)
> 10. **Where does data go?** (Dashboard, CRM, email, Airtable, etc.)

#### Group 4: Constraints

> 11. **Tech preferences or constraints?** (Language, framework, hosting, existing stack)
> 12. **Any hard deadlines or milestones?**
> 13. **Anything else I should know?** (Edge cases, compliance, brand requirements, prior attempts)

### Step 1B: Synthesise the PRD

Using the answers, write a comprehensive `PRD.md` with this structure:

```markdown
# {Project Name}: Product Requirements Document

## Overview
- **Project:** {name}
- **Problem:** {what it solves}
- **End User:** {who uses it}
- **Success Criteria:** {measurable outcomes}

## Features

### Feature 1: {Name}
- **Description:** {what it does}
- **User Stories:**
  - As a {user}, I can {action} so that {outcome}
- **Functional Requirements:**
  - {requirement 1}
  - {requirement 2}
- **Acceptance Criteria:**
  - [ ] {testable criterion}

### Feature 2: {Name}
...

## Anti-Features (Out of Scope)
- {thing we are explicitly NOT building}

## Integrations
| Service | Purpose | Direction |
|---|---|---|
| {service} | {why} | {inbound/outbound/both} |

## Data Model (High-Level)
- {key entities and relationships}

## Constraints
- {technical, timeline, or business constraints}
```

Every feature must have user stories, functional requirements, and acceptance criteria. Nothing vague. Nothing implied.

**Present the PRD to the user. Wait for approval.**

---

## Phase 2: Architecture

Once the PRD is approved, produce `architecture.md`.

Define the full project structure: every folder and every file, labelled with its purpose. No ambiguity about where anything lives.

```markdown
# {Project Name}: Architecture

## Tech Stack
| Layer | Technology | Rationale |
|---|---|---|
| {layer} | {tech} | {why this choice} |

## Project Structure

{project-name}/
├── {folder}/              {purpose}
│   ├── {file}             {what it does}
│   └── {file}             {what it does}
├── {folder}/
│   ├── {subfolder}/       {purpose}
│   │   ├── {file}         {what it does}
│   │   └── {file}         {what it does}
│   └── {file}             {what it does}
├── {config-file}          {what it configures}
└── {config-file}          {what it configures}

## Component Map
{How the major components connect: which modules call which, data flow direction}

## External Interfaces
| Interface | Protocol | Auth | Notes |
|---|---|---|---|
| {API/webhook/etc} | {REST/WS/etc} | {key/OAuth/etc} | {details} |

## Data Flow
{Step-by-step: where data enters, how it's processed, where it ends up}

## Key Decisions
| Decision | Choice | Alternatives Considered | Rationale |
|---|---|---|---|
| {decision} | {what we chose} | {what else we looked at} | {why} |
```

Every file and folder in the tree must have a label. If you can't explain what a file does in one line, the architecture needs rethinking.

**Present the architecture to the user. Wait for approval.**

---

## Phase 3: Implementation Plan

Once the architecture is approved, produce `plan.md`.

Break the build into sequential phases. Each phase should be a shippable increment where possible.

```markdown
# {Project Name}: Implementation Plan

## Phases

### Phase 1: {Name}: {one-line goal}
**Depends on:** nothing (first phase)
**Delivers:** {what's usable after this phase}

- [ ] {task 1}: {file(s) involved}
- [ ] {task 2}: {file(s) involved}
- [ ] {task 3}: {file(s) involved}

**Verification:** {how to confirm this phase works}

### Phase 2: {Name}: {one-line goal}
**Depends on:** Phase 1
**Delivers:** {what's usable after this phase}

- [ ] {task 1}: {file(s) involved}
- [ ] {task 2}: {file(s) involved}

**Verification:** {how to confirm this phase works}

...

## Risk Register
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| {risk} | {H/M/L} | {H/M/L} | {what we'll do} |

## Definition of Done
- [ ] All acceptance criteria from PRD are met
- [ ] {project-specific quality gate}
- [ ] {project-specific quality gate}
```

Each task references the specific files from the architecture. No task should be vague. You should be able to hand any single task to a developer and they know exactly what to build and where to put it.

**Present the plan to the user. Wait for approval.**

---

## Phase 4: AI Rules

Once the plan is approved, produce `ai-rules.md`.

This is the system instruction file for the project. It defines exactly what this application IS and exactly what it is NOT. Any future AI agent (including yourself in a later session) working on this project should read this file first.

```markdown
# {Project Name}: AI Rules

## Identity
- **This is:** {one-sentence definition of what this application is}
- **This is NOT:** {what this application must never become or be confused with}

## Boundaries
- This application MUST:
  - {non-negotiable behaviour 1}
  - {non-negotiable behaviour 2}
- This application MUST NOT:
  - {forbidden behaviour 1}
  - {forbidden behaviour 2}

## Technical Constraints
- {constraint 1, e.g. "All state is stored in Airtable, never in local files"}
- {constraint 2, e.g. "No external dependencies beyond what's in the architecture"}

## Coding Standards
- {standard 1, e.g. "All functions must have explicit return types"}
- {standard 2, e.g. "No hardcoded credentials, everything from .env"}

## File Ownership
- {folder/file}: {what it's for, who/what should modify it}

## Decision Log
When making architectural or behavioural decisions during development, log them here:
| Date | Decision | Rationale |
|---|---|---|
```

**Present the AI rules to the user. Wait for approval.**

---

## Phase 5: Build

Only after all four documents are approved:

1. Create a git branch: `build/{project-slug}`
2. Create the folder structure exactly as defined in `architecture.md`
3. Place the four planning docs inside the project root (or a `docs/` folder within the project)
4. Begin implementation following `plan.md` phase by phase
5. After each phase, pause for review before continuing

---

## Where Planning Docs Live

Store all four documents inside the project directory:

```
{project-location}/
├── docs/
│   ├── PRD.md
│   ├── architecture.md
│   ├── plan.md
│   └── ai-rules.md
└── {rest of project}
```

If the project lives inside an existing repo (e.g. `tools/{project-name}/`), the docs go in `tools/{project-name}/docs/`. If it's a standalone repo, the docs go in `{repo-root}/docs/`.

---

## Quick Reference

| Phase | Document | Core Question |
|---|---|---|
| 1 | `PRD.md` | What are we building and why? |
| 2 | `architecture.md` | How is it structured? |
| 3 | `plan.md` | In what order do we build it? |
| 4 | `ai-rules.md` | What are the rules of this system? |
