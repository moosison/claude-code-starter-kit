# Skill: Self-Healing Feedback

> Capture lessons and preferences so they influence future work automatically.

---

## Purpose

After any significant event—postmortem, pattern decision, user correction, or
completed feature—distill key takeaways into the `.claude/memories/` files so
they are consulted on future tasks without prompting.

---

## When to Use

Trigger this skill when:

- A postmortem produces lessons worth remembering.
- The user corrects Claude or expresses a strong preference.
- A new architectural decision is made.
- A recurring mistake is identified.
- The user explicitly asks to "save", "remember", or "record" something.

**Trigger phrases:**

- "Remember this for next time."
- "Update the lessons / pitfalls / preferences."
- "Self-healing feedback on [event]."
- "Add this to memory."

---

## Memory File Reference

| File | Contents |
|---|---|
| `.claude/memories/lessons.md` | General lessons; things that worked or didn't |
| `.claude/memories/pitfalls.md` | Anti-patterns and known danger zones |
| `.claude/memories/preferences.md` | User or team coding/process preferences |

Create the file if it does not exist. Never delete existing entries; append only
(or clearly mark an entry as superseded).

---

## Process

### 1. Identify new learnings

Review the source material (postmortem, conversation, code review, etc.) and
extract 1–5 concrete, actionable statements.

Good lesson format:
```
- [YYYY-MM-DD] Always run `npm test` before pushing to avoid CI surprise failures.
```

Good pitfall format:
```
- [YYYY-MM-DD] Do NOT rename `.env` files in CI; they are not committed and will
  cause silent build failures.
```

Good preference format:
```
- [YYYY-MM-DD] User prefers Zod for all input validation; do not use Yup.
```

### 2. Append to the appropriate memory file

- Use `lessons.md` for general learnings about process, tools, or the codebase.
- Use `pitfalls.md` for patterns that caused real problems (errors, regressions,
  confusion).
- Use `preferences.md` for explicit user/team style or tooling choices.
- One item may go in multiple files if relevant.

### 3. Confirm with the user

After writing, briefly summarise what was saved and ask if anything should be
adjusted or added.

---

## Rules

- Never paraphrase so heavily that precision is lost. Keep lessons specific.
- Date-stamp every new entry (`[YYYY-MM-DD]`).
- Do not remove old entries; mark as `[superseded YYYY-MM-DD]` if overridden.
- Keep each entry to 1–2 sentences maximum.
