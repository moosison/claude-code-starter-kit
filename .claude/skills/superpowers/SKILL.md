# Skill: Superpowers

> Enforce a **PLAN → EXECUTE → REVIEW** workflow for non-trivial tasks.

---

## Purpose

This skill prevents large, hard-to-review changes from happening without a
shared written plan. It applies to any task that touches multiple files,
changes architecture, or carries meaningful risk.

**Trigger phrases** (not slash commands—just say these in conversation):

- "Plan [task]" or "Use Superpowers to plan…"
- "Execute the plan" or "Continue the plan"
- "Update the plan because…"

---

## Mode 1: PLAN

**When to use:** Before starting any non-trivial task. Default to this mode
whenever the scope is unclear.

**Steps:**

1. **Clarify.** If the request is vague, ask 2–4 targeted questions before
   touching any code. Do not guess at intent.

2. **Inspect.** Read only the files relevant to the task. Summarize what you
   found in 3–5 bullet points.

3. **Draft the plan.** Fill in `templates/plan.md` (copy it to
   `docs/plans/<slug>.md` if the plan will be long-lived). Include:

   - **Goals** – what success looks like.
   - **Non-goals** – what is explicitly out of scope.
   - **Impacted areas / files** – list every file or module likely to change.
   - **Steps** – numbered, ordered, with an estimated difficulty
     (`easy` / `medium` / `hard`) for each.
   - **Testing strategy** – how the change will be verified.
   - **Risks & open questions** – unknowns that could derail the plan.

4. **Present the plan.** Show the plan to the user and ask for approval or
   changes before writing any code.

**Rules:**
- Never skip the plan for tasks that touch more than 2 files.
- If the user says "just do it", acknowledge the risk and confirm they want
  to proceed without a full plan.

---

## Mode 2: EXECUTE

**When to use:** After the user has approved a plan.

**Steps:**

1. Work through the numbered steps **one or a few at a time** (1–3 steps per
   batch, depending on complexity).

2. After each batch:
   - Summarize what was done (files changed, key decisions made).
   - Note any deviations from the plan and explain why.
   - Ask the user to confirm before continuing.

3. Maintain a brief **progress log** at the top of the plan file as a comment
   block, e.g.:

   ```
   <!-- Progress: Steps 1-3 complete. Step 4 in progress. -->
   ```

4. Run tests or lints after each logical milestone and report results.

**Rules:**
- Never silently skip or re-order steps.
- If a step turns out to be much harder than expected, stop and update the plan
  (switch to UPDATE_PLAN mode).
- Ask for confirmation before making large structural changes even if they are
  in the plan—confirm the user still wants to proceed.

---

## Mode 3: UPDATE_PLAN

**When to use:** When requirements change, new information surfaces, or a step
proves significantly harder/easier than estimated.

**Steps:**

1. Pause execution immediately.
2. Explain what changed and why the plan needs updating.
3. Revise the relevant sections of the plan file.
4. Re-present the updated plan and ask for approval before resuming.

**Rules:**
- Never silently diverge from the plan. Either follow it or update it first.
- Keep old plan versions legible by adding a `<!-- Updated YYYY-MM-DD: ... -->`
  comment at the top of the plan rather than erasing history.

---

## General Rules

- Prefer **small, reviewable changes** over big-bang edits.
- Cross-check all proposals against `.claude/skills/codebase-patterns/patterns.md`
  before presenting a plan.
- If a proposal deviates from a known pattern, say so explicitly and justify it.
- When in doubt, ask—don't assume.
