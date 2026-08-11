---
name: sk-ai-sdlc
description: >-
  Structured, gated feature-development workflow for building software in a disciplined, reviewable way:
  discuss and freeze requirements, write a SOLID plan, break it into phases and tickets,
  then implement each ticket through Design → Code → Tests → Manual browser test → Verify
  with sample data → Fix → Self-review → Commit, documenting throughout. One git branch per
  phase, one commit per ticket. Use this whenever the user wants to build a new feature,
  ship a change end-to-end, "follow our flow / our SDLC", start feature development, or asks
  to plan-then-build anything non-trivial — even if they don't name the skill. Scales down to
  small changes and up to large features. Not for one-off questions, quick debugging, or code
  explanation.
---

# sk-ai-sdlc — Adaptive Feature Development Workflow

This skill runs a feature from idea to committed, documented code through a small number of
**approval gates**. It is a general-purpose workflow: point it at any project and it adapts to
the codebase and the size of the change.

Two ideas govern everything:

1. **Gates, not autopilot.** At each gate you present work and wait for the user's explicit
   go-ahead before moving on. Never silently jump phases. The user can always say "skip the
   ceremony, just build it" — honor that.
2. **The workflow adapts to the work.** A one-line fix does not need a requirements document.
   Size the task first (see *Adaptive sizing*) and skip phases that add no value — but say
   which ones you're skipping and why, so the user can pull them back in.

"SOLID" here means: write code that a competent engineer would find readable, single-purpose,
and easy to extend. It is a guiding principle, not a bureaucratic checklist — apply it where it
earns its keep, don't contort simple code to satisfy an acronym.

---

## The flow at a glance

```
0. Triage & adaptive sizing        → pick which phases apply
1. Requirements  ─(FREEZE gate)─►  requirements.md signed off
2. Plan (SOLID)  ─(gate)────────►  plan.md signed off
3. Breakdown     ─(gate)────────►  phases + tickets with DoD, traceability
4. Per-ticket loop (repeat):
      Design → Code → Tests → Manual browser test → Verify w/ sample data
      → Fix bugs → Self-review (SOLID) → Commit → Document
   ├─ one git BRANCH per PHASE
   └─ one COMMIT per TICKET
5. Wrap-up       ─(gate)────────►  integration check, final docs, summary
```

Documentation is produced *continuously*, not at the end. See `references/documentation.md`.

---

## Working artifacts

All planning/tracking docs for a feature live together, inside the target project:

```
docs/sk-ai-sdlc/<feature-slug>/
├── requirements.md      # frozen requirements (Phase 1)
├── plan.md              # SOLID plan (Phase 2)
├── tickets.md           # phases → tickets, DoD, traceability (Phase 3)
├── progress.md          # live state — the resume point across sessions
├── decisions.md         # assumptions & decisions log
└── reports/
    ├── <ticket-id>-test-report.md
    └── <ticket-id>-bug-report.md   # only when bugs were found/fixed
```

Application code goes in the project's normal source tree — **never** inside `docs/`.

At the very start of any session, check whether `docs/sk-ai-sdlc/<feature-slug>/progress.md`
exists. If it does, read it (plus `decisions.md`) and resume from the recorded state rather
than restarting. `progress.md` is the source of truth for "where are we".

---

## Phase 0 — Triage & adaptive sizing (always)

Before anything, understand the request and size it. Read existing code if this is a
brownfield change so your plan fits reality.

Assign a rough size and use it to choose depth:

| Size | Looks like | Phases typically run |
| --- | --- | --- |
| **XS** | typo, copy tweak, trivial one-liner | Just do it. Skip 1–3. Still test + commit. |
| **S** | small isolated change, clear ask | Light Requirements (a sentence), light Plan, 1–2 tickets |
| **M** | a feature with a few moving parts | Full 1→5, but concise docs |
| **L** | multi-component feature, real risk | Full 1→5, thorough docs, explicit risks/rollback |

State the size and the phases you intend to run/skip, then proceed. If the user disagrees,
adjust. When in doubt, lean slightly heavier — it's cheaper to trim than to recover from a
skipped requirement.

**Artifact set scales with size — don't emit five files for a small change:**

| Size | Docs to write |
| --- | --- |
| **XS** | None. Do it, test, commit. |
| **S** | One `brief.md` (intent + out-of-scope + a few plan bullets + 1–2 tickets with DoD) **+** `progress.md`. Do **not** create separate `requirements.md` / `plan.md` / `decisions.md` unless a real assumption or design decision arises — then add just that file. |
| **M / L** | Full set: `requirements.md`, `plan.md`, `tickets.md`, `progress.md`, `decisions.md`. |

The gates still apply at every size (you still get sign-off on the brief); only the *number and
size of documents* shrinks. Emitting the whole suite for an S task is the failure mode to avoid —
it spends context the change doesn't warrant.

**Combined gate for small‑M.** When a task sizes to M but is on the small side — roughly ≤3
tickets, no migrations, no new architectural surface — you MAY present Requirements, Plan, and
Breakdown together at a **single consolidated gate** for one approval, instead of three separate
ones. It's still a real freeze: summarize scope, approach, and the ticket list in one message and
wait for explicit go-ahead. Keep the three separate gates for L tasks, anything with migrations or
data risk, or when the user wants to challenge the design step by step. When you combine, say so
("presenting requirements + plan + tickets together — small-M") so the user can ask you to split.

Create `docs/sk-ai-sdlc/<feature-slug>/progress.md` (and the size-appropriate docs above) and
record the plan.

---

## Phase 1 — Requirements (FREEZE gate)

> For a small‑M task you may fold this gate into a single combined gate with Phases 2–3
> (see *Combined gate for small‑M* in Phase 0). The freeze still stands; only the number of
> approval round-trips shrinks.

