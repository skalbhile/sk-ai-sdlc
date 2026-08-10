# Requirements — discussion & freeze

Goal: replace assumptions with agreement. The freeze gate exists so scope stops moving before
effort is spent on design and code.

## How to run it

1. **Restate intent.** In 2–4 sentences, say what you believe the user wants and why. This
   surfaces misread requests early and cheaply.
2. **Separate known / unknown / assumed.** List what's clear, what's genuinely ambiguous, and
   what you'd otherwise assume. Only the ambiguous items need questions.
3. **Ask design-changing questions only.** If an answer wouldn't change what you build, don't
   ask it — pick a sensible default and note it. Batch questions together; number them so the
   user can answer inline. Prefer concrete options over open prompts when you can.
4. **Cover the right surface** (scale to task size):
   - **Functional** — what it must do; primary flows; inputs/outputs.
   - **Non-functional** — performance, security, accessibility, scale, browser/device targets —
     *only where relevant*.
   - **Data** — what data exists, what's needed, whether sample/seed data is available.
   - **Edge cases & errors** — empty states, failures, permissions, limits.
   - **Out of scope** — write down what you are explicitly *not* doing. This prevents scope
     creep as much as the in-scope list.
   - **Acceptance** — how the user will know it's done and correct.
5. **Write `requirements.md`** from the template.

## The FREEZE gate

Present the document and ask for explicit sign-off, e.g. *"Here are the frozen requirements —
approve as-is, or tell me what to change before we plan?"* Do not begin planning until the user
approves. Record the freeze timestamp/outcome in `decisions.md`. If requirements change after
freeze, treat it as a new decision: update the doc, note the change in `decisions.md`, and
reconfirm.

## Adaptive depth

- **XS/S:** a single "intent" paragraph plus an out-of-scope line is enough. Still get a nod.
- **M:** functional + the relevant non-functional + data + acceptance.
- **L:** all of the above, thorough edge-case coverage, and explicit risks feeding the plan.

Do **not** invent requirements the user didn't state and can't confirm. If you need one to
proceed and the user is unavailable, record it as an assumption and flag it.
