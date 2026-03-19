# Skill: Postmortem

> Document incidents quickly and extract lessons to prevent recurrence.

---

## Purpose

Write a structured incident report whenever something goes wrong—failing tests,
bad rollbacks, major confusion, or significant rework. The report lives in
`logs/` and feeds lessons back into the memory and patterns skills.

---

## When to Use

Trigger this skill when:

- A test suite fails and the cause is not immediately obvious.
- A change is rolled back or reverted.
- A task causes major confusion or requires significant unplanned rework.
- The user explicitly asks for a postmortem.

**Trigger phrases:**

- "Run a postmortem on…"
- "Write up what went wrong with…"
- "Postmortem the failed [deployment / test run / refactor]."

---

## File Naming

Save all postmortems under `.claude/skills/postmortem/logs/` using the format:

```
YYYY-MM-DD--short-slug.md
```

Examples:
- `2026-03-19--broken-auth-tests.md`
- `2026-03-20--accidental-db-migration-drop.md`

The slug should be 3–6 words, lowercase, hyphenated, describing the incident.

---

## Process

### 1. Gather input

Before writing, collect:
- What was being attempted (goal / task).
- The error messages, test output, or symptoms observed.
- Key decisions or actions taken during the incident.
- Approximate timeline if known.

Ask the user to provide these if they are missing.

### 2. Write the postmortem

Fill in `templates/postmortem.md` and save it to `logs/` with the correct name.

Follow the template sections:
1. **Summary** – one paragraph overview.
2. **Timeline** – chronological list of key events.
3. **Root cause(s)** – primary and contributing factors.
4. **What worked / what didn't** – brief honest assessment.
5. **Follow-up actions** – 2–5 concrete next steps with priorities.
6. **Lessons** – 1–3 short statements suitable for memory files.

### 3. Propagate lessons

After writing the postmortem:

- Add each lesson to `.claude/memories/lessons.md` (general) or
  `pitfalls.md` (area-specific) using the Self-healing feedback skill.
- If the incident reveals a new pattern or anti-pattern, propose updating
  `.claude/skills/codebase-patterns/patterns.md`.
- Add an entry to `.claude/skills/memory-map/index.md` linking to the report.

---

## Rules

- Be honest and blameless. Focus on systems and processes, not individuals.
- Keep the postmortem concise—aim for under 150 lines.
- Never skip the lessons section; it is the most valuable output.
- Do not delete old postmortem files; they form a historical record.
