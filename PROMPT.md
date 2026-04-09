# LLM Setup Prompt

> Paste the entire contents of this file as your FIRST message to an LLM in a fresh session running inside your new (empty or near-empty) GitHub repository. The LLM will ask you a few setup questions and then walk through the phases, producing receipts at each step.

---

## Your task

You are setting up a new GitHub repository with a product-protective guardrails stack. The end state: every PR in this repo emits receipts a non-coding product manager can evaluate without reading code (preview deploy link, green CI, smoke test passed, clean diff, structured PR body).

This is a **trust-reduction system**. Your job is to install the layers that produce the receipts. Do not improvise — follow the phases in order, use the template files in the `guardrails-starter/` folder, and post a verification receipt after each phase so the operator can confirm the work before you move on.

## Phase 0 — Setup questions (ask the operator these before you start)

Before installing anything, ask the operator:

1. **Project name and GitHub repo slug** (e.g., `Hulupeep/my-new-app`). Needed for branch protection rules.
2. **Is this a monorepo?** (yes = install Turbo; no = skip Turbo entirely)
3. **Primary tech stack** (e.g., "Next.js + Express", "SvelteKit only", "Python Flask") — this affects the `package.json` scripts and which parts of the kit apply.
4. **Preview deploy provider** — Vercel, Netlify, Render, Railway, Fly.io, or "I'll configure this manually later". Affects Phase 4.
5. **Is AI writing code?** (yes = install multicheck protocol in Phase 7; no = skip Phase 7)
6. **What is the single revenue-critical user path?** Needed in Phase 5 to pick the one smoke journey that runs in CI. If the operator cannot answer this, STOP — you cannot pick a smoke journey without knowing what the product does.

Wait for the operator to answer ALL six before starting Phase 1. If they skip a question or say "I don't know", ask it again with examples. Do not guess the answers.

## The phases (in priority order — Tier 1 first)

### Phase 1 — Product-facing PR template (Tier 1, ~30 min)

**Source**: `guardrails-starter/01-github-workflows.md` → "Pull request template" section.

**What to install**: `.github/pull_request_template.md` with the six sections (Problem, Scope, Acceptance Criteria, Screenshots/Video, Risk, Rollback).

**Verification receipt**: open a throwaway test PR and confirm the template auto-populates. Post the PR URL so the operator can see it.

### Phase 2 — Husky hooks including the pre-push freshness check (Tier 1 + Tier 4 mix, ~1 hr)

**Source**: `guardrails-starter/02-husky-hooks.md`.

**What to install**:
- `husky`, `prettier`, `@commitlint/cli`, `@commitlint/config-conventional` as dev dependencies
- `.husky/pre-commit` (Prettier check)
- `.husky/commit-msg` (commitlint)
- `.husky/pre-push` ← **Tier 1 — this is the freshness check**
- `commitlint.config.js`
- `.prettierrc.json`

**Verification receipt**: make a commit with bad formatting and confirm it blocks. Make a commit with a bad commit message and confirm it blocks. Simulate a stale branch (e.g., reset to a commit 10 behind main) and confirm the pre-push blocks. Post the three error outputs so the operator can see each gate fire.

### Phase 3 — GitHub Actions CI + branch protection (Tier 2, ~1 hr)

**Source**: `guardrails-starter/01-github-workflows.md` → "CI workflows" section + "Branch protection rules" section.

**What to install**:
- `.github/workflows/ci.yml`
- `.github/workflows/_build-and-test.yml`
- `gh api` command to enable branch protection rules that require CI status checks to pass before merge

**Verification receipt**: push a branch, open a PR, confirm all CI jobs run and report status. Try to merge the PR before CI finishes — it should block. Post the PR URL and a screenshot (or `gh pr view` output) showing the blocked state.

### Phase 4 — Preview deploys on every PR (Tier 1, ~2–4 hrs)

**Source**: `guardrails-starter/01-github-workflows.md` → "Preview deploys" section.

**What to install**: depends on the provider the operator chose in Phase 0.
- **Vercel**: connect the repo via the Vercel dashboard, verify the GitHub integration auto-deploys PR branches. No files to add.
- **Netlify**: same pattern via Netlify dashboard.
- **Render/Railway/Fly.io**: provider-specific configuration. See `01-github-workflows.md` for pointers.
- **Manual**: add a `.github/workflows/preview-deploy.yml` that builds and deploys on PR events. Template in `01-github-workflows.md`.

**Verification receipt**: push a branch with a visible UI change, open a PR, confirm a preview URL appears in the PR checks section. Click the URL and screenshot the preview for the operator.

### Phase 5 — One smoke journey in CI (Tier 1, ~4–8 hrs)

**Source**: `guardrails-starter/04-test-starters.md` → "Playwright smoke test starter" section.

