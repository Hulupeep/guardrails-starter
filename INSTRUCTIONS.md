# Setup Instructions

Human-readable, phase-by-phase setup guide. Follow these in order. Tier 1 items come first because they produce the highest-value receipts.

> **Before you start**: you need a fresh (or nearly fresh) GitHub repository, `gh` CLI installed and authenticated, Node.js 20+, and ~1 day of focused setup time. You can split the work across days — each phase is independent after Phase 0.

## Phase 0 — Prerequisites and decisions

Before touching any files, answer these six questions:

1. **GitHub repo slug** (e.g., `my-org/my-new-app`)
2. **Monorepo?** yes or no → determines whether Phase 8 (Turbo) applies
3. **Tech stack** → determines which `package.json` scripts to include
4. **Preview deploy provider** → Vercel, Netlify, Render, Railway, Fly.io, or "manual"
5. **AI writing code?** yes or no → determines whether Phase 7 (multicheck) applies
6. **Revenue-critical user path** → the single user flow that, if broken, costs you money or trust. Needed for Phase 5.

If you can't answer all six, stop and figure them out first. Guessing on these produces the wrong setup.

## Phase 1 — Product-facing PR template (Tier 1, ~30 min)

**Goal**: every new PR in your repo auto-populates with a structured template that forces the builder to document problem, scope, acceptance criteria, screenshots, risk, and rollback plan.

**Steps**:
1. Create the file `.github/pull_request_template.md` at your repo root
2. Copy the template content from [`01-github-workflows.md`](01-github-workflows.md) → "Pull request template" section
3. Commit and push to your default branch
4. Open a throwaway test PR to confirm the template auto-populates

**Validation**: the test PR body should be pre-filled with the six section headings. If it's not, check the file path (`.github/pull_request_template.md` — plural-less `template`, not `templates/`).

**Time**: 30 minutes including the test PR.

## Phase 2 — Husky hooks + pre-push freshness check (Tier 1 for pre-push, Tier 4 for the others, ~1 hour)

**Goal**: block obviously-bad commits at the developer's machine before they reach CI. The pre-push hook specifically blocks stale branches from being pushed.

**Recommended steps (via `@colmbyrne/specflow`)**:

1. `npm install --save-dev husky prettier @commitlint/cli @commitlint/config-conventional` — supporting tools
2. `npx @colmbyrne/specflow init .` — installs all four hooks (pre-commit, commit-msg, post-commit, pre-push) AND wires up `.claude/settings.json` for Claude Code tool hooks
3. `npx @colmbyrne/specflow verify` — section 13 should show all hook files `✅ current` and all matchers `✅ wired`
4. Create `commitlint.config.js` and `.prettierrc.json` from [`03-package-configs.md`](03-package-configs.md)

**Why specflow is the recommended path**: it ships versioned copies of every hook, handles updates via `npx @colmbyrne/specflow update .`, includes the Tier 1 pre-push branch freshness check automatically (v0.5.0+), ships the file-scoped pipeline compliance regression detector automatically (v0.5.0+), and correctly wires the `Edit` matcher in `.claude/settings.json` for Claude Code users (v0.5.1+ fixed a `jq` dedupe bug that was silently dropping it in v0.5.0).

**Manual fallback steps** (only if `npx` / npm registry access is unavailable, or if you want to diverge from the specflow-shipped version):

1. `npm install --save-dev husky prettier @commitlint/cli @commitlint/config-conventional`
2. `npx husky init` — creates `.husky/` directory
3. Copy the hook contents from [`02-husky-hooks.md`](02-husky-hooks.md) for each file:
   - `.husky/pre-commit` (Prettier check)
   - `.husky/commit-msg` (commitlint)
   - `.husky/pre-push` ← **Tier 1 — the freshness check**
4. `chmod +x .husky/pre-commit .husky/commit-msg .husky/pre-push`
5. Create `commitlint.config.js` and `.prettierrc.json` from [`03-package-configs.md`](03-package-configs.md)

**Validation** (both paths):
- Make a commit with bad formatting → should block
- Make a commit with message "fix stuff" (no conventional format) → should block
- Reset your branch to a commit 10 behind main, try to push → should block with the freshness check
- All three should show clear error messages pointing at the fix

**Time**: 30 minutes via specflow, 1 hour via manual path, including the three validation tests.

## Phase 3 — GitHub Actions CI + branch protection (Tier 2, ~1 hour)

**Goal**: every PR runs CI in a clean environment (no local caches, no stale `node_modules`) and cannot merge until CI passes.

