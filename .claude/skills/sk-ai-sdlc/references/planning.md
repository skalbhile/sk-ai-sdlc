# Planning — the SOLID plan

Goal: make the design visible and agreed **before** code exists, so disagreements happen on
cheap text instead of expensive diffs.

## What the plan must answer

Write `plan.md` (from the template) covering:

- **Approach & architecture** — the components/modules involved, each one's single
  responsibility, and how data flows between them. A small **Mermaid** diagram beats paragraphs
  when structure matters (validate its syntax before saving).
- **How SOLID/readability applies here** — concretely, not as a recital. E.g. "extraction lives
  behind a `PricingStrategy` interface so new rate types don't touch the calculator" beats
  "we will follow SOLID." If a principle doesn't buy anything here, don't force it.
- **Key interfaces & contracts** — the signatures/shapes other code depends on. Getting these
  right up front is what makes tickets composable.
- **Expected outcomes & acceptance criteria** — observable results that map back to the
  requirements. These become the tests.
- **Test strategy** — which layers get unit tests, what needs integration tests, and what must
  be manually browser-verified. Name it now so tickets inherit it.
- **Risks & rollback** — what could go wrong, blast radius, and how to back out. Heavier for L
  tasks; a line or two is fine for S/M.
- **Out of scope** — restate boundaries so the breakdown doesn't quietly expand them.

## Pragmatic SOLID (the intent)

Aim for code the next engineer reads without friction:

- **S** — each unit does one thing; a function/class you can summarize in one sentence.
- **O** — extend behavior by adding, not by editing stable code, *where variation is likely*.
- **L** — subtypes honor their base's contract; no surprising overrides.
- **I** — small, focused interfaces over fat ones callers must half-ignore.
- **D** — depend on abstractions at seams that will change (I/O, external services), not on
  concretes.

Don't over-abstract speculatively. A single concrete implementation with no second use case
usually shouldn't grow an interface yet — readability first, extensibility where the plan shows
real variation.

## The gate

Present the plan and invite the user to challenge the architecture now. Wait for approval before
breaking it down. Log significant design decisions in `decisions.md`.
