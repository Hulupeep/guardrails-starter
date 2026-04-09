# GitHub Workflows, PR Template, and Branch Protection

Ready-to-copy contents for the `.github/` directory of your new repo. Copy each code block into the file path listed above it.

## Pull request template

Path: `.github/pull_request_template.md`

**Why this matters (Tier 1)**: forces every PR to document the six things a non-coding PM needs to approve a change without reading code. Without this template, PR bodies are improvised and usually empty.

```markdown
## Problem

<!-- What is this PR solving? A sentence or two. Link to the issue if there is one. -->

## Scope

<!-- What does this PR change?
- Which files?
- Which user-facing surfaces?
- Which APIs or database tables? -->

## Acceptance Criteria

<!-- What does "done" look like?
- [ ] User can...
- [ ] System does...
- [ ] Error case handles... -->

## Screenshots / Video

<!-- Required for UI changes. Optional for pure backend/infra changes (explain why).
Drag images directly into the PR body, or link a Loom/screen recording. -->

## Risk

<!-- What could break?
- What depends on this change that might be affected?
- Are there performance implications?
- Are there security implications?
- Is this a breaking API change? -->

## Rollback Plan

<!-- How do we undo this if it's wrong?
- Revert the commit?
- Feature flag toggle?
- Database migration reversal?
- Manual data cleanup? -->

---

### Checks (do not edit — filled by CI)

- [ ] CI passes in a clean environment
- [ ] Preview deploy is live and clickable
- [ ] Smoke test passes against the preview deploy
- [ ] Reviewer verdict posted (human or AI reviewer)
```

**Validation**: after creating this file, open a throwaway PR and confirm the body auto-populates with the template. If it doesn't, check that the file is at exactly `.github/pull_request_template.md` (singular `template`, not plural).

## CI orchestrator

Path: `.github/workflows/ci.yml`

**Why this matters (Tier 2)**: this is the top-level workflow that fires on every PR and push to main. It calls the shared build-and-test workflow plus any additional jobs (changeset check, etc.).

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build-and-test:
    uses: ./.github/workflows/_build-and-test.yml
    secrets: inherit
    with:
      node-version: '20'

  changesets:
    name: Changeset Check
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request'
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - name: Check for changesets
        run: |
          CHANGESETS=$(git diff --name-only origin/main...HEAD -- '.changeset/*.md' | grep -v README.md | wc -l)
          if [ "$CHANGESETS" -eq 0 ]; then
            echo "::warning::No changeset found. If this PR includes user-facing changes, run 'npx changeset' to add one."
          else
            echo "Found ${CHANGESETS} changeset(s)"
          fi
```

**Note on the `changesets` job**: this is a WARNING, not a failure. Only enable it if you're using `@changesets/cli` for version management. For internal app repos that don't publish packages, delete this job entirely.

## Build and test workflow

Path: `.github/workflows/_build-and-test.yml`

The underscore prefix indicates this is a reusable workflow called by `ci.yml`. It contains three parallel jobs: Lint, Contract Tests, Build. A fourth optional job (Playwright smoke test) is shown below.

```yaml
name: Build & Test

on:
  workflow_call:
    inputs:
      node-version:
        description: 'Node.js version'
        type: string
        default: '20'

jobs:
  lint:
    name: Lint
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm run format:check

  contract-tests:
    name: Contract Tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}
          cache: npm
      - run: npm ci
      - name: Run contract tests
        run: npm run test:contracts
      - name: Run package tests
        run: npm test

  build:
    name: Build
    runs-on: ubuntu-latest
    needs: [lint, contract-tests]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}
          cache: npm
      - run: npm ci
      - run: npm run build
```

## Playwright CI job (for Phase 5 — one smoke journey)

Add this job to the `_build-and-test.yml` file above. It runs ONE smoke test against the preview deploy URL.

```yaml
  smoke-e2e:
    name: Smoke E2E (critical journey)
    runs-on: ubuntu-latest
    needs: [build]
    if: github.event_name == 'pull_request'
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: ${{ inputs.node-version }}
          cache: npm
      - run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Wait for preview deploy
        run: |
          # Wait up to 5 minutes for the preview URL to be available
          # Provider-specific: replace with your provider's deployment status check
          # Example for Vercel: use vercel-action's "wait for deployment" output
          echo "TODO: wait for preview deploy URL from provider"
      - name: Run critical smoke journey
        env:
          PLAYWRIGHT_BASE_URL: ${{ steps.preview.outputs.url }}
        run: npx playwright test tests/e2e/journey_smoke_critical.spec.ts --reporter=list
```

**Note**: the "wait for preview deploy" step is provider-specific. Replacement patterns:
- **Vercel**: use `amondnet/vercel-action` with the `github-comment: true` option and extract the preview URL from action outputs
- **Netlify**: use `jsmrcaga/action-netlify-deploy` similarly
- **Render/Railway/Fly.io**: poll the provider API for deployment status

See the provider's GitHub Actions documentation for the exact pattern.

## Preview deploy workflow (manual / self-hosted)

Path: `.github/workflows/preview-deploy.yml` — ONLY if your hosting provider doesn't have a built-in GitHub integration (Vercel, Netlify, Render, etc.). Skip this file entirely if you're using a provider-native integration.

```yaml
name: Preview Deploy

on:
  pull_request:
    types: [opened, synchronize, reopened]

concurrency:
  group: preview-${{ github.ref }}
  cancel-in-progress: true

