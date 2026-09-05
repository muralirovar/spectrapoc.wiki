<html><head></head><body><h1>DevOps 101: Git, Branching, Commits &amp; CI/CD</h1>
<p><em>A practical starter guide for developers new to DevOps workflows.</em></p>
<hr>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#1-git-basics">Git Basics</a></li>
<li><a href="https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#2-branching-strategy">Branching Strategy</a></li>
<li><a href="https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#3-commit-message-standards">Commit Message Standards</a></li>
<li><a href="https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#4-cicd-pipelines">CI/CD Pipelines</a></li>
<li><a href="https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#5-end-to-end-walkthrough-feature-to-production">End-to-End Walkthrough</a></li>
<li><a href="https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#6-quick-reference-cheat-sheet">Quick Reference Cheat Sheet</a></li>
<li><a href="https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#7-using-git-in-vs-code">Using Git in VS Code</a></li>
<li><a href="https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#8-using-claude-in-vs-code">Using Claude in VS Code</a></li>
<li><a href="https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#9-using-claude-to-write-commit-messages">Using Claude to Write Commit Messages</a></li>
</ol>
<hr>
<h2>1. Git Basics</h2>
<p>Git is a <strong>distributed version control system</strong>. Every developer has a full copy of the repository history on their local machine, which means you can commit, branch, and view history offline.</p>
<h3>1.1 Core Concepts</h3>

Term | Meaning
-- | --
Repository (repo) | The project folder tracked by Git, including its full history
Commit | A saved snapshot of changes with a message describing them
Branch | An independent line of development
Remote | A hosted version of the repo (e.g., GitHub, GitLab, Bitbucket)
Working directory | Your local files as you're editing them
Staging area (index) | Changes marked to be included in the next commit


<p>Click the mode indicator at the bottom of the prompt box to switch between them.</p>
<h3>8.6 Running the CLI Instead of the Panel</h3>
<p>If you prefer a terminal-style interface:</p>
<pre><code class="language-bash"># Requires the standalone CLI (separate from the extension)
npm install -g @anthropic-ai/claude-code

# Then, in VS Code's integrated terminal:
claude
</code></pre>
<p>The extension does <strong>not</strong> put <code>claude</code> on your terminal PATH automatically — the standalone CLI install is required for that. The CLI and the extension share the same conversation history, so you can start a chat in the panel and continue it in the terminal with <code>claude --resume</code>.</p>
<hr>
<h2>9. Using Claude to Write Commit Messages</h2>
<p>Instead of writing commit messages by hand, you can ask Claude Code (in the VS Code panel or the CLI) to look at your staged/unstaged changes and write one for you in the Conventional Commits style from Section 3.</p>
<h3>9.1 Basic Prompts</h3>
<pre><code class="language-text">commit my changes with a descriptive message
</code></pre>
<pre><code class="language-text">stage and commit the changes in src/auth/ using a conventional commit message
</code></pre>
<pre><code class="language-text">write a commit message for my current changes, following Conventional Commits
</code></pre>
<p>Claude reads your actual diff (<code>git diff</code>) before writing the message, so the summary reflects what really changed rather than a generic description.</p>
<h3>9.2 Example Interaction</h3>
<p><strong>You type in the Claude panel:</strong></p>
<pre><code class="language-text">commit my changes with a descriptive message
</code></pre>
<p><strong>Claude's response (example):</strong></p>
<pre><code class="language-text">I'll review your changes first.

Staged changes:
- src/auth/login.ts: added token refresh logic
- src/auth/login.test.ts: added test for expired token handling

Suggested commit:

  fix(auth): refresh expired tokens instead of forcing re-login

  Previously, an expired access token caused an immediate logout.
  This adds a refresh step that silently retries the request with
  a new token before falling back to re-authentication.

