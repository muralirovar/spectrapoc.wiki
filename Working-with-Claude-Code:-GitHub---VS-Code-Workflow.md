

## What this is

A guide for using **Claude Code** as a development collaborator alongside **VS Code** (where you write/review) and **GitHub** (where changes are tracked, reviewed, and shipped). Claude Code reads code, writes code, runs commands and tests, and can interact with GitHub (branches, commits, PRs, issue comments) — always under your review and permission.

## Why use it this way

- **Issues become executable specs** — instead of re-explaining a task, point Claude at an existing GitHub issue (e.g. "work on #2") and it pulls the requirements, acceptance criteria, and security checklist directly from there.
- **Review stays human** — Claude proposes diffs in VS Code; nothing gets committed or pushed without you seeing it first (per your configured permission level).
- **CI still gates everything** — Claude opening a PR doesn't bypass the [CI/CD pipeline](CICD-Pipeline-Guide.md); the same checks (tests, lint, security scans) run regardless of who authored the change.

## Setup

1. **Clone the repo**
   ```bash
   git clone https://github.com/muralirovar/spectrapoc.git
   ```
2. **Open the folder in VS Code**
3. **Install the Claude Code extension** (VS Code Marketplace), or run `claude` directly in VS Code's integrated terminal from the repo root
4. **Authenticate GitHub CLI** so Claude can act on GitHub on your behalf:
   ```bash
   gh auth login
   gh auth status   # confirm logged in
   ```
5. **Choose a permission mode** — how much Claude can do without asking each time:
   - **Ask every time** (recommended while ramping up): confirms before every commit, push, or PR
   - **Auto-approve routine actions**: e.g. local commits allowed automatically, but pushes/PRs still confirmed
   - Configure via `/permissions` or project settings once the team has a preference

## Day-to-day workflow

1. **Pick up an issue** — reference it by number: "Let's work on [#2](https://github.com/muralirovar/spectrapoc/issues/2)"
2. **Claude reads the issue** — requirement, acceptance criteria, size, security checklist — and proposes an approach
3. **Claude implements** — writes/edits code, runs the test suite locally
4. **You review in VS Code** — inspect the diff before anything is staged; ask for changes if needed
5. **Commit** — Claude writes a descriptive commit message referencing the issue (e.g. `Implements #2`)
6. **Push + open PR** — only with your go-ahead; PR description links back to the issue and summarizes the change
7. **CI runs automatically** — lint, tests, security scans (see [CI/CD Pipeline Guide](CICD-Pipeline-Guide.md))
8. **Review & merge** — you or a teammate reviews the PR as normal; Claude can address review comments if asked
9. **Close the loop** — merging the PR closes the linked issue (use `Closes #2` in the PR description for auto-close)

## Best Practices

- **Keep issues well-scoped** (see [Ticket Writing Guide](Ticket-Writing-Guide.md)) — a clear, sized issue with acceptance criteria gives Claude (and any teammate) a precise target.
- **Review every diff before it's committed** — treat Claude's output like a junior/peer engineer's PR, not a black box.
- **Never let Claude handle secrets directly** — API keys, tokens, and credentials belong in environment variables or a secrets manager, not typed into chat or committed to the repo.
- **One task, one branch** — ask Claude to create a feature branch per issue rather than stacking unrelated changes.
- **Use PR descriptions to preserve context** — link the issue, summarize what changed and why; this is what future reviewers (and future Claude sessions) rely on.
- **Let CI be the gate, not Claude's say-so** — a green run from Claude locally doesn't replace CI; merges should still require CI passing.

## Security Considerations

- [ ] Claude's GitHub token/CLI auth is scoped to the minimum needed (repo access, not org-wide admin)
- [ ] No secrets or credentials pasted into chat, ever — even temporarily
- [ ] Permission mode requires confirmation for pushes/PRs until the team is comfortable with the workflow
- [ ] Branch protection on `main` still applies (required reviews, required CI) regardless of who opens the PR
- [ ] Commits authored by Claude are clearly attributed (`Co-Authored-By: Claude`) for traceability
- [ ] `.gitignore` covers local config/credentials so Claude never accidentally stages them

## Related Pages

- [Ticket Writing Guide](Ticket-Writing-Guide.md)
- [CI/CD Pipeline Guide](CICD-Pipeline-Guide.md)
