# guardrails-starter

A self-contained template kit for standing up a new GitHub repository with product-protective defaults. Designed to be handed to an LLM (Claude Code, Cursor, ChatGPT, similar) as a single instruction set that produces a working, merge-gated repository in under a day.

> **The operating model this kit produces**: every PR in the resulting repo emits receipts a non-coding product manager can evaluate without reading code. Preview deploy link. Green CI. Smoke test passed. Clean diff. Structured PR body. Reviewer verdict. **Manage by receipts, not by trust.**

## Who this is for

- A product manager setting up a new GitHub repo for an AI-coded or contractor-built product
- A developer bootstrapping a new repo who wants opinionated defaults rather than deciding each layer from scratch
- Anyone handing a "set up my new repo" task to an LLM and wanting the LLM to produce a working, merge-gated repo without hand-holding

## How to use this kit

### Option 1 — Give it to an LLM (fastest)

1. Clone this repo into a scratch directory, OR into the new project's parent directory
2. Start a fresh LLM session in the new (empty) project repo
3. Paste the contents of [`PROMPT.md`](PROMPT.md) into the LLM as your first message
4. The LLM asks setup questions (project name, monorepo yes/no, preview deploy provider, etc.) and walks through the phases
5. After each phase, the LLM posts a verification receipt so you can see the work before moving on

### Option 2 — Set it up yourself (follow the instructions manually)

1. Read [`INSTRUCTIONS.md`](INSTRUCTIONS.md) top-to-bottom
2. Work through the phases in order — **Tier 1 items first** (preview deploys, smoke test, pre-push hook, PR template)
3. Reference the numbered content files (`01-*.md` through `05-*.md`) for ready-to-copy file contents

## About specflow (the underlying toolchain)

Most of the hooks in this kit are installed and managed by **`@colmbyrne/specflow`** — an npm package that ships:

- An installer: `npx @colmbyrne/specflow init .` — wires up `.husky/` and `.claude/hooks/` in one command
- An updater: `npx @colmbyrne/specflow update .` — pulls the latest hook versions when new ones ship
- A verifier: `npx @colmbyrne/specflow verify` — reports which hooks are installed, which are outdated, and which matchers are wired in `.claude/settings.json` for Claude Code tool hooks
- The actual hook scripts (`pre-commit`, `pre-push`, `commit-msg`, `post-commit`, `check-pipeline-compliance.sh`) in a version-tracked package

**You can install the hooks manually** by copying the file contents from [`02-husky-hooks.md`](02-husky-hooks.md) into your repo. **But the recommended path is to let specflow manage them**, because:

- **Versioned and auditable** — section 13 of `verify` shows which hooks are current, outdated, or missing. Manual copies drift.
- **One-command updates** — `npx @colmbyrne/specflow update .` pulls the latest, including the pre-push branch freshness check (ships with v0.5.0+) and the file-scoped pipeline compliance regression detector (also v0.5.0+).
- **Correct wiring for Claude Code** — if you use Claude Code, the installer handles `.claude/settings.json` matcher registration correctly. v0.5.1 specifically fixed a `jq` dedupe bug that was silently dropping the `Edit` matcher during the v0.5.0 install.
- **Multicheck integration** — if you use the multicheck protocol (Phase 7), specflow is the toolchain that ships the reviewer/builder hooks, the watchdog script, and the contract scanner. Using specflow means you get multicheck wiring for free.

**Use specflow as the install path in Phases 2 and 7**. Use the manual file contents in `02-husky-hooks.md` only as a reference for what each hook does, or as a fallback if `npx` / npm registry access isn't available in your environment.