**Steps**:
1. Create `.github/workflows/ci.yml` from [`01-github-workflows.md`](01-github-workflows.md) → "CI orchestrator" section
2. Create `.github/workflows/_build-and-test.yml` from the same file → "Build and test workflow" section
3. Commit, push, open a PR to confirm CI runs and jobs pass
4. Enable branch protection rules via `gh`:
   ```sh
   gh api repos/{owner}/{repo}/branches/main/protection \
     -X PUT \
     -f required_status_checks.strict=true \
     -f required_status_checks.contexts[]="build-and-test / Lint" \
     -f required_status_checks.contexts[]="build-and-test / Contract Tests" \
     -f required_status_checks.contexts[]="build-and-test / Build" \
     -f required_pull_request_reviews.required_approving_review_count=1 \
     -f enforce_admins=false \
     -f restrictions=null
   ```

**Validation**: try to merge a PR before CI completes — GitHub should block you with "required status checks are pending". Wait for CI to go green, then merge succeeds.

**Time**: 1 hour including the branch protection configuration and one test merge.

## Phase 4 — Preview deploys on every PR (Tier 1, ~2–4 hours)

**Goal**: every PR gets a live, clickable preview URL. Clicking the URL shows the change running on real infrastructure.

**Steps** (pick the path matching your provider):

### If using Vercel

1. Connect your GitHub repo to Vercel via the Vercel dashboard
2. In project settings, enable "Preview Deployments" (usually on by default)
3. Add environment variables the preview needs (DB URL, API keys) as "Preview" scope
4. No files to add to the repo

### If using Netlify

1. Connect your GitHub repo to Netlify via the Netlify dashboard
2. Site settings → "Deploy contexts" → enable "Deploy previews" for pull requests
3. Add environment variables as "Deploy preview" scope
4. No files to add to the repo

### If using Render / Railway / Fly.io

See provider-specific docs. All support PR previews but config is provider-specific. Pointers in [`01-github-workflows.md`](01-github-workflows.md) → "Preview deploys" section.

### If self-hosting or "manual"

Add `.github/workflows/preview-deploy.yml` from [`01-github-workflows.md`](01-github-workflows.md) → "Manual preview deploy workflow template" section. This requires you to have a deploy script and a subdomain pattern (e.g., `pr-123.preview.myapp.com`).

**Validation**: push a branch with a visible UI change, open a PR, confirm a preview URL appears in the PR's "Checks" section or as a bot comment. Click the URL and confirm the change is visible.

**Time**: 2–4 hours depending on provider. Vercel/Netlify are fastest; self-hosted is slowest.

## Phase 5 — One smoke journey in CI (Tier 1, ~4–8 hours)

**Goal**: one reliable Playwright test covering the revenue-critical user path runs in CI on every PR, blocking merge if it fails.