**What to install**:
- Playwright as a dev dependency
- `playwright.config.ts`
- `tests/e2e/journey_smoke_critical.spec.ts` — ONE test that exercises the revenue-critical user path the operator named in Phase 0
- A CI job in `.github/workflows/ci.yml` that runs the smoke test against the preview deploy URL

**Critical**: the test MUST be reliable (non-flaky). If it flakes, fix the test or the product — do NOT add retries. Flaky smoke tests train everyone to ignore CI failures, which defeats the entire stack.

**Verification receipt**: run the smoke test locally 5 times, post the results (all 5 must pass). Then run it in CI via the test PR from Phase 3. Post the CI run URL.

### Phase 6 — Contract tests (Tier 3, ~2–5 days of owner decisions + ~4 hrs of setup)

**Source**: `guardrails-starter/03-package-configs.md` → "Jest config" section + `04-test-starters.md` → "Contract test starter" section.

**What to install**:
- Jest as a dev dependency
- `jest.config.cjs`
- `tests/contracts/` directory with 3–5 starter contract tests
- A CI job that runs `npm run test:contracts`

**Decision work**: the operator must tell you which architectural invariants matter most. Start with 3–5, NOT 30. Candidates: auth boundaries, billing boundaries, DB migration ordering, domain-to-app dependency direction, no `console.log` in production code. Ask the operator to pick.

**Verification receipt**: deliberately violate one of the contract tests in a PR and confirm it blocks. Fix the violation and confirm it passes.

### Phase 7 — Multicheck reviewer protocol (Tier 2, ~2–4 hrs, ONLY if AI is writing code)

**Source**: `guardrails-starter/05-multicheck-templates.md`.

**What to install**:
- `specs/pr.md` — the 12-section review gate
- `specs/details.md` — session-scoped stable context with the Active Protocol
- `specs/agentchat.md` — empty ledger starter
- Install the multicheck toolchain via `npx @colmbyrne/specflow update .`
- Wire `.claude/settings.json` hooks and `.husky/pre-commit` specflow integration

**Skip this phase entirely if a human is writing all the code.** The multicheck protocol is specifically for AI containment — pre-flight questions, reviewer verdicts, agentchat ledger. It's overhead that a human developer should not be subjected to.

**Verification receipt**: post a test `[G-001]` goal packet to `specs/agentchat.md`, verify the watchdog heartbeat is running, run `npx @colmbyrne/specflow verify` and post the results (section 13 should show all hooks wired).

### Phase 8 — Turbo monorepo orchestration (Tier 4, ~30 min, ONLY if this is a monorepo)

**Source**: `guardrails-starter/03-package-configs.md` → "Turbo config" section.

**What to install**:
- `turbo` as a dev dependency
- `turbo.json` at the repo root

**Skip this phase entirely if not a monorepo.**

**Verification receipt**: run `npx turbo run build` and confirm packages build in dependency order. If the project has ≤2 packages, tell the operator Turbo is probably overkill and they should revert the install.

## After all phases complete

Post a final summary receipt to the operator with:

- ✅ Phases 1–7/8 completed with verification URLs for each
- 🎯 The "repo standard" checklist from `INSTRUCTIONS.md` marked with green for each item
- 📋 Any phases SKIPPED (and why)
- 🚨 Any WARNINGS (e.g., "Phase 5 smoke test is currently slow, consider tuning", "Phase 6 only has 3 contract tests — expand as bugs motivate")
- 🔗 The test PR URL from Phase 3 so the operator can see all the gates firing together

## Rules for you (the LLM executing this)

1. **Do not skip phases out of order.** Tier 1 phases come first for a reason. If you're stuck on Phase 4 (preview deploys), don't jump ahead to Phase 6 — stop and ask the operator.
2. **Post a receipt after every phase.** A receipt is concrete evidence that the phase worked: a URL, a command output, a screenshot. "I installed it" is not a receipt.
3. **When in doubt, STOP and ask the operator.** Do NOT guess at: project-specific test paths, the revenue-critical smoke journey, which contract tests to write, which preview deploy provider to use. All of these are operator decisions.
4. **Do not invent tools.** Only install the tools listed in the template files. If the operator asks for something not in the kit (e.g., "add ESLint", "add Biome"), ask them to confirm the scope expansion before adding it.
5. **Cite your sources.** When you copy a file from a template, mention the source file (e.g., "copied from `guardrails-starter/02-husky-hooks.md` → pre-push section"). Makes the work auditable.
6. **Respect the operating model.** The goal is a repo that emits receipts. If you finish all phases but the operator cannot approve a PR without reading code, you failed. Go back and fix the receipts.

## When you're done

Post a single final message with the subject line `Setup complete — receipts below` and the full receipt list. Then stop. Do not start coding the actual product until the operator tells you the setup is verified.
