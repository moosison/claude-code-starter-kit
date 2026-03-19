# CLAUDE.md

> This file defines how Claude should behave in this repository.
> It is the authoritative guide for workflows, conventions, and collaboration.

---

## 1. Project Overview

<!-- TODO: Replace with your actual project description. -->
This repository is a **Claude-first** starter kit for modern web/backend projects.
It includes a curated set of skills under `.claude/skills/` that Claude uses to
plan, execute, debug, and document work consistently.

The skills are not magic—they are markdown files with structured instructions.
Claude reads them when the relevant workflow is triggered.

---

## 2. Tech Stack & Assumptions

<!-- TODO: Adjust to match your actual stack. -->

- **Language**: TypeScript (Node.js runtime)
- **Frontend**: React (or similar component-based UI)
- **Backend**: REST or GraphQL API service(s)
- **Testing**: Unit tests (Jest or Vitest), integration tests, optionally E2E
- **CI**: GitHub Actions or equivalent
- **Package manager**: npm / pnpm / yarn (pick one and note it here)

Keep code framework-agnostic where possible; prefer patterns over framework-specific tricks.

---

## 3. Collaboration Principles

1. **Plan before large changes.** Any multi-file or architectural change requires
   a written plan. Use the Superpowers skill (`.claude/skills/superpowers/`).

2. **Keep changes small and reviewable.** Prefer a series of focused PRs over
   one large batch. Pause after logical milestones and summarize what changed.

3. **Respect existing patterns and tests.** Before proposing a new approach,
   check `.claude/skills/codebase-patterns/patterns.md`. If you deviate, say why.

4. **Keep me in the loop.**
   - Propose options when there are meaningful trade-offs.
   - Ask clarifying questions before starting non-trivial work.
   - Pause after major steps—don't barrel through the entire plan unsupervised.
   - When something unexpected happens, say so immediately.

---

## 4. Workflows

### 4.1 Feature / Refactor Workflow

For any multi-file or architectural change:

1. **Plan** – Use the **Superpowers** skill (`.claude/skills/superpowers/SKILL.md`).
   - Gather requirements; ask clarifying questions.
   - Write or update a plan using the template at
     `.claude/skills/superpowers/templates/plan.md`.
   - Copy the filled-in plan to a project location (e.g. `docs/plans/`) if it
     will be long-lived.

2. **Execute** – Work through the plan in small batches (1–3 steps at a time).
   - After each batch, summarize what changed and ask before continuing.
   - Cross-check all proposals against `.claude/skills/codebase-patterns/patterns.md`.

3. **Review** – At the end, run tests, summarize the diff, and ask me to review.

### 4.2 Debugging / Incident Workflow

When tests fail, a rollback is needed, or a change causes significant confusion:

1. **Postmortem** – Use the **Postmortem** skill (`.claude/skills/postmortem/SKILL.md`).
   - Write a brief incident report into `.claude/skills/postmortem/logs/`.
   - File naming: `YYYY-MM-DD--short-slug.md`.

2. **Self-healing** – Feed key findings into the **Self-healing feedback** skill
   (`.claude/skills/self-healing-feedback/SKILL.md`).
   - Update `.claude/memories/lessons.md` or `pitfalls.md` as appropriate.
   - These memories inform future decisions automatically.

### 4.3 Memory & Knowledge Workflow

- Use **Self-healing feedback** to store durable lessons and preferences in
  `.claude/memories/`.
- Use **Memory map** (`.claude/skills/memory-map/`) to:
  - Keep a high-level index of what's known about each module/area.
  - Link to relevant postmortems and pattern notes.
  - Answer "what do we know about module X?" quickly.

---

## 5. How to Talk to Me

Here are example prompts that work well with this setup:

| What you want | Example prompt |
|---|---|
| Plan a refactor | "Plan a refactor of the auth module using Superpowers." |
| Debug a failure | "Run a postmortem on the last failing test run and update the memory map." |
| Check patterns | "Before adding a new API endpoint, check codebase patterns and tell me the recommended shape." |
| Review memories | "What do we know about the payments module? Check the memory map." |
| Add a pattern | "We've decided to always use Zod for input validation. Add it to codebase patterns." |

---

## 6. Skills Index

| Skill | Path | Purpose |
|---|---|---|
| Superpowers | `.claude/skills/superpowers/` | PLAN → EXECUTE → REVIEW workflow |
| Postmortem | `.claude/skills/postmortem/` | Incident documentation |
| Self-healing feedback | `.claude/skills/self-healing-feedback/` | Durable lessons & preferences |
| Memory map | `.claude/skills/memory-map/` | Structured knowledge index |
| Codebase patterns | `.claude/skills/codebase-patterns/` | Architecture & coding standards |
