# Team of Agents

A software team made of [Claude Code](https://claude.com/claude-code) agents. You provide a spec; a Product Manager, an Architect, ten Backend Developers, ten Frontend Developers and a Tester build the web application.

## How it works

```
specs/my-app.md
      │
      ▼
Product Manager ──► docs/prd.md            user stories + acceptance criteria
      ▼
Architect ────────► docs/architecture.md   stack, data model, API contract
                    docs/tasks.md          tasks split into lanes BE-1…10, FE-1…10
      ▼
1 backend dev ────► app/                   scaffolding (alone, first)
      ▼
10 backend devs  ┐
10 frontend devs ┴► app/                   one lane each, all in parallel
      ▼
Team lead ────────► integrate, run the full test suite, commit
      ▼
Tester ───────────► docs/test-report.md    runs the app, checks every criterion
      │  └── bugs go back to the developers (up to 3 rounds)
      ▼
Product Manager ──► docs/acceptance.md     ACCEPTED / REJECTED
```

The main Claude Code session acts as team lead: it briefs each agent, launches the developers in parallel, integrates their work, and commits after each phase.

### How twenty developers share one codebase

The developers are twenty instances of two agent definitions, not twenty files. They all edit the same checkout at once, so the architect gives every file to exactly one lane, and the scaffolding step installs all dependencies and creates the shared files up front. Developers touch only their lane's files and build against the written API contract rather than each other's code. The team lead runs the full test suite when they all return.

The architect uses only as many lanes as the product has independent work for. A small spec such as the example to-do app may fill three or four lanes per side; the ten-per-side capacity pays off on larger specs. Running twenty agents at once also uses tokens quickly.

## Use it

1. Open this repository in Claude Code (terminal, desktop, or claude.ai/code).
2. Write a spec in `specs/` — copy `specs/TEMPLATE.md`, or try the included `specs/example-todo-app.md`.
3. Run:

   ```
   /build-product specs/example-todo-app.md
   ```

4. When it finishes, the app is in `app/`, with run instructions in `docs/architecture.md` and the verdict in `docs/acceptance.md`.

## Customise the team

| File | What to change |
|---|---|
| `.claude/agents/*.md` | Each agent's role, rules and tools. Add roles (designer, security reviewer, DevOps) by adding a file. |
| `.claude/agents/architect.md`, `.claude/commands/build-product.md` | The team size: change the lane counts (10 backend, 10 frontend) in both. |
| `.claude/commands/build-product.md` | The workflow: phases, hand-offs, number of fix rounds. |
| `CLAUDE.md` | Standing rules for the team lead. |

To set up the same team in another repository, paste the prompt in `SETUP_PROMPT.md` into Claude Code there.

To pin a preferred tech stack for every product, state it in the architect's file; to pin it for one product, put it in the spec's Constraints.
