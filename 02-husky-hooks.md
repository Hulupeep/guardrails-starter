# Husky Hooks

Ready-to-copy contents for the `.husky/` directory. Includes the critical `pre-push` freshness check (Tier 1) and the standard pre-commit / commit-msg / post-commit hooks (Tier 4 hygiene).

## Recommended install path: specflow (one command)

The fastest and most reliable way to install all the hooks in this document is via `@colmbyrne/specflow`, which ships a versioned copy of every hook and wires them up in one command:

```sh
# 1. Install the husky supporting tools (specflow doesn't install these for you)
npm install --save-dev husky prettier @commitlint/cli @commitlint/config-conventional

# 2. Let specflow install and wire up all the hooks
npx @colmbyrne/specflow init .

# 3. Verify everything wired correctly
npx @colmbyrne/specflow verify
```

This installs `.husky/pre-commit`, `.husky/commit-msg`, `.husky/post-commit`, `.husky/pre-push`, AND the Claude Code tool hooks in `.claude/hooks/` (if you're using Claude Code). Section 13 of `verify` shows which hooks are current, outdated, or missing.

**To update hooks later** when specflow ships new versions:

```sh
npx @colmbyrne/specflow update .
npx @colmbyrne/specflow verify
```

**Why this is recommended over manual copy-paste**:

- **The pre-push branch freshness check ships automatically** (v0.5.0+). You don't need to hand-paste the hook from this doc.
- **The file-scoped pipeline compliance regression detector ships automatically** (v0.5.0+). File-scoped means it exits silently on writes to files unrelated to the journey pipeline — no more alarm fatigue from whole-repo scans.
- **`.claude/settings.json` wiring is correct** for Claude Code tool hooks, including the `Edit` matcher that v0.5.1 specifically fixed (earlier versions had a `jq` dedupe bug that silently dropped it).
- **Updates are one command** instead of copy-pasting every hook script change from this kit.
- **Versioned and auditable** — `verify` section 13 shows exactly which hooks are current and which are stale.

The rest of this document lists each hook's contents for reference, so you can understand what specflow installs. **Use the manual contents below only if you can't use `npx` (offline / network-restricted environments), or if you want to diverge from the specflow-shipped version for project-specific reasons.**

## Manual install (fallback path)

If you can't use specflow, install husky manually:

```sh
npm install --save-dev husky prettier @commitlint/cli @commitlint/config-conventional
npx husky init
```

This creates `.husky/` and adds a `prepare` script to `package.json` so husky re-installs on `npm install`. Then copy each hook's contents from the sections below into the corresponding file.

## Pre-commit hook (Tier 4)

Path: `.husky/pre-commit`

**Why this matters**: blocks commits with bad formatting or failing tests. Fast feedback (under 30 seconds for a typical project).

```sh
#!/bin/sh

# Specflow pre-commit: Prettier format check + test gates

STAGED=$(git diff --cached --name-only --diff-filter=ACM)

if [ -z "$STAGED" ]; then
  exit 0
fi

# Run Prettier format check on staged source files (hard gate)
PRETTIER_FILES=$(echo "$STAGED" | grep -E '\.(ts|tsx|js|jsx|json|css|md|yml|yaml)$' || true)
if [ -n "$PRETTIER_FILES" ]; then
  echo "specflow: checking Prettier formatting..."
  echo "$PRETTIER_FILES" | xargs npx prettier --check 2>&1
  if [ $? -ne 0 ]; then
    echo "specflow: formatting check failed — run 'npm run format' to fix, then re-stage"
    exit 1
  fi
fi

# Run contract tests if source files changed (hard gate)
SOURCE_CHANGED=$(echo "$STAGED" | grep -cE "^(src|packages|app|lib)/" || true)
if [ "$SOURCE_CHANGED" -gt 0 ]; then
  echo "specflow: running contract tests..."
  if npm run --silent | grep -q "test:contracts"; then
    npx jest --config jest.config.cjs --bail 2>&1
    if [ $? -ne 0 ]; then
      echo "specflow: contract tests failed — commit blocked"
      exit 1
    fi
  fi
fi

echo "specflow: pre-commit checks complete"
```

Make it executable:

```sh
chmod +x .husky/pre-commit
```

**Validation**: stage a file with bad formatting (e.g., extra whitespace) and try to commit. Should block with a clear message.

## Commit-msg hook (Tier 4)

Path: `.husky/commit-msg`

**Why this matters**: enforces conventional commit messages (`feat:`, `fix:`, `docs:`, etc.) so your git history is greppable and changesets can automate version bumps.

```sh
#!/bin/sh
npx --no -- commitlint --edit "$1"
```

Make it executable:

```sh
chmod +x .husky/commit-msg
```

Also create `commitlint.config.js` at the repo root (see [`03-package-configs.md`](03-package-configs.md) → "commitlint" section).

**Validation**: try to commit with a message like "fix stuff". Should block with an explanation of the expected format.

## Post-commit hook (Tier 4, optional)

Path: `.husky/post-commit`

**Why this matters**: informational only. If your commit references a GitHub issue number and you have a dev server running, this runs the Playwright journey tests tied to that issue. Does NOT block anything.

```sh
#!/bin/sh

# Specflow post-commit: map issue refs to journey tests (informational only)

COMMIT_MSG=$(git log -1 --pretty=%B)

# Extract issue references (#NNN)
ISSUES=$(echo "$COMMIT_MSG" | grep -oE '#[0-9]+' | sort -u)

if [ -z "$ISSUES" ]; then
  exit 0
fi

echo "specflow: issue refs detected: $ISSUES"

# Check if dev server is running for journey tests
if curl -s --max-time 2 "${PLAYWRIGHT_BASE_URL:-http://localhost:5173}" > /dev/null 2>&1; then
  echo "specflow: dev server detected — running journey tests..."
  npx playwright test --reporter=list 2>&1 || true
  echo "specflow: journey test run complete (informational)"
else
  echo "specflow: dev server not running — skipping journey tests"
  echo "specflow: start dev server and run 'npm run test:e2e' manually"
fi
```

Make it executable:

```sh
chmod +x .husky/post-commit
```

**Note**: this is OPTIONAL. If you're not using Playwright or don't have a dev server convention, skip this hook entirely. The main value is fast feedback for developers who have a dev server always running.

## Pre-push hook (TIER 1 — branch freshness check)

Path: `.husky/pre-push`

**Why this matters (THE BIG ONE)**: this is the hook that closes the gap the 2026-04-08 session surfaced. Without it, a developer can work on a branch that's 40 commits behind main, commit (all checks pass), push (no check), and open a PR that CI accepts — then spend hours discovering the stale-base contamination at review time. With it, the push is blocked at the cheapest point.

```sh
#!/bin/sh
# Specflow pre-push: branch freshness check
#
# Prevents pushes from stale branch bases. Blocks if the branch is more than
# 5 commits behind origin/main.
#
# Self-disables when:
# - origin is unreachable (offline work)
# - origin/main does not exist
# - merge-base cannot be computed
#
# Threshold: 5 commits behind is tolerated to cover release/CI chore commits
# in active repos. Tighter thresholds produce false positives.

set -e

# Try to fetch origin/main quietly. If origin is unreachable, skip silently.
if ! git fetch origin main --quiet 2>/dev/null; then
  exit 0
fi

# Resolve merge-base and origin/main. If either fails, skip silently.
MB=$(git merge-base HEAD origin/main 2>/dev/null) || exit 0
OM=$(git rev-parse origin/main 2>/dev/null) || exit 0

# If already current, pass.
if [ "$MB" = "$OM" ]; then
  exit 0
fi

# Count how many commits main has that this branch doesn't.
BEHIND=$(git rev-list --count HEAD..origin/main 2>/dev/null || echo 0)

# Allow up to 5 commits of drift (covers release/CI chore commits in active repos).
if [ "$BEHIND" -le 5 ]; then
  exit 0
fi

# Stale. Block the push with an informative message.
echo "" >&2
echo "╔═══════════════════════════════════════════════════════════╗" >&2
echo "║  PRE-PUSH TOPOLOGY CHECK — STALE BRANCH BASE             ║" >&2
echo "╚═══════════════════════════════════════════════════════════╝" >&2
echo "" >&2
echo "  Your branch is $BEHIND commits behind origin/main." >&2
echo "" >&2
echo "    merge-base:  $MB" >&2
echo "    origin/main: $OM" >&2
echo "" >&2
echo "  Pushing now would produce a PR diff contaminated with" >&2
echo "  already-merged changes from main." >&2
echo "" >&2
echo "  Rebase onto current main OR create a fresh branch from main" >&2
echo "  before pushing:" >&2
echo "" >&2
echo "    git fetch origin" >&2
echo "    git rebase origin/main" >&2
echo "" >&2
echo "  (Override with --no-verify if you know what you're doing" >&2
echo "   and are confident the stale-base commits don't affect" >&2
echo "   your slice.)" >&2
echo "" >&2
exit 1
```

Make it executable:

```sh
chmod +x .husky/pre-push
```

**Validation**: simulate a stale branch and confirm the hook blocks.

```sh
# Option 1: simulate by resetting to an older commit
git checkout -b test-stale-branch
git reset --hard HEAD~20  # (assumes your branch has 20+ commits; adjust as needed)
git push origin test-stale-branch
# Expected: hook blocks with the "STALE BRANCH BASE" message

# Cleanup
git checkout main
git branch -D test-stale-branch
```

**Self-disabling behavior**: if `git fetch origin main` fails (offline), the hook exits 0 silently. This avoids blocking developers who are working on a plane. When they reconnect, the hook re-activates.

## Why the pre-push hook is Tier 1 and the others are Tier 4

The pre-commit, commit-msg, and post-commit hooks catch **developer hygiene problems**. Bad formatting, bad commit messages, un-run journey tests. These are real but recoverable — a rejected commit is a 30-second inconvenience.

The pre-push hook catches a **structural problem**: stale branches produce PRs with 20+ files of already-merged noise that contaminate the review signal and waste hours of decision time. One catch saves 4+ hours of rework. The cost is near-zero (one file, ~50 lines of shell).

This is why the pre-push hook ships in Tier 1 even though the others are Tier 4 hygiene. Same technology (husky), radically different value per unit of effort.

## Source attribution

These hooks are adapted from `claims-monorepo/.husky/`:

- `pre-commit` — identical to the claims-monorepo version minus the specflow contract scan (that's optional — add if you're using `@colmbyrne/specflow`)
- `commit-msg` — identical
- `post-commit` — identical
- `pre-push` — **does NOT yet exist in `claims-monorepo`**. This hook is the implementation of the gap identified in the 2026-04-08 session and is drafted in `claims-monorepo/specs/upstream-handoff-2026-04-09.md` Item #1 as a proposal for multicheck v0.5.0+.

If you install the multicheck toolchain via `npx @colmbyrne/specflow init .` (Phase 7), the specflow installer will manage these hooks for you including the pre-push. In that case, skip copying the files manually and let the installer do it.
