# Documentation — what, where, when

Documentation is a continuous byproduct of the workflow, not a final chore. If it's written as
you go, it's accurate; if it's written at the end, it's fiction.

## Where everything lives

```
docs/sk-ai-sdlc/<feature-slug>/
├── requirements.md   # Phase 1 — frozen scope
├── plan.md           # Phase 2 — SOLID plan
├── tickets.md        # Phase 3 — phases, tickets, DoD, traceability
├── progress.md       # live state; updated every ticket — the resume point
├── decisions.md      # assumptions & decisions log; append-only
└── reports/
    ├── <ticket-id>-test-report.md   # per ticket, written in loop step 10
    └── <ticket-id>-bug-report.md    # only when a non-trivial bug was fixed
```

`<feature-slug>` is a short kebab-case name for the feature (e.g. `invoice-pdf-export`).

## When each doc is written/updated

| Doc | Created | Updated |
| --- | --- | --- |
| `requirements.md` | Phase 1, at freeze | if scope changes post-freeze (with a decisions entry) |
| `plan.md` | Phase 2 | if the design changes materially during build |
| `tickets.md` | Phase 3 | as tickets are added/split/reordered |
| `progress.md` | Phase 0 | **every ticket** (loop step 10) and at each gate |
| `decisions.md` | Phase 0 (empty) | whenever an assumption or decision is made |
| `reports/*` | in loop step 10 | as bugs are found/fixed |

## Context economy (read this first)

These docs are re-read by the model on every resume, so their size is a running tax on the
context window and token budget. Keep them lean:

- **Bullets and tables over paragraphs.** If a table row carries it, don't write a sentence.
- **Reference by ID, don't restate.** The plan cites requirement IDs; tickets cite plan items;
  reports cite ticket IDs. Never copy content across docs — link it.
- **Decisions, not deliberation.** Record what was decided and why in one line; drop the
  back-and-forth that led there.
- **Prune as you go.** When a section is superseded, replace it — don't accumulate stale layers
  (exception: `decisions.md`, which is append-only by design but stays terse).
- **A doc you must read in full to use is too long.** Aim for skimmable. Terseness here buys
  room for the actual code.

## Committing the docs

These working docs are part of the feature's trail, but whether they belong in version control
is a per-project call — make it explicit, don't default silently.

- **Default:** commit `docs/sk-ai-sdlc/<feature-slug>/` alongside the feature (in-repo
  traceability, consistent with commit-per-ticket). Include the current docs in the ticket's
  commit.
- **Confirm once, early.** At the Phase 3 gate (or before the first commit), confirm the intent
  with the user and honor the project's convention: if the repo gitignores planning/scratch docs
  — or the team keeps them out of VCS — keep them local (or gitignored) instead. Record the
  choice in `decisions.md` so later tickets don't re-litigate it.
- **Never commit secrets.** No credentials, tokens, internal URLs, or customer data in the docs —
  they're as public as the repo.

## Principles

- **`progress.md` is sacred.** It's how work resumes across sessions — keep it truthful and
  current. Stale progress is worse than none.
- **`decisions.md` is append-only.** Never rewrite history there; add new entries. It's the
  record of *why* things are the way they are.
- **Reports are evidence, not prose.** A test report says what was run and the result; a bug
  report is symptom → cause → fix → confirmation. Short and concrete beats long and vague.
- **Keep docs in sync with reality at wrap-up.** In Phase 5, reconcile requirements/plan/tickets
  with what actually shipped, and write the short feature summary.
- **Validate rendered content** (Mermaid, tables) before saving so docs open cleanly.
