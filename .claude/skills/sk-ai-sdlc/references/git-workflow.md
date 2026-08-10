# Git workflow — branch per phase, commit per ticket

The mapping is deliberate: **phase → branch, ticket → commit.** It keeps history readable and
review boundaries natural.

## Branches

- One branch per **phase**, cut from the agreed base branch (usually `main`/`develop` — confirm
  which):
  ```bash
  git checkout <base>
  git pull            # only if the user wants remote sync
  git checkout -b feature/<phase-id>-<slug>
  ```
- Name pattern: `feature/<phase-id>-<slug>` — e.g. `feature/p1-auth-core`,
  `feature/p2-invoice-pdf`. Use `fix/…` or `chore/…` prefixes when the phase isn't a feature.
- All of a phase's ticket-commits live on its branch. Start the next phase's branch from the
  base (or from the previous phase's branch if it genuinely depends on unmerged work — note
  that dependency in `tickets.md`).

## Commits

- **One commit per ticket.** The commit is the ticket's deliverable — it should be green,
  self-contained, and reviewable on its own.
- **Never commit red.** Failing tests or a broken build block the commit until fixed. This is a
  hard precondition, because a red commit poisons the history and bisects.
- **Conventional commit messages**, referencing the ticket ID:
  ```
  <type>(<scope>): <summary>  [<ticket-id>]

  <why the change exists; what it does at a high level>
  ```
  `type` ∈ `feat | fix | refactor | test | docs | chore | perf | style`.

  **Example:**
  Input: implemented JWT issuing + verification for login, ticket P1-T2
  Output:
  ```
  feat(auth): issue and verify JWT on login  [P1-T2]

  Adds token issuing on successful credential check and middleware that
  verifies the JWT on protected routes. Traces to REQ-3 / plan §Auth.
  ```

## Pushing, PRs, merges — need a nod

Local branching and committing proceed freely. **Pushing, opening/merging PRs, and
force-pushing are outward/irreversible — get explicit approval first**, and state what you're
about to push where. Use `gh` for GitHub PRs when the user asks.

## Attribution

End commit messages with the required co-author trailer:
```
Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>
```
When asked to open a PR, end the PR body with:
```
🤖 Generated with [Claude Code](https://claude.com/claude-code)
```

## If the project isn't a git repo yet
Offer to `git init` before Phase 4 — the loop assumes a repo exists. Don't initialize silently.
