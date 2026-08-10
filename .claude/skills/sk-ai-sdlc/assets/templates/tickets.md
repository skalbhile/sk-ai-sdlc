# Tickets — <feature-slug>

**Status:** DRAFT | APPROVED (<date>)

## Phase P1 — <name>  ·  branch: `feature/p1-<slug>`
| Ticket | Title | Traces | Depends on | Done |
| --- | --- | --- | --- | --- |
| P1-T1 | <title> | REQ-1 / plan §<x> | — | [ ] |
| P1-T2 | <title> | REQ-2 / plan §<x> | P1-T1 | [ ] |

## Phase P2 — <name>  ·  branch: `feature/p2-<slug>`
| Ticket | Title | Traces | Depends on | Done |
| --- | --- | --- | --- | --- |
| P2-T1 | <title> | REQ-3 / plan §<x> | P1 | [ ] |

## Definition of Done (applies to every ticket)
- [ ] Code in codebase style
- [ ] Unit/integration tests pass (per plan)
- [ ] Browser-verified (if user-facing)
- [ ] Verified vs sample data (if data-dependent)
- [ ] Self-reviewed (SOLID/readability)
- [ ] Docs + `progress.md` updated
- [ ] Committed green on phase branch

<Note per-ticket DoD deviations inline only when they differ from the above.>
