# 

## What is CI/CD?

**Continuous Integration (CI)** — every code change is automatically built, linted, and tested as soon as it's pushed or opened as a PR. Catches breakage before it reaches other developers or main.

**Continuous Delivery/Deployment (CD)** — a change that passes CI is automatically packaged and pushed toward an environment (staging, then production), either with a manual approval gate (Delivery) or fully automatically (Deployment).

Together, CI/CD is the automated pipeline: **code → build → test → package → deploy**, replacing manual, ad-hoc release steps with a repeatable, auditable process.

## Why do we need it?

- **Catch bugs early** — a broken build or failing test is flagged on the PR, not after merge or in production.
- **Consistent, repeatable releases** — the same steps run every time; no "works on my machine" deploys.
- **Faster feedback loop** — developers know within minutes if their change is safe, not after a manual QA pass days later.
- **Security gate built in** — dependency scanning, secret scanning, and SAST can run automatically on every change instead of relying on someone remembering to run them.
- **Audit trail** — every deploy is tied to a specific commit, build log, and test result — critical for incident response and compliance.
- **Reduces manual/human error** — no one manually SCPing files to a server or forgetting a migration step.

For this project specifically: since we're building an ingestion API handling client documents and credentials (see [Ticket Writing Guide](Ticket-Writing-Guide.md)), CI/CD is also where we enforce the security checklist automatically — e.g. failing the build if a secret is committed or a high-severity CVE is introduced.

## Pipeline Stages (typical)

1. **Trigger** — on push / PR to `main` (or any branch, per policy)
2. **Install & build** — install dependencies, compile/build artifacts
3. **Lint & static analysis** — code style, SAST (e.g. CodeQL, Semgrep)
4. **Test** — unit tests, then integration tests
5. **Security scan** — dependency/CVE scan (e.g. `npm audit`, Dependabot, Snyk), secret scanning
6. **Package** — build container image / artifact, tag with commit SHA
7. **Deploy to staging** — automatic on merge to `main`
8. **Manual approval gate** (optional, recommended for production)
9. **Deploy to production**
10. **Post-deploy checks** — smoke tests, health checks; auto-rollback on failure

## How to Set It Up (GitHub Actions example)

GitHub Actions is the natural default since the repo is already on GitHub.

### 1. Create the workflow file

`.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up runtime
        uses: actions/setup-node@v4   # swap for setup-python, setup-java, etc. per stack
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm ci

      - name: Lint
        run: npm run lint

      - name: Run tests
        run: npm test

      - name: Dependency vulnerability scan
        run: npm audit --audit-level=high
```

### 2. Add branch protection

In repo **Settings → Branches → Branch protection rules** for `main`:
- Require the CI workflow to pass before merging
- Require at least one PR review
- Require branches to be up to date before merging
- Disallow force pushes to `main`

### 3. Add secret scanning & Dependabot

**Settings → Code security and analysis**:
- Enable **Secret scanning** (blocks commits containing known credential patterns)
- Enable **Dependabot alerts** and **Dependabot security updates**
- Enable **CodeQL** analysis for SAST

### 4. Add a deploy workflow (once an environment exists)

`.github/workflows/deploy.yml` — triggered on merge to `main`, builds and pushes an artifact/image, then deploys to staging automatically. Gate production behind a GitHub **Environment** with required reviewers:

```yaml
  deploy-production:
    needs: build-and-test
    runs-on: ubuntu-latest
    environment:
      name: production   # configure required reviewers in Settings → Environments
    steps:
      - name: Deploy
        run: ./scripts/deploy.sh
```

### 5. Secrets management

- Store credentials (deploy keys, cloud tokens) in **Settings → Secrets and variables → Actions**, never in code or workflow files.
- Scope secrets to specific environments (staging vs. production) rather than repo-wide where possible.

## Security Checklist for the Pipeline Itself

- [ ] No secrets hardcoded in workflow YAML — use GitHub Secrets
- [ ] Third-party GitHub Actions pinned to a commit SHA (not `@main`/`@latest`) to prevent supply-chain attacks
- [ ] Secret scanning and Dependabot enabled on the repo
- [ ] SAST (e.g. CodeQL) runs on every PR
- [ ] Production deploys require manual approval (protected Environment)
- [ ] Branch protection prevents pushing directly to `main`
- [ ] Build logs don't print secrets/tokens (mask sensitive output)
- [ ] Least-privilege `GITHUB_TOKEN` permissions set explicitly per workflow (`permissions:` block)

## Next Steps for This Project

1. Confirm tech stack (currently repo is empty) so the workflow steps (build/test commands) can be finalized
2. Add `.github/workflows/ci.yml` once first code lands
3. Enable Dependabot + secret scanning + CodeQL in repo settings
4. Define staging/production environments and required reviewers before first deploy