**Steps**:
1. `npm install --save-dev @playwright/test`
2. `npx playwright install --with-deps chromium` (only install Chromium to keep CI fast)
3. Create `playwright.config.ts` from [`04-test-starters.md`](04-test-starters.md) → "Playwright config" section
4. Create `tests/e2e/journey_smoke_critical.spec.ts` from the same file → "Smoke test starter" section
5. Adapt the test to the revenue-critical path you identified in Phase 0 (e.g., "sign up → create resource → verify persistence")
6. Run it locally 5 times in a row to confirm it's non-flaky
7. Add a Playwright job to `.github/workflows/_build-and-test.yml` (see [`01-github-workflows.md`](01-github-workflows.md) → "Playwright CI job" section)
8. Configure the job to run the smoke test against the preview deploy URL (you'll need a way to extract the URL from the PR — provider-specific)
9. Add the new job to the branch protection required-checks list via `gh api` (similar to Phase 3)

**Critical**: if the test flakes even ONCE in the 5 local runs, do not ship it. Fix the test or fix the product. Flaky smoke tests train your team to ignore CI failures, which destroys the entire trust-reduction system.

**Validation**: open a test PR, confirm the smoke test runs against the preview deploy and passes. Intentionally break the product in a PR, confirm the smoke test fails and blocks the merge.

**Time**: 4–8 hours including picking the journey, writing the test, making it reliable, wiring it to the preview URL, and validating both green and red states.

## Phase 6 — Contract tests (Tier 3, ~4 hours + decision work)

**Goal**: a narrow set of Jest tests that protect architectural invariants (auth boundaries, DB migration ordering, package dependency direction). Keep it narrow early.

**Steps**:
1. `npm install --save-dev jest @types/jest ts-jest`
2. Create `jest.config.cjs` from [`03-package-configs.md`](03-package-configs.md) → "Jest config" section
3. Create `tests/contracts/` directory
4. Write 3–5 starter contract tests using [`04-test-starters.md`](04-test-starters.md) → "Contract test starter" section as a template
5. Add `"test:contracts": "jest --config jest.config.cjs"` to your `package.json` scripts
6. Add a "Contract Tests" job to `.github/workflows/_build-and-test.yml` (see `01-github-workflows.md`)

**Decision work** (don't skip this): pick 3–5 invariants that matter MOST for your product. Candidates:

- No circular dependencies between packages (if monorepo)
- No imports from app-level code into domain-level code (if using DDD)
- Every API route has input validation (e.g., Zod schema)
- No hardcoded secrets in source files
- No `console.log` in production code (must use structured logger)
- Every database migration is numbered sequentially with no gaps

Start with 3 that are most likely to catch real regressions. Add more only when specific bugs motivate them. **Over-specifying contracts early freezes the wrong architecture** and makes refactoring expensive.

**Validation**: deliberately violate one contract in a PR, confirm the CI blocks. Fix and confirm the PR goes green.

**Time**: 4 hours of setup + however long it takes you to decide on the 3–5 invariants (can be hours to days depending on your familiarity with the codebase).

## Phase 7 — Multicheck reviewer protocol (Tier 2, ~2–4 hours, ONLY if AI is writing code)

**Goal**: structured builder/reviewer protocol for AI-generated code. Forces intent to be written down and independently verified before merge.

**Skip this phase entirely if a human is writing all the code.**

**Steps**:
1. `npx @colmbyrne/specflow init .` — installs the multicheck scripts and hooks
2. `npx @colmbyrne/specflow update .` — ensures you have the latest hook versions (currently v0.5.1)
3. Create `specs/` directory at your repo root
4. Create `specs/pr.md` from [`05-multicheck-templates.md`](05-multicheck-templates.md) → "pr.md template" section
5. Create `specs/details.md` from the same file → "details.md template" section
6. Create `specs/agentchat.md` as empty (just a header) from the same file → "agentchat.md starter" section
7. Run `npx @colmbyrne/specflow verify` to confirm all hooks are wired

**Validation**: `npx @colmbyrne/specflow verify` section 13 should show all hooks `✅ current` and all matchers `✅ wired`. If anything is missing or outdated, re-run `update .` and re-verify.

**Time**: 2–4 hours including reading the multicheck docs so you understand what the builder and reviewer should do.

## Phase 8 — Turbo monorepo orchestration (Tier 4, ~30 min, ONLY if monorepo)

**Goal**: parallel build/test/lint across packages in a monorepo with caching.

**Skip this phase entirely if this is not a monorepo.**

**Steps**:
1. `npm install --save-dev turbo`
2. Create `turbo.json` at your repo root from [`03-package-configs.md`](03-package-configs.md) → "Turbo config" section
3. Update your `package.json` scripts to route build/test/lint through Turbo (see `03-package-configs.md` → "package.json scripts" section)

**Validation**: `npx turbo run build` should build all packages in dependency order. `npx turbo run test` should run all tests.

**Time**: 30 minutes.

**Caveat**: if your monorepo has ≤2 packages, Turbo is probably overkill. Revert the install and use plain `npm run` commands.

## The final "repo standard" checklist

After all applicable phases complete, verify that your repo satisfies this merge gate for every PR:

- [ ] Branch is fresh against main (pre-push hook or branch protection)
- [ ] PR stays in draft until problem, scope, and acceptance criteria are written (PR template)
- [ ] CI passes on a clean machine (Phase 3)
- [ ] Preview deploy exists and is clickable from the PR page (Phase 4)
- [ ] One critical smoke journey passes against the preview deploy (Phase 5)
- [ ] Reviewer signs off on scope, risk, and rollback (Phase 7 if AI, human review otherwise)
- [ ] Then merge

If all seven items are green, the work is merge-ready and can be approved without reading code. If any is missing or failing, the PR blocks.

## Cost estimate

- **Phase 0**: zero time if you already know the answers; potentially days if you don't
- **Phase 1**: 30 min
- **Phase 2**: 1 hour
- **Phase 3**: 1 hour
- **Phase 4**: 2–4 hours (provider-dependent)
- **Phase 5**: 4–8 hours (the time sink — picking the journey and making it reliable)
- **Phase 6**: 4 hours of setup + decision time for the invariant list
- **Phase 7**: 2–4 hours (optional, AI-only)
- **Phase 8**: 30 min (optional, monorepo only)

**Total for a minimal Tier 1 + Tier 2 setup**: about 1 day of focused work.

**Ongoing cost**: ~20 minutes per PR for the builder (filling in the template, waiting for CI, clicking through the preview). About 5 minutes per PR for the reviewer (reading the template, clicking the preview, checking the smoke test). Rising gracefully with project complexity.

## When to revisit this setup

Re-read this doc and adjust your setup when:

- **You add a new revenue-critical user path** → add a second smoke journey to CI in Phase 5
- **You discover a bug the existing stack didn't catch** → add a contract test or a smoke journey to protect against regression
- **CI runtime exceeds 5 minutes consistently** → audit which checks are slow and either optimize or move to a less-frequent schedule
- **Your team is ignoring CI failures** → that's alarm fatigue; investigate the false-positive rate and tighten the gates that fire spuriously
- **You switch from AI-coded to human-coded or vice versa** → add or remove Phase 7 (multicheck) accordingly