Specflow is open source, shipped via npm as `@colmbyrne/specflow`, and maintained alongside the [multicheck protocol repo](https://github.com/Hulupeep/multicheck). Version as of this kit's writing: v0.5.1.

## File index

| File | Purpose |
|---|---|
| [`README.md`](README.md) | This file. Overview, audience, usage. |
| [`PROMPT.md`](PROMPT.md) | A prompt to hand to an LLM that drives the full setup end-to-end. |
| [`INSTRUCTIONS.md`](INSTRUCTIONS.md) | Human-readable phase-by-phase setup guide with time estimates and validation steps. |
| [`01-github-workflows.md`](01-github-workflows.md) | `.github/workflows/ci.yml`, `_build-and-test.yml`, `pull_request_template.md`, preview deploy pointers, branch protection config. |
| [`02-husky-hooks.md`](02-husky-hooks.md) | `.husky/pre-commit`, `commit-msg`, `post-commit`, and the critical `pre-push` freshness check. |
| [`03-package-configs.md`](03-package-configs.md) | `package.json` scripts, `turbo.json`, `commitlint.config.js`, `.prettierrc.json`, `jest.config.cjs`. |
| [`04-test-starters.md`](04-test-starters.md) | Starter contract test and starter Playwright smoke journey. |
| [`05-multicheck-templates.md`](05-multicheck-templates.md) | `specs/pr.md`, `specs/details.md`, `specs/agentchat.md` templates for AI-coded repos. |

## Priority hierarchy (read this before skipping any phase)

The phases in `INSTRUCTIONS.md` are ordered by **product value**, not by engineering convenience. If you only have time to do part of the setup, do the Tier 1 items and defer the rest.

**Tier 1 — product-protective (do these first)**

- **Preview deploys on every PR** (Phase 4). A clickable preview URL gives a PM more signal than any static check.
- **One smoke journey in CI** (Phase 5). One reliable end-to-end test against the preview deploy, blocking merge if it fails.
- **Branch freshness pre-push hook** (Phase 2). Blocks pushes from stale branches before they contaminate PRs.
- **Product-facing PR template** (Phase 1). Forces every PR to include problem/scope/AC/screenshots/risk/rollback.

**Tier 2 — merge-gate protection**

- GitHub Actions CI in a clean environment (Phase 3)
- Branch protection rules (Phase 3)
- Multicheck reviewer protocol if AI is writing code (Phase 7)

**Tier 3 — boundary protection**

- Contract tests (Phase 6) — start with 3–5, not 30

**Tier 4 — hygiene (valuable but not the first thing to add)**

- Husky hooks (Phase 2) except the pre-push freshness check which is Tier 1
- Turbo (Phase 8) — skip entirely if not a monorepo
- Commitlint (Phase 2)
- Changesets — skip entirely unless you publish npm packages

## What this kit deliberately does NOT include

- **Deployment configuration for a specific cloud** (Vercel/Netlify/Render/Fly/Railway). Covered in `INSTRUCTIONS.md` as pointers, not config — because every provider has slightly different setup and this kit aims to be provider-agnostic.
- **Source code scaffolding**. No React/Next/Express boilerplate. That's what `create-next-app`, `create-react-app`, or framework CLIs are for.
- **Database schema**. Domain-specific, not template-able.
- **A specific test framework other than Jest**. If you prefer Vitest, adapt the contract test starter in `04-test-starters.md`.

## Caveats and known limitations

- **Opinionated**. This kit picks specific tools (Jest, Husky, Turbo, GitHub Actions, Playwright, multicheck). If you have strong preferences for Vitest, Lefthook, Nx, Lerna, GitLab CI, or Cypress, adapt the templates — the structure is transferable, the specific tools are not sacred.
- **Node/TypeScript oriented**. The templates assume a Node.js + TypeScript project. Python/Go/Rust projects would need adaptation (GitHub Actions jobs, test frameworks, husky equivalents).
- **Not automatically maintained**. When the source templates in `claims-monorepo` or the multicheck protocol evolve, this kit does NOT auto-update. Treat it as a snapshot from 2026-04-09. Re-pull periodically if you want fresh defaults.

## Source attribution

This kit is distilled from:

- `claims-monorepo/docs/claims-alert-tooling-for-product.md` — the full PM framing for every tool in this kit
- `claims-monorepo/.husky/*` — working husky hooks
- `claims-monorepo/.github/workflows/*` — working CI workflows
- `claims-monorepo/specs/pr.md` — the multicheck PR review gate
- `claims-monorepo/specs/upstream-handoff-2026-04-09.md` — proposals the multicheck agent folded (Q7 recon, harness triage, pre-push hook)
- `/home/xanacan/projects/code/multicheck/` — the multicheck protocol source
- The 2026-04-08/09 sessions with `theboss` reviewer and the builder that surfaced the branch freshness gap, the cross-layer enum gap, the pre-code reconnaissance discipline, and the trust-reduction framing

## License

MIT — see [`LICENSE`](LICENSE) for the full text. Free to use, fork, adapt, and redistribute.