Running: git commit -m "fix(auth): refresh expired tokens instead of forcing re-login" -m "Previously, an expired access token caused an immediate logout. This adds a refresh step that silently retries the request with a new token before falling back to re-authentication."
</code></pre>
<p>You'll be asked to approve the commit if you're in <strong>Manual</strong> permission mode, or it will run automatically in <strong>Auto</strong>/<strong>Edit automatically</strong> mode.</p>
<h3>9.3 Tips for Better Commit Messages from Claude</h3>
<ul>
<li><strong>Stage only related changes</strong> before asking Claude to commit — a mixed diff (e.g. a bug fix + an unrelated refactor) produces a vaguer message. Split them into two commits instead.</li>
<li><strong>Ask for a specific type</strong> if Claude guesses wrong: <em>"Actually make that a <code>refactor:</code> not a <code>fix:</code>, no behavior changed."</em></li>
<li><strong>Ask it to reference an issue</strong>: <em>"commit this and reference issue #482 in the footer"</em></li>
<li><strong>Use it for PR descriptions too</strong>: <em>"summarize the changes on this branch for a pull request description"</em> — Claude can generate a full PR summary from your commit history and diff.</li>
</ul>
<h3>9.4 Example: Full Feature-Branch Flow with Claude's Help</h3>
<pre><code class="language-text">1. You:    "help me implement rate limiting on the /login endpoint"
   Claude: [writes the code across the relevant files]

2. You:    "run the tests"
   Claude: [runs the test suite, reports pass/fail]

3. You:    "commit this with a conventional commit message"
   Claude: [stages changes, writes and runs:
            git commit -m "feat(auth): add rate limiting to login endpoint"]

4. You:    "push this branch and open a PR"
   Claude: [pushes the branch, creates a pull request with an
            auto-generated description of the change]
</code></pre>
<p>This keeps you inside VS Code for the entire loop — code, test, commit, push, PR — without switching context to a browser or separate terminal.</p>
<hr>
<p><em>End of guide. Adapt branch names, pipeline steps, and tools to match your team's actual stack (GitLab CI, Jenkins, CircleCI, Azure DevOps, etc. — the concepts are the same).</em></p></body></html># DevOps 101: Git, Branching, Commits & CI/CD

*A practical starter guide for developers new to DevOps workflows.*

---

## Table of Contents

