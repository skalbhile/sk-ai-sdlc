# sk-ai-sdlc

A Claude Code **skill** that runs feature development through a small set of approval gates:

> Triage → **freeze requirements** → SOLID **plan** → **breakdown** into phases & tickets →
> per-ticket loop (Design → Code → Tests → Manual browser test → Verify with sample data → Fix →
> Self-review → Commit → Document) → wrap-up.

**Git mapping:** one branch per **phase**, one commit per **ticket**.
**Design values:** gates you approve (never autopilot), adaptive depth (scales down to tiny
changes), traceability (ticket → plan → requirement), and **context economy** (terse, skimmable
docs so the token budget stays with the code).

## Use it

In any project, ask Claude Code to build a feature the usual way ("build X following our flow",
"start feature development for Y") — the skill triggers on feature/end-to-end work. Or invoke it
explicitly:

```
/sk-ai-sdlc
```

It creates working docs under `docs/sk-ai-sdlc/<feature-slug>/` in the target project.

## Install

- **This project:** already at `.claude/skills/sk-ai-sdlc/` — auto-discovered here.
- **Globally (all your projects):** copy or symlink it into your personal skills dir:
  ```bash
  ln -s "$(pwd)/.claude/skills/sk-ai-sdlc" ~/.claude/skills/sk-ai-sdlc
  ```
- **Share:** commit this repo; anyone who clones and points Claude Code at it gets the skill.

## Layout

```
.claude/skills/sk-ai-sdlc/
├── SKILL.md                 # orchestrator: phases, gates, guardrails
├── references/              # on-demand detail per phase
│   ├── requirements.md  planning.md  tickets.md
│   ├── implementation.md  git-workflow.md  documentation.md
└── assets/templates/        # lean doc templates to copy & fill
    ├── requirements.md  plan.md  tickets.md
    ├── progress.md  decisions.md  test-report.md  bug-report.md
```

## Author

**Sandip Kalbhile**
- GitHub: [@skalbhile](https://github.com/skalbhile)
- Email: sakalbhile@gmail.com

## License

MIT — see [LICENSE](LICENSE).
