# Skill: Memory Map

> Maintain a living index of what is known about each module, area, or concern.

---

## Purpose

The memory map is a structured knowledge index for the codebase. It answers
"what do we know about module X?" quickly and links to relevant postmortems,
pattern notes, and decisions.

---

## When to Use

Trigger this skill when:

- A new module or significant area is added to the codebase.
- A postmortem is completed and should be cross-referenced.
- A pattern decision affects a specific module.
- The user asks "what do we know about X?" or "summarise the [module] area."
- After completing a significant feature or refactor.

**Trigger phrases:**

- "Update the memory map for [module]."
- "What do we know about [area]?"
- "Add [module] to the memory map."

---

## Index File

The main index lives at `.claude/skills/memory-map/index.md`.

Each entry in the index should cover:

| Field | Description |
|---|---|
| Module / Area | Name used in the codebase |
| Summary | 1–2 sentence description |
| Key files | Most important file paths |
| Postmortems | Links to relevant `postmortem/logs/` files |
| Patterns | Links to relevant sections in `codebase-patterns/patterns.md` |
| Open questions | Unresolved questions about this area |
| Last updated | Date of last meaningful update |

---

## Process

### 1. Identify the module or area

Define the scope: a single file, a directory, a service, or a cross-cutting
concern (e.g., "authentication", "database access", "CI pipeline").

### 2. Gather knowledge

- Read the relevant source files.
- Check `.claude/memories/` for related lessons and pitfalls.
- Search `postmortem/logs/` for incidents touching this area.
- Check `codebase-patterns/patterns.md` for applicable patterns.

### 3. Write or update the index entry

Add or update the entry in `index.md`. Use the template in
`templates/module-entry.md` for new entries.

Keep entries concise—this is a map, not documentation.

### 4. Link back

When writing a postmortem or adding a pattern, add a cross-reference entry in
`index.md` for the affected module(s).

---

## Rules

- Update the map after every postmortem, major feature, or refactor.
- Never delete entries; mark defunct modules as `[archived YYYY-MM-DD]`.
- Keep summaries to 1–2 sentences; link out for detail.
- The index should be scannable in under 60 seconds.
