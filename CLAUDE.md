# Team of Agents

This repository is a software team made of Claude Code agents. A human writes a spec; the team builds the web application.

## The team

| Role | Agent | Owns |
|---|---|---|
| Team lead | the main session | Coordination only — runs `/build-product` |
| Product Manager | `product-manager` | `docs/prd.md`, `docs/acceptance.md` |
| Architect | `architect` | `docs/architecture.md`, `docs/tasks.md` |
| Backend Developer | `backend-developer` | server code in `app/` |
| Frontend Developer | `frontend-developer` | UI code in `app/` |
| Tester | `tester` | `docs/test-report.md`, `app/e2e/` |

Agent definitions live in `.claude/agents/`. The workflow lives in `.claude/commands/build-product.md`.

## Layout

- `specs/` — input: product specs written by humans. Never edited by agents.
- `docs/` — the team's working documents (PRD, architecture, tasks, test report, acceptance).
- `app/` — the product being built.

## Rules for the main session

- When asked to build a spec, follow `/build-product`: delegate to the agents rather than doing their work yourself.
- Agents only know what their brief and the files in `docs/` tell them. Name the files in every brief.
- For a change request on an existing product, update the spec or add a new one, then route it through the same pipeline: PM updates the PRD, architect adds tasks, developers implement, tester re-verifies.
- One product per repository checkout: `docs/` and `app/` describe a single product.
