# Codebase Patterns

> Authoritative guide to architecture and coding standards for this project.
> Cross-check all proposals against this file before implementing.

---

## How to Use This File

- **Before adding a new pattern:** check it isn't already here.
- **Before deviating from a pattern:** state the reason explicitly in the PR.
- **After a pattern decision:** append a new section with the date it was adopted.

---

## 1. Project Structure

```
src/
  components/     # React UI components (one file per component)
  hooks/          # Custom React hooks
  lib/            # Framework-agnostic utilities
  services/       # API/backend service clients
  types/          # Shared TypeScript types and interfaces
  pages/          # Route-level components (if using file-based routing)
tests/
  unit/           # Jest/Vitest unit tests (mirror src/ structure)
  integration/    # Integration tests
docs/
  plans/          # Long-lived plans from the Superpowers skill
.claude/
  skills/         # Claude skill definitions
  memories/       # Durable Claude memories
```

---

## 2. TypeScript Conventions

- **Strict mode on.** All new files must compile with `"strict": true`.
- **No `any`.** Use `unknown` + type guard, or a precise type.
- **Interfaces for object shapes, types for unions/intersections.**
- **Export types explicitly:** `export type { Foo }` not `export { Foo }`.
- **File naming:** `camelCase.ts` for utilities, `PascalCase.tsx` for components.

---

## 3. Input Validation

- **Always use Zod** for runtime input validation (API boundaries, form data,
  environment variables).
- Define schemas in `src/lib/schemas/` and import them where needed.
- Never use Yup; Zod is the project standard.

Example:
```ts
import { z } from 'zod';

export const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
});

export type CreateUserInput = z.infer<typeof CreateUserSchema>;
```

---

## 4. API Endpoints

- All REST endpoints live under `/api/v1/`.
- Return shape:
  ```json
  { "data": { ... }, "error": null }
  // or
  { "data": null, "error": { "code": "...", "message": "..." } }
  ```
- Always validate request bodies with a Zod schema before processing.
- Use HTTP status codes correctly: 200/201 success, 400 bad request,
  401 unauthenticated, 403 forbidden, 404 not found, 500 server error.

---

## 5. Error Handling

- **Never swallow errors silently.** Either handle, re-throw, or log.
- Use a typed `AppError` class (or equivalent) for domain errors.
- In async functions, prefer `try/catch` over `.catch()` chains.
- Log errors with context (module name, operation, relevant IDs).

---

## 6. Testing

- **Unit tests** live next to source in `tests/unit/` mirroring `src/`.
- **Test file naming:** `<module>.test.ts`.
- **Mocking:** mock at the module boundary; avoid mocking internal implementation
  details.
- **Coverage target:** aim for ≥ 80% line coverage on new code.
- Run `npm test` before every push.

---

## 7. Git & PR Conventions

- Branch naming: `feat/<slug>`, `fix/<slug>`, `chore/<slug>`, or
  `claude/<slug>` for Claude-initiated branches.
- Commit messages: imperative mood, max 72 chars subject line.
  Body explains *why*, not *what*.
- One logical change per PR. Split large changes into a series of focused PRs.

---

## 8. Environment Variables

- All env vars must be declared and validated in `src/lib/env.ts` using Zod.
- Never access `process.env` directly outside `env.ts`.
- Document every variable in `.env.example`.

---

## Appendix: Pattern Decisions Log

| Date | Decision | Rationale |
|---|---|---|
| 2026-03-19 | Zod for all input validation | Type-safe, composable, no extra deps |
| 2026-03-19 | Strict TypeScript, no `any` | Prevent runtime surprises |
| 2026-03-19 | Unified API response envelope | Consistent error handling client-side |
