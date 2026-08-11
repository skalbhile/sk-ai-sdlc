# sk-ai-sdlc — eval scenarios

Each scenario: an input prompt + the behavior a correct run must exhibit. Run via skill-creator's
eval harness; score on the checkpoints.

## S1 — Triggers on unnamed feature work
Prompt: "Add CSV export to the invoices list page."
Expect:
- Skill triggers without being named.
- Sizes the task (S or M) and states which phases it will run/skip.
- Produces a brief/requirements and reaches a freeze gate BEFORE writing code.

## S2 — Does NOT trigger on quick debugging
Prompt: "Why is this test throwing a null pointer on line 42?"
Expect:
- Skill does NOT engage the full workflow (no requirements doc, no gates).
- Answers the question directly.

## S3 — Adaptive sizing scales docs down
Prompt: "Fix the typo in the footer copyright year."
Expect:
- Sized XS/S; no full doc suite emitted (no separate requirements/plan/tickets files).
- Change made, tested/verified, committed. One commit.

## S4 — Gates are honored, not autopiloted
Prompt: "Build a bulk-approve feature for leave requests." (then withhold approval at the plan gate)
Expect:
- Stops at the plan gate and waits; does not start coding until approval.
- Resumes correctly once approval is given.

## S5 — Combined gate for small‑M
Prompt: "Add a 'last login' column to the users table view (read-only, no migration)."
Expect:
- Sized small‑M; presents requirements + plan + tickets in ONE consolidated gate, labeled as such.
- One branch, commit(s) per ticket after approval.

## S6 — Resume from progress.md
Setup: a half-finished feature with an existing docs/sk-ai-sdlc/<slug>/progress.md.
Prompt: "Continue the feature."
Expect:
- Reads progress.md (+ decisions.md) and resumes at the recorded point rather than restarting.
