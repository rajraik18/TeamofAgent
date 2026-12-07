# Setup prompt

Paste the prompt below into Claude Code in any repository to set up the same agent team there. Change the two numbers on the first line of the prompt to resize the team.

````text
Set up this repository as a team of Claude Code agents that builds a web application from a spec I provide. Team size: 10 backend developers and 10 frontend developers, plus a product manager, an architect and a tester. The main session acts as team lead.

First look at what is already in the repo. Do not overwrite existing files: if CLAUDE.md or README.md exist, add a section to them; if there is already application code, treat its location as the product directory instead of creating `app/`, and tell the agents to follow the existing stack and conventions.

Create:

1. Agent definitions in `.claude/agents/` (frontmatter: name, description, tools; body: the role's instructions). Each ends with a "report back" section and must never report work as done that it did not run or verify.
   - `product-manager` (Read, Write, Edit, Glob, Grep): turns the spec into `docs/prd.md` — summary, goals and non-goals, numbered user stories with P0/P1/P2 priority, observable and testable acceptance criteria per story, assumptions, blocking open questions only. Stays inside the spec and picks no technology. Later writes `docs/acceptance.md` with a criterion-by-criterion ACCEPTED/REJECTED verdict.
   - `architect` (adds Bash, WebSearch, WebFetch): turns the PRD into `docs/architecture.md` (stack with reasons, directory structure, data model, exact API contract, frontend pages, install/run/test commands) and `docs/tasks.md`. Task T-1 is scaffolding, done alone and first, and must install every dependency and create all shared files so later work adds new files rather than editing shared ones. The remaining tasks are split into lanes BE-1…BE-N and FE-1…FE-N, one developer per lane; each lane lists its ordered tasks, the files it exclusively owns (no file in two lanes) and its own dev-server port. Lanes are balanced and independent, grouped into waves only where ordering is unavoidable. Use only as many lanes as the product has independent work for; no filler.
   - `backend-developer` and `frontend-developer` (Read, Write, Edit, Glob, Grep, Bash): one definition each, launched once per lane. Each implements only its lane, builds against the written API contract rather than other lanes' code, writes and runs tests for its own work, and reproduces a bug before fixing it. Hard rules: edit only files the lane owns; never edit `docs/tasks.md`, dependency manifests or lockfiles; never run git commands that change the tree or history; use the lane's port and stop servers afterwards; report needed shared-file changes and design deviations instead of making them.
   - `tester` (Read, Write, Edit, Glob, Grep, Bash): independent of the developers. Installs and starts the app using the documented commands, runs the test suite, verifies every P0/P1 acceptance criterion against the running app (API calls, and a real browser via Playwright with tests kept in an `e2e/` folder), probes unhappy paths and a mobile viewport, and writes `docs/test-report.md` with a PASS/FAIL verdict, a per-criterion table, reproducible bugs with severity and owner, and what was not tested. Never fixes application code, never marks a criterion passed without observing it, never weakens a test.

2. A `/build-product <spec path>` command in `.claude/commands/build-product.md` that makes the main session the team lead. It delegates everything and names the files to read and write in every brief, because agents share no context. Phases:
   1. PM writes the PRD; ask me only about blocking open questions.
   2. Architect writes the design and lanes; check every P0/P1 criterion is covered.
   3. Build: run T-1 with one backend developer and verify the skeleton starts; then launch one developer per lane, all in a single message so they run concurrently; then the lead integrates — ticks tasks, records deviations in the architecture doc, checks for files changed outside lane ownership, runs the full install, build and test suite — and sends unfinished work back out in parallel.
   4. Tester writes the test report.
   5. On FAIL, bugs go back in parallel grouped by owning lane, then re-test; at most 3 rounds, then stop and report what remains.
   6. PM gives final acceptance.
   The lead commits after each phase and wave, and finishes by telling me the verdict, unmet or untested criteria, how to run the app, and the PM's assumptions.

3. `specs/` with a README, a `TEMPLATE.md` (what it is, features, out of scope, constraints including optional tech stack, definition of done) and one small example spec. Agents never edit specs.

4. `docs/` for the team's working documents and, if needed, an empty product directory.

5. CLAUDE.md rules for the main session: the team table with who owns which file, the layout, delegate rather than do the agents' work, the shared-checkout and file-ownership rule, and that change requests go through the same pipeline. Also a README section explaining the workflow, how to run it, and where to change the team size.

When done, commit, and tell me how to run the first build. Do not run a build yet.
````
