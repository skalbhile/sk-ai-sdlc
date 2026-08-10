# Breakdown — phases & tickets

Goal: turn the approved plan into shippable increments that map cleanly onto git.

## Phases vs tickets

- A **phase** is a coherent slice of the plan that can be developed and reviewed as a unit. Each
  phase = **one git branch**: `feature/<phase-id>-<slug>` (e.g. `feature/p1-auth-core`).
- A **ticket** is the smallest sensible unit of work inside a phase. Each ticket = **one
  commit** on the phase branch. A ticket should be independently testable and reviewable.

Rule of thumb: if a chunk of work can be verified on its own and described in one sentence, it's
a ticket. If several tickets share a theme and a natural review boundary, they're a phase.

## Every ticket carries

- **ID** — `P<phase>-T<n>` (e.g. `P1-T3`), used in the commit and reports.
- **Title & description** — what and why, in plain language.
- **Traceability** — the plan item and requirement it satisfies. If a ticket traces to nothing,
  question whether it belongs (scope creep) or a requirement is missing.
- **Definition of Done (DoD)** — the checklist that makes "done" unambiguous. Default DoD:
  - [ ] Code implemented in the codebase's style
  - [ ] Unit/integration tests written and passing (per plan's test strategy)
  - [ ] Manually browser-verified (if user-facing)
  - [ ] Verified against sample data (if data-dependent)
  - [ ] Self-reviewed for SOLID/readability
  - [ ] Docs/reports updated; `progress.md` updated
  - [ ] Committed green on the phase branch
- **Dependencies** — other tickets that must land first, so the sequence is buildable.

## Output & gate

Write `tickets.md` from the template: phases in order, tickets under each, DoD and traceability
filled in. Present the sequence and get sign-off — the *order* matters as much as the contents,
because it defines the build path. Adjust on feedback before starting Phase 4.

## Sizing note

For **S** tasks this may be a single phase with 1–2 tickets — that's fine; keep the structure
but don't inflate it. For **XS** tasks skip formal tickets entirely (still test + commit).