1. [[Git Basics](https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#1-git-basics)](#1-git-basics)
2. [[Branching Strategy](https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#2-branching-strategy)](#2-branching-strategy)
3. [[Commit Message Standards](https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#3-commit-message-standards)](#3-commit-message-standards)
4. [[CI/CD Pipelines](https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#4-cicd-pipelines)](#4-cicd-pipelines)
5. [[End-to-End Walkthrough](https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#5-end-to-end-walkthrough-feature-to-production)](#5-end-to-end-walkthrough-feature-to-production)
6. [[Quick Reference Cheat Sheet](https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#6-quick-reference-cheat-sheet)](#6-quick-reference-cheat-sheet)
7. [[Using Git in VS Code](https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#7-using-git-in-vs-code)](#7-using-git-in-vs-code)
8. [[Using Claude in VS Code](https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#8-using-claude-in-vs-code)](#8-using-claude-in-vs-code)
9. [[Using Claude to Write Commit Messages](https://claude.ai/chat/74f4a8b0-6afa-4068-aeb8-fa3cab342584#9-using-claude-to-write-commit-messages)](#9-using-claude-to-write-commit-messages)

---

## 1. Git Basics

Git is a **distributed version control system**. Every developer has a full copy of the repository history on their local machine, which means you can commit, branch, and view history offline.

### 1.1 Core Concepts

| Term | Meaning |
|---|---|
| **Repository (repo)** | The project folder tracked by Git, including its full history |
| **Commit** | A saved snapshot of changes with a message describing them |
| **Branch** | An independent line of development |
| **Remote** | A hosted version of the repo (e.g., GitHub, GitLab, Bitbucket) |
| **Working directory** | Your local files as you're editing them |
| **Staging area (index)** | Changes marked to be included in the next commit |

### 1.2 The Git Workflow

```
┌────────────────┐     git add      ┌────────────────┐    git commit    ┌────────────────┐    git push    ┌────────────────┐
│Working Directory│ ───────────────▶ │  Staging Area  │ ───────────────▶ │  Local Repo    │ ──────────────▶ │  Remote Repo   │
│  (your edits)    │                 │   (git add)    │                  │ (git commit)   │                 │  (git push)     │
└────────────────┘                  └────────────────┘                  └────────────────┘                 └────────────────┘
        ▲                                                                                                         │
        └─────────────────────────────────────────── git pull ─────────────────────────────────────────────────┘
```

### 1.3 Essential Commands

```bash
# Clone an existing repository
git clone https://github.com/your-org/your-repo.git

# Check current status (what's changed, staged, untracked)
git status

# Stage specific files (or use . for everything)
git add src/app.js
git add .

# Commit staged changes with a message
git commit -m "feat: add user login form"

# Push local commits to the remote
git push origin feature/login-form

# Pull the latest changes from the remote
git pull origin main

# View commit history
git log --oneline --graph --all

# See what changed in a file before staging
git diff src/app.js
```

### 1.4 Example: Your First Commit

```bash
# 1. Clone the repo
git clone https://github.com/acme/webapp.git
cd webapp

# 2. Create a new file
echo "console.log('Hello DevOps!');" > hello.js

# 3. Check status - Git sees an untracked file
git status
# On branch main
# Untracked files:
#   hello.js

# 4. Stage it
git add hello.js

# 5. Commit it
git commit -m "feat: add hello world script"

# 6. Push it
git push origin main
```

---

## 2. Branching Strategy

Branches let multiple people work on different features without stepping on each other's code. The most common beginner-friendly model is **GitHub Flow** (simpler) or **Git Flow** (more structured). Below is a GitHub Flow-style layout, which most teams starting out should use.

### 2.1 Branch Types

| Branch | Purpose | Example Name |
|---|---|---|
| `main` (or `master`) | Always production-ready / deployable | `main` |
| `develop` *(optional, Git Flow only)* | Integration branch for upcoming release | `develop` |
| Feature branch | New feature work | `feature/user-authentication` |
| Bugfix branch | Non-urgent bug fixes | `fix/navbar-alignment` |
| Hotfix branch | Urgent production fix | `hotfix/payment-crash` |
| Release branch | Prepares a release *(Git Flow only)* | `release/v2.3.0` |

### 2.2 Visual: Feature Branch Flow

```
main        ●──────●───────────────────●──────────▶
             \                         ╱
feature/login ●────●────●────●────────●  (merged via Pull Request)
              commit commit commit
```

### 2.3 Step-by-Step: Creating and Merging a Branch

```bash
# 1. Make sure main is up to date
git checkout main
git pull origin main

# 2. Create and switch to a new feature branch
git checkout -b feature/user-authentication

# 3. Work, then stage and commit as you go
git add .
git commit -m "feat: add JWT-based login endpoint"

# 4. Push the branch to the remote
git push origin feature/user-authentication

# 5. Open a Pull Request (PR) / Merge Request (MR) on GitHub/GitLab
#    -> Request review from teammates
#    -> Let CI checks run automatically (see Section 4)

# 6. Once approved and checks pass, merge into main
#    (usually done via the "Merge" button in the UI, or:)
git checkout main
git merge --no-ff feature/user-authentication

# 7. Delete the branch once merged (keeps repo clean)
git branch -d feature/user-authentication
git push origin --delete feature/user-authentication
```

### 2.4 Branch Naming Conventions

```
feature/<short-description>     e.g. feature/shopping-cart
fix/<short-description>         e.g. fix/login-timeout
hotfix/<short-description>      e.g. hotfix/checkout-500-error
chore/<short-description>       e.g. chore/update-dependencies
docs/<short-description>        e.g. docs/api-readme
```

---

## 3. Commit Message Standards

Consistent commit messages make history searchable, changelogs automatable, and code review faster. The most widely adopted standard is **Conventional Commits**.

### 3.1 Format

```
<type>(<optional scope>): <short summary>

<optional longer body>

<optional footer(s)>
```

### 3.2 Common Types

| Type | When to Use |
|---|---|
| `feat` | A new feature |
| `fix` | A bug fix |
| `docs` | Documentation only changes |
| `style` | Formatting, no logic change (whitespace, semicolons) |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `test` | Adding or correcting tests |
| `chore` | Build process, tooling, dependency updates |
| `perf` | Performance improvement |

### 3.3 Good vs. Bad Examples

```bash
# ❌ Bad — vague, no context
git commit -m "fixed stuff"
git commit -m "updates"
git commit -m "asdf"

# ✅ Good — clear type, scope, and intent
git commit -m "fix(auth): correct token expiry check"
git commit -m "feat(cart): add quantity selector to product page"
git commit -m "docs(readme): add setup instructions for Windows"
```

### 3.4 Example with a Full Body & Footer

```bash
git commit -m "fix(payment): prevent duplicate charge on double-click

The checkout button was not disabled after the first click,
allowing users to trigger multiple payment requests.

Fixes #482"
```

### 3.5 Why It Matters

- Enables **automatic changelog generation** (tools like `semantic-release`)
- Makes `git log` and `git blame` genuinely useful
- Lets CI/CD tools decide version bumps automatically (`fix` → patch, `feat` → minor, `feat!`/`BREAKING CHANGE` → major)

---

## 4. CI/CD Pipelines

**CI (Continuous Integration)**: automatically build and test every code change.
**CD (Continuous Delivery/Deployment)**: automatically ship code that passes CI to staging or production.

### 4.1 Visual: Pipeline Flow

```
Developer          CI Server                                CD
   │                   │                                     │
   │  git push          │                                     │
   ├──────────────────▶ │                                     │
   │                   ▼                                     │
   │            ┌───────────────┐                             │
   │            │  1. Checkout   │                             │
   │            └───────┬───────┘                             │
   │                    ▼                                     │
   │            ┌───────────────┐                             │
   │            │ 2. Install deps│                             │
   │            └───────┬───────┘                             │
   │                    ▼                                     │
   │            ┌───────────────┐                             │
   │            │ 3. Run tests   │──── fail ──▶ ❌ Notify dev   │
   │            └───────┬───────┘                             │
   │                    ▼ pass                                │
   │            ┌───────────────┐                             │
   │            │ 4. Build artifact/image │                   │
   │            └───────┬───────┘                             │
   │                    ▼                                     │
   │            ┌───────────────┐      ┌──────────────────┐   │
   │            │ 5. Deploy stage├────▶ │  Staging Env      │  │
   │            └───────┬───────┘      └──────────────────┘   │
   │                    ▼ (manual approval or auto)            │
   │            ┌───────────────┐      ┌──────────────────┐   │
   │            │ 6. Deploy prod ├────▶ │  Production Env   │  │
   │            └───────────────┘      └──────────────────┘   │
```

### 4.2 Example: GitHub Actions Pipeline

Save this as `.github/workflows/ci-cd.yml` in your repo:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: "20"

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Build application
        run: npm run build

  deploy:
    needs: build-and-test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Deploy to production
        run: echo "Deploying to production server..."
        # Replace with real deploy step, e.g.:
        # - AWS: aws deploy ...
        # - Docker: docker push / kubectl apply
        # - Heroku: git push heroku main
```

### 4.3 What Each Stage Does

| Stage | Purpose |
|---|---|
| **Checkout** | Pull the latest commit's code onto the CI runner |
| **Install dependencies** | Install packages (`npm ci`, `pip install`, `mvn install`) |
| **Lint** | Enforce code style automatically |
| **Test** | Run unit/integration tests to catch regressions |
| **Build** | Compile / bundle / create a Docker image |
| **Deploy (staging)** | Ship to a test environment first |
| **Deploy (production)** | Ship to end users, often gated by approval |

### 4.4 Key CI/CD Principles

- **Fail fast**: run cheap checks (lint) before expensive ones (full test suite)
- **Every merge to `main` should be deployable** — that's the whole point of CI
- **Never push directly to `main`** in a team setting — always go through a PR + pipeline
- **Keep pipelines fast** (aim for under ~10 minutes) so developers actually wait for feedback
- **Use environment gates** (staging before production) to catch issues before customers do

---

## 5. End-to-End Walkthrough: Feature to Production

```bash
# 1. Start from an updated main branch
git checkout main
git pull origin main

# 2. Create a feature branch
git checkout -b feature/add-search-bar

# 3. Make changes, then commit using conventional commit style
git add .
git commit -m "feat(search): add search bar component to navbar"

# 4. Push the branch
git push origin feature/add-search-bar

# 5. Open a Pull Request on GitHub/GitLab
#    -> CI pipeline runs automatically (lint, test, build)
#    -> Teammate reviews the code

# 6. Address review feedback (if any)
git add .
git commit -m "fix(search): handle empty query edge case"
git push origin feature/add-search-bar

# 7. Once CI passes and PR is approved, merge to main
#    -> CD pipeline automatically deploys to staging
#    -> After manual approval (or automatically), deploys to production

# 8. Clean up
git branch -d feature/add-search-bar
git push origin --delete feature/add-search-bar
```

---

## 6. Quick Reference Cheat Sheet

```bash
# Setup
git clone <url>                     # Copy a remote repo locally
git checkout -b <branch>            # Create + switch to new branch

# Daily loop
git status                          # What's changed?
git add <file>                      # Stage a file
git commit -m "type(scope): msg"    # Commit with conventional message
git push origin <branch>            # Push branch to remote
git pull origin main                # Get latest changes

# Branch cleanup
git branch -d <branch>              # Delete local branch
git push origin --delete <branch>   # Delete remote branch

# Inspecting
git log --oneline --graph --all     # Visual commit history
git diff                            # See unstaged changes
```

### Commit type quick guide
`feat` new feature · `fix` bug fix · `docs` documentation · `style` formatting ·
`refactor` code restructure · `test` tests · `chore` tooling/deps · `perf` performance

### Golden rules
1. Never commit directly to `main` — use branches + Pull Requests.
2. Write commit messages for the next person reading them (including future-you).
3. Let CI run before merging — don't skip checks "just this once."
4. Small, frequent commits/PRs beat one giant change.
5. `main` should always be deployable.

---

## 7. Using Git in VS Code

VS Code has a built-in **Source Control** panel, so you rarely need the terminal for everyday git actions. Everything below also works fine from the integrated terminal (`` Ctrl+` ``) using the commands from Section 1 — use whichever feels faster.

### 7.1 Opening the Source Control Panel

- Click the **Source Control icon** in the left Activity Bar (looks like a branching line), or press `Ctrl+Shift+G` (Windows/Linux) / `Cmd+Shift+G` (Mac).
- This panel shows: changed files, staged files, and a message box for your commit.

### 7.2 Commit — Step by Step

1. Open the **Source Control** panel (`Ctrl+Shift+G`).
2. Under **Changes**, review the modified files. Click a file to see a diff (red = removed, green = added).
3. Stage changes:
   - Click the **`+`** next to a file to stage just that file, or
   - Click the **`+`** next to **Changes** to stage everything.
4. Type your commit message in the text box at the top (follow the Conventional Commits format from Section 3, e.g. `feat(auth): add password reset flow`).
5. Click the **✓ Commit** button (or press `Ctrl+Enter` / `Cmd+Enter`).

### 7.3 Push — Step by Step

1. After committing, click the **Sync Changes** button (circular arrows icon) in the Source Control panel or the status bar at the bottom.
2. If you haven't set an upstream branch yet, VS Code prompts you to pick a remote — choose `origin`.
3. VS Code pushes your local commits to the remote automatically.

> Tip: The status bar at the bottom-left shows your current branch name with up/down arrow counts (e.g. `main ↑2 ↓0`), meaning you have 2 unpushed commits.

### 7.4 Pull — Step by Step

1. Click the **Sync Changes** button (this does a pull *and* push), or
2. Open the **Command Palette** (`Ctrl+Shift+P` / `Cmd+Shift+P`) → type `Git: Pull` → press Enter.

### 7.5 Creating and Switching Branches

1. Click the **branch name** in the bottom-left status bar (e.g. `main`).
2. Select **Create new branch...** from the dropdown that appears.
3. Type a name following the conventions in Section 2.4 (e.g. `feature/search-bar`) and press Enter.
4. VS Code automatically switches you to the new branch — the status bar updates to show it.
5. To switch back, click the branch name again and pick an existing branch from the list.

### 7.6 Merging Branches

1. Switch to the branch you want to merge **into** (usually `main`) using the status bar branch picker.
2. Open the **Command Palette** → type `Git: Merge Branch...` → select the branch you want to merge in (e.g. `feature/search-bar`).
3. If there are no conflicts, the merge completes immediately.
4. If there **are** conflicts, VS Code opens each conflicted file with inline buttons: **Accept Current Change**, **Accept Incoming Change**, **Accept Both Changes**, or **Compare Changes**. Pick the right option per conflict block, save the file, then stage and commit as usual.

> In practice, most teams merge feature branches through a **Pull Request** on GitHub/GitLab rather than merging locally — VS Code's GitHub Pull Requests extension (see Section 8) lets you create and merge PRs without leaving the editor.

### 7.7 Quick Reference: Source Control Panel Icons

| Icon / Action | Meaning |
|---|---|
| `+` next to a file | Stage that file |
| `−` next to a staged file | Unstage it |
| Pencil icon | Open inline diff editor |
| Circular arrows (⟲) | Sync (pull then push) |
| Branch name (bottom-left) | Click to switch/create branches |
| `...` (More Actions) menu | Access stash, tags, rebase, cherry-pick, etc. |

---

## 8. Using Claude in VS Code

**Claude Code** is Anthropic's coding agent, available as a VS Code extension that gives you an AI pair-programmer directly inside your editor — including help with git, refactors, debugging, and writing code across files.

### 8.1 Prerequisites

- VS Code version **1.94.0 or higher**
- Any paid Claude plan (Pro, Max, Team, or Enterprise) or a Claude Console account — no separate API key required for the extension itself

### 8.2 Installing the Extension

1. Open the **Extensions view**: `Ctrl+Shift+X` (Windows/Linux) or `Cmd+Shift+X` (Mac).
2. Search for **"Claude Code"**.
3. Click **Install**.
4. If the icon doesn't appear afterward, run **Developer: Reload Window** from the Command Palette (`Ctrl+Shift+P`).

### 8.3 Signing In

1. Open a file so the **Spark icon (✱)** appears in the top-right of the editor toolbar. Click it to open the Claude panel.
2. Click **Sign in** and complete authorization in your browser.
3. Once signed in, an onboarding checklist walks you through the basics (optional — dismiss with the X if you'd rather explore on your own).

### 8.4 Basic Usage

- **Ask a question**: type directly into the Claude prompt box, e.g. *"Explain what this function does"* or *"Why is this test failing?"*
- **Reference a file or folder**: type `@` followed by a name — Claude fuzzy-matches it (e.g. `@auth` matches `auth.js`, `AuthService.ts`, etc.)
- **Reference your current selection**: highlight code in the editor, then press `Alt+K` (Windows/Linux) / `Option+K` (Mac) to insert a reference like `@app.ts#5-10` into your prompt.
- **Review proposed changes**: depending on the permission mode (shown at the bottom of the prompt box), Claude either edits automatically or shows a side-by-side diff for you to accept/reject.

### 8.5 Permission Modes

| Mode | Behavior |
|---|---|
| **Auto** | A classifier reviews most actions instead of asking you every time |
| **Manual** | Claude asks permission before file edits and most shell commands |
| **Plan** | Claude describes its plan first; you review/comment before it starts |
| **Edit automatically** | Claude makes edits without asking |

Click the mode indicator at the bottom of the prompt box to switch between them.

### 8.6 Running the CLI Instead of the Panel

If you prefer a terminal-style interface:

```bash
# Requires the standalone CLI (separate from the extension)
npm install -g @anthropic-ai/claude-code

# Then, in VS Code's integrated terminal:
claude
```

The extension does **not** put `claude` on your terminal PATH automatically — the standalone CLI install is required for that. The CLI and the extension share the same conversation history, so you can start a chat in the panel and continue it in the terminal with `claude --resume`.

---

## 9. Using Claude to Write Commit Messages

Instead of writing commit messages by hand, you can ask Claude Code (in the VS Code panel or the CLI) to look at your staged/unstaged changes and write one for you in the Conventional Commits style from Section 3.

### 9.1 Basic Prompts

```text
commit my changes with a descriptive message
```

```text
stage and commit the changes in src/auth/ using a conventional commit message
```

```text
write a commit message for my current changes, following Conventional Commits
```

Claude reads your actual diff (`git diff`) before writing the message, so the summary reflects what really changed rather than a generic description.

### 9.2 Example Interaction

**You type in the Claude panel:**
```text
commit my changes with a descriptive message
```

**Claude's response (example):**
```text
I'll review your changes first.

Staged changes:
- src/auth/login.ts: added token refresh logic
- src/auth/login.test.ts: added test for expired token handling

Suggested commit:

  fix(auth): refresh expired tokens instead of forcing re-login

  Previously, an expired access token caused an immediate logout.
  This adds a refresh step that silently retries the request with
  a new token before falling back to re-authentication.

Running: git commit -m "fix(auth): refresh expired tokens instead of forcing re-login" -m "Previously, an expired access token caused an immediate logout. This adds a refresh step that silently retries the request with a new token before falling back to re-authentication."
```

You'll be asked to approve the commit if you're in **Manual** permission mode, or it will run automatically in **Auto**/**Edit automatically** mode.

### 9.3 Tips for Better Commit Messages from Claude

- **Stage only related changes** before asking Claude to commit — a mixed diff (e.g. a bug fix + an unrelated refactor) produces a vaguer message. Split them into two commits instead.
- **Ask for a specific type** if Claude guesses wrong: *"Actually make that a `refactor:` not a `fix:`, no behavior changed."*
- **Ask it to reference an issue**: *"commit this and reference issue #482 in the footer"*
- **Use it for PR descriptions too**: *"summarize the changes on this branch for a pull request description"* — Claude can generate a full PR summary from your commit history and diff.

### 9.4 Example: Full Feature-Branch Flow with Claude's Help

```text
1. You:    "help me implement rate limiting on the /login endpoint"
   Claude: [writes the code across the relevant files]

2. You:    "run the tests"
   Claude: [runs the test suite, reports pass/fail]

3. You:    "commit this with a conventional commit message"
   Claude: [stages changes, writes and runs:
            git commit -m "feat(auth): add rate limiting to login endpoint"]

4. You:    "push this branch and open a PR"
   Claude: [pushes the branch, creates a pull request with an
            auto-generated description of the change]
```

This keeps you inside VS Code for the entire loop — code, test, commit, push, PR — without switching context to a browser or separate terminal.

---

*End of guide. Adapt branch names, pipeline steps, and tools to match your team's actual stack (GitLab CI, Jenkins, CircleCI, Azure DevOps, etc. — the concepts are the same).*