jobs:
  deploy:
    name: Deploy PR preview
    runs-on: ubuntu-latest
    outputs:
      preview-url: ${{ steps.deploy.outputs.url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm
      - run: npm ci
      - run: npm run build
      - name: Deploy to preview subdomain
        id: deploy
        env:
          DEPLOY_TOKEN: ${{ secrets.PREVIEW_DEPLOY_TOKEN }}
        run: |
          # Replace with your self-hosted deploy command
          # Example: rsync build output to pr-${{ github.event.number }}.preview.myapp.com
          echo "TODO: deploy to preview subdomain"
          echo "url=https://pr-${{ github.event.number }}.preview.myapp.com" >> $GITHUB_OUTPUT
      - name: Comment preview URL on PR
        uses: actions/github-script@v7
        with:
          script: |
            github.rest.issues.createComment({
              owner: context.repo.owner,
              repo: context.repo.repo,
              issue_number: context.issue.number,
              body: `🚀 Preview deploy: ${{ steps.deploy.outputs.url }}`
            });
```

## Branch protection rules

**Why this matters (Tier 2)**: CI passing is advisory without branch protection. Branch protection converts "CI passed" into "this PR cannot merge until CI passes."

After your workflows are pushed to the default branch and have run at least once, configure branch protection via `gh`:

```sh
gh api repos/{owner}/{repo}/branches/main/protection \
  -X PUT \
  -f required_status_checks.strict=true \
  -f required_status_checks.contexts[]="build-and-test / Lint" \
  -f required_status_checks.contexts[]="build-and-test / Contract Tests" \
  -f required_status_checks.contexts[]="build-and-test / Build" \
  -f required_status_checks.contexts[]="build-and-test / Smoke E2E (critical journey)" \
  -f required_pull_request_reviews.required_approving_review_count=1 \
  -f enforce_admins=false \
  -f restrictions=null \
  -f allow_force_pushes=false \
  -f allow_deletions=false
```

Replace `{owner}/{repo}` with your actual repo slug.

**Key settings explained**:
- `required_status_checks.strict=true` — the "require branches to be up to date before merging" setting. This is GitHub's native branch freshness check. The pre-push hook from Phase 2 catches staleness earlier (at push time), but this is the server-side backstop.
- `required_status_checks.contexts[]` — the specific CI job names that must pass. Add your Playwright smoke job name once Phase 5 is installed.
- `required_pull_request_reviews.required_approving_review_count=1` — at least one approving review required before merge.
- `enforce_admins=false` — admins can merge without CI (for emergency fixes). Set to `true` for stricter posture.
- `allow_force_pushes=false` and `allow_deletions=false` — protect main branch from accidental destruction.

**Validation**: try to merge a PR before CI finishes. GitHub should block with "required status checks are pending". Try to force-push to main. GitHub should refuse.

## Preview deploy provider pointers

Preview deploys are the single highest-value addition to any repo (Tier 1). The setup varies by provider:

### Vercel (simplest)

1. Log in to Vercel dashboard → Import Git Repository → select your repo
2. Vercel auto-deploys every PR branch to a unique URL
3. Configure environment variables in Project Settings → Environment Variables → scope "Preview"
4. No files needed in the repo

### Netlify (also simple)

1. Log in to Netlify dashboard → New site from Git → select your repo
2. Site Settings → Deploys → Deploy contexts → enable "Deploy Previews"
3. Configure environment variables in Site Settings → Environment Variables → scope "Deploy previews"
4. No files needed in the repo

### Render (moderate)

1. Connect repo via Render dashboard
2. Create a Web Service (or Static Site, depending on stack)
3. In service settings, enable "Preview environments"
4. Render creates a new environment per PR with a URL like `https://myapp-pr-123.onrender.com`
5. Configure `render.yaml` at repo root if you want Infrastructure as Code (optional)

### Railway (moderate)

1. Connect repo via Railway dashboard
2. Create a project and service
3. Enable "PR Environments" in project settings
4. Railway creates an ephemeral environment per PR

### Fly.io (more work)

1. Install `flyctl` and authenticate
2. `fly launch` to create the production app
3. Configure a separate `fly-preview.toml` or use the `fly deploy --app $PR_APP_NAME` pattern in a GitHub Action
4. You'll need to script the preview app creation/teardown in a workflow (see the manual template above)

### Self-hosted / "I'll do this later"

Use the manual `preview-deploy.yml` workflow template above as a starting point. Customize the deploy step to match your infrastructure.

## Quick sanity check

After completing Phase 1 (PR template) and Phase 3 (CI + branch protection):

```sh
# 1. Open a throwaway test PR
gh pr create --title "test: verify guardrails stack" --body "Testing the PR template auto-populate"

# 2. Check PR template populated
gh pr view --json body

# 3. Confirm CI runs
gh pr checks

# 4. Try to merge before CI passes — should block
gh pr merge --squash  # Expected: "required status checks are pending"
```

If all four steps behave as expected, Phases 1 and 3 are validated.

## Source attribution

These templates are adapted from `claims-monorepo/.github/workflows/` (the working CI at the time this kit was created). If you want to see a battle-tested variant, look at that directory. Differences:

- `claims-monorepo` uses Node 24; this kit defaults to Node 20 because it's the current LTS
- `claims-monorepo` CI does NOT currently have a Playwright job — the kit adds one because the session analysis determined that was a Tier 1 gap
- `claims-monorepo` does NOT have a preview deploy workflow — same reason
- `claims-monorepo` does NOT have a `pull_request_template.md` — same reason

The kit INCLUDES the gaps `claims-monorepo` still has, on purpose, because the kit represents the target state and `claims-monorepo` represents the current state.