Goal: turn a fuzzy ask into a clear, agreed scope **before** designing anything.

1. Analyze intent. List what you understand, what's ambiguous, and what you're assuming.
2. Ask **only the questions that actually change the design.** Batch them; don't drip.
   Follow `references/requirements.md` for how to ask and what to cover (functional,
   non-functional, out-of-scope, edge cases, data).
3. Write `requirements.md` from the template.
4. **FREEZE gate:** present it and ask for explicit sign-off. Do not start planning until the
   user confirms. Record the freeze (and any late changes) in `decisions.md`.

Skip to a single-sentence "intent" for XS/S tasks — but still get a nod before building.

Detail: `references/requirements.md`. Template: `assets/templates/requirements.md`.

---

## Phase 2 — Plan (SOLID) (gate)

Goal: decide **how** to build it, with the design visible before code exists.

Produce `plan.md` covering: approach & architecture (components, responsibilities, data flow),
how SOLID/readability applies here, key interfaces/contracts, expected outcomes &
acceptance criteria, test strategy (unit / integration / manual browser), risks & rollback,
and anything explicitly out of scope. Prefer a small diagram (Mermaid) when structure matters.

Present it and wait for approval. Encourage the user to challenge the design now — it's the
cheapest place to change it.

Detail: `references/planning.md`. Template: `assets/templates/plan.md`.

---

## Phase 3 — Breakdown into phases & tickets (gate)

Goal: convert the plan into shippable increments.

- **Phases** are coherent chunks of the plan that each become **one git branch**
  (`feature/<phase-id>-<slug>`).
- **Tickets** are the smallest sensible units of work inside a phase; each becomes **one
  commit**. A ticket should be independently testable.
- Every ticket carries a **Definition of Done** and **traceability** back to a plan item and
  requirement, so nothing drifts or gets invented.

Write `tickets.md` from the template, present it, and get sign-off on the sequence.

Detail: `references/tickets.md`. Template: `assets/templates/tickets.md`.

---

## Phase 4 — Per-ticket implementation loop

For **each ticket**, run this loop. This is the heart of the skill — follow
`references/implementation.md` for the full detail. Summary:

1. **Branch check** — ensure you're on the phase's branch (`feature/<phase-id>-<slug>`);
   create it from the base branch at the start of the phase.
2. **Design** — briefly, the shape of this ticket's change (only if non-trivial).
3. **Code** — implement in the SOLID/readable style of the surrounding codebase.
4. **Tests** — write/run unit + integration tests as the plan's test strategy dictates.
5. **Manual browser test** — for anything user-facing, actually drive it in the browser
   (use the Browser tools / `run` skill) and confirm the behavior. Capture what you checked.
6. **Verify with sample data** — if the feature needs data, **ask whether to seed sample
   data**, then exercise the real flow with it. Don't assume; offer.
7. **Fix bugs** — anything found in 4–6 gets fixed here; log non-trivial ones in a bug report.
8. **Self-review (SOLID)** — reread the diff with fresh eyes against the plan and readability.
   Consider `/simplify` or `/code-review` if available.
9. **Commit** — one commit for the ticket, conventional message, on the phase branch.
   **Never commit red** (failing tests/build). See `references/git-workflow.md`.
10. **Document** — write the ticket's test report; update `progress.md` (mark ticket done,
    note anything learned) and `decisions.md` if a decision was made.

Then present the ticket outcome and move to the next ticket. When a phase's tickets are all
done and green, that branch is ready (merge/PR per the user's preference).

Detail: `references/implementation.md` and `references/git-workflow.md`.

---

## Phase 5 — Wrap-up (gate)

When all phases are done:

1. Integration pass — verify the phases work together (run the suite; browser-check the whole
   flow).
2. Finalize docs — ensure requirements/plan/tickets reflect what was actually built; write a
   short feature summary and a consolidated test report.
3. Present a wrap-up: what shipped, what was skipped/deferred, known limitations, follow-ups.
4. Confirm branch/merge/PR handling with the user.

---

## Guardrails (apply throughout)

- **Approvals are per-gate and per-session.** One "yes" doesn't authorize the next gate.
- **Outward/irreversible actions need a nod:** pushing, opening PRs, deleting, force-pushing,
  running destructive migrations. Branch + local commits are fine to proceed with.
- **Never commit failing code.** Green tests/build is a precondition for every commit.
- **Record, don't guess.** When you must assume something the user could have answered, write
  the assumption to `decisions.md` and flag it at the next gate.
- **Keep `progress.md` current** every loop iteration — it's how work resumes cleanly.
- **Match the codebase.** Mirror existing naming, structure, and test conventions rather than
  imposing new ones.
- **Context economy is a constraint, not a nicety.** The context window and token budget are
  finite and shared with the actual coding work. Every artifact this skill produces must be
  **precise and skimmable**: bullets and tables over prose, decisions over deliberation, links
  over repetition. Don't restate the requirement in the plan, the plan in the tickets, and the
  tickets in the report — reference by ID instead. Write what a teammate needs to act, then
  stop. A doc that must be re-read in full to be useful has failed. This applies to your own
  messages too: report outcomes tightly, don't narrate.

## Reference files

Read these on demand — don't preload all of them.

- `references/requirements.md` — running the requirements discussion and freeze
- `references/planning.md` — writing a SOLID plan; how SOLID applies pragmatically
- `references/tickets.md` — phases vs tickets, DoD, traceability
- `references/implementation.md` — the per-ticket loop in full, incl. browser testing & seeding
- `references/git-workflow.md` — branch-per-phase, commit-per-ticket, message conventions
- `references/documentation.md` — what to document, where, and when

Templates live in `assets/templates/` — copy and fill, don't reinvent.
