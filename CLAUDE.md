# Team of Agents

This repository is a software team made of Claude Code agents. A human writes a spec; the team builds the web application.

## The team

| Role | Agent | Owns |
|---|---|---|
| Team lead | the main session | Coordination only — runs `/build-product` |
| Product Manager | `product-manager` | `docs/prd.md`, `docs/acceptance.md` |
| Architect | `architect` | `docs/architecture.md`, `docs/tasks.md` |
| Backend Developers ×10 | `backend-developer`, one instance per lane `BE-1`…`BE-10` | the server files its lane owns in `app/` |
| Frontend Developers ×10 | `frontend-developer`, one instance per lane `FE-1`…`FE-10` | the UI files its lane owns in `app/` |
| Tester | `tester` | `docs/test-report.md`, `app/e2e/` |

Agent definitions live in `.claude/agents/`. The workflow lives in `.claude/commands/build-product.md`.

## Layout

- `specs/` — input: product specs written by humans. Never edited by agents.
- `docs/` — the team's working documents (PRD, architecture, tasks, test report, acceptance).
- `app/` — the product being built.

## Rules for the main session

- When asked to build a spec, follow `/build-product`: delegate to the agents rather than doing their work yourself.
- All twenty developers share one checkout. The architect assigns every file to exactly one lane; developers edit only their lane's files and never commit. The team lead ticks `docs/tasks.md`, integrates, runs the full test suite, and commits.
- Agents only know what their brief and the files in `docs/` tell them. Name the files in every brief.
- For a change request on an existing product, update the spec or add a new one, then route it through the same pipeline: PM updates the PRD, architect adds tasks, developers implement, tester re-verifies.
- One product per repository checkout: `docs/` and `app/` describe a single product.
