# Team of Agents

A software team made of [Claude Code](https://claude.com/claude-code) agents. You provide a spec; a Product Manager, an Architect, two Developers and a Tester build the web application.

## How it works

```
specs/my-app.md
      │
      ▼
Product Manager ──► docs/prd.md            user stories + acceptance criteria
      ▼
Architect ────────► docs/architecture.md   stack, data model, API contract
                    docs/tasks.md          ordered task list
      ▼
Backend dev  ┐
Frontend dev ┴────► app/                   code + unit tests (in parallel)
      ▼
Tester ───────────► docs/test-report.md    runs the app, checks every criterion
      │  └── bugs go back to the developers (up to 3 rounds)
      ▼
Product Manager ──► docs/acceptance.md     ACCEPTED / REJECTED
```

The main Claude Code session acts as team lead: it briefs each agent, runs developers in parallel where tasks are independent, and commits after each phase.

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
| `.claude/commands/build-product.md` | The workflow: phases, hand-offs, number of fix rounds. |
| `CLAUDE.md` | Standing rules for the team lead. |

To pin a preferred tech stack for every product, state it in the architect's file; to pin it for one product, put it in the spec's Constraints.
