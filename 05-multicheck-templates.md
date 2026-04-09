# Multicheck Protocol Templates

Ready-to-copy templates for the `specs/` directory. **Only install these if AI is writing code in your repo.** For human-only codebases, this phase is overhead without benefit — skip it entirely.

## What the multicheck protocol is

The multicheck protocol is a structured builder/reviewer pattern specifically for AI-containment. Its premise: AI's biggest failure mode is **premature closure** — producing code that looks coherent while hiding cross-layer inconsistencies. Forcing intent to be written down in a shared ledger (`specs/agentchat.md`) and independently verified by a second agent or human (`specs/pr.md`) catches this failure mode before merge.

**Without the protocol**: AI writes code → opens PR → CI passes → human skims diff → merge. The AI's self-assessment is the only signal.

**With the protocol**: AI posts a pre-flight answering 6 questions → reviewer agent verifies each answer independently → AI writes code → AI posts "ready for review" packet → reviewer runs a 12-section pr.md audit → reviewer posts accept/reject verdict → merge only after verdict. The review is adversarial and evidence-based.

The protocol adds ~10–20 minutes per slice of overhead. It is worth it if AI is writing substantive code. It is NOT worth it if a human is writing all the code — human developers should not be subjected to the pre-flight questionnaire.

**Source**: `/home/xanacan/projects/code/multicheck/` (BUILDER.md, REVIEWER.md, templates/). Current version as of this kit: v0.5.1.

## Installation

```sh
# Install the multicheck toolchain (includes husky hooks, contract scanner, pre-push freshness check)
npx @colmbyrne/specflow init .

# Update to latest version
npx @colmbyrne/specflow update .

# Verify all hooks wired
npx @colmbyrne/specflow verify
```

The `init` command creates `.claude/hooks/`, `.husky/`, and registers the hooks in `.claude/settings.json`. After running it, the pre-push freshness check (Phase 2 Tier 1) is automatically installed.

**If `init` fails**: the command assumes a Node.js repo with a `package.json`. For other stacks, copy the hook files manually from `/home/xanacan/projects/code/multicheck/hooks/` (or the published npm package contents).

## specs/pr.md template

Path: `specs/pr.md`

**Why this matters**: this is the 12-section review gate. The reviewer runs through it as a checklist before accepting any PR. Each section has a "break condition" that fails the gate if violated. The sections evolved from real session incidents; each one represents a failure mode that was caught and encoded.

```markdown
Review these branches / commits in order:
(You need to fill in these prior)
-

Also review them against the architecture docs in:
docs/

Your task is to audit for slice quality, architectural conformity, domain correctness, and noise.

Do not summarize. Return PASS/FAIL with explicit violations.

---

🚨 0. BREAK CONDITION (MANDATORY)

If ANY of the following occur:
- Contract noise detected
- Domain logic incorrectly placed
- Architecture boundary violation
- Database structural error (new table that should not exist)

THEN:
- Immediately mark branch as FAIL
- STOP analysis for that branch
- Do NOT continue evaluating remaining sections for that branch

---

🚨 0.5 TOPOLOGY & FRESHNESS (MANDATORY — HARD FAIL)

Run these commands and record output verbatim:

```
git fetch origin
git merge-base HEAD origin/main
git rev-parse origin/main
git log HEAD..origin/main --oneline
git diff --name-only origin/main...HEAD
```

FAIL conditions:
- Merge-base is not current origin/main HEAD (or very close — release/CI drift is OK, functional drift is not)
- Three-dot diff contains files NOT in the declared scope
- Three-dot diff is missing files the builder claimed to have committed

---

1. SLICE PURITY

- Does this PR contain unrelated edits?
- Does it mix concerns (UI + infra + domain + schema)?
- Is every file in the diff declared in the scope document?

---

2. DOMAIN PLACEMENT (CRITICAL)

For every function/class introduced:
- Should this belong in the Domain layer?
- If YES and it is not → FAIL
- If NO but it is in Domain → FAIL

---

3. SHARED FUNCTIONS / DRY

- Duplicated functions across files?
- Repeated transformations instead of abstracted?

---

4. SIMPLICITY (ANTI-COMPLEXITY CHECK)

- Any implementation more complex than required?
- Unnecessary abstractions / premature generalization?

---

5. CONTRACT NOISE (HARD FAIL)

- Are any contract docs included that aren't enforcement?
- If yes, classify as required (enforcement) or noise (documentation only)
- ANY noise → FAIL

---

6. ARCHITECTURE CONFORMITY

- Domain isolated from infra?
- Adapters used for external systems?
- No external API types leaking into domain?
- Orchestration/state logic not embedded in UI?
- Auditability preserved (events / logs)?

---

7. DDD CONFORMITY

- Clear domain language?
- Domain not anemic?
- Infra models not masquerading as domain?

---

8. DATABASE REVIEW (CRITICAL)

- List all schema changes
- For each new table: justify or FAIL
- Check duplication of entities, fragmentation, pattern violations

---

9. STATE / WORKFLOW INTEGRITY

- State transitions aligned with the state machine?
- Any hidden state outside the documented model?
- Any implicit transitions not logged?

---

10. SEQUENCING VALIDATION

- Foundation built before usage?
- Later slices compensating for missing earlier abstractions?

---

🚨 11. PROMOTION-READINESS GATE (MANDATORY — RUNS ON FINAL HEAD)

11a. Full hook gate rerun on final head
  - Run: npx jest --config jest.config.cjs --bail
  - Record: N suites / M passed / K skipped / T todo

11b. Prettier stability check
  - Run: git diff --name-only origin/main...HEAD | grep -E '\.(ts|tsx|js|jsx|json|md|yml|yaml|css)$' | xargs --no-run-if-empty npx prettier --check
  - Non-formattable files (e.g. .sql) must be explicitly disclosed under STIPULATIONS

11c. Squash preview
  - Run: git diff origin/main...HEAD > /tmp/squash-preview.diff
  - Re-run gotcha checks from sections 1, 2, 6, 8, 9 against the squashed diff
  - Look for: self-cancelling edits, half-reverted rules, orphaned imports, stale comments, claim-vs-coverage gaps

11d. Correction-round budget
  - Count correction commits since first ready-for-review
  - 1 round: normal. 2 rounds: acceptable. 3+ rounds: STOP. Require a promote-or-rebuild packet.

🚨 11e. CROSS-LAYER VALUE CONSISTENCY (MANDATORY)

When a slice introduces any new string value (enum variant, status, role, permission):
- Grep the squash preview for new single-quoted enum-shaped tokens
- For each, verify presence in EVERY layer: DB constraint, schema, TS union, Zod, switches, fixtures
- FAIL if any layer is missing the value

🚨 11f. SPECIALIST-PERSONA SWEEP (MANDATORY)

Five mandatory passes through the squash preview, one finding or "clean" line per persona:
- security: secrets, authn/authz, input validation
- performance: N+1, missing indexes, sync work in async paths
- architecture: layer violations, cross-layer consistency
- style: error handling, logging, naming, dead code
- cross-layer: enum/type/schema parity

🚨 11g. EXTERNAL ASYMMETRIC REVIEWER (RECOMMENDED)

If an external code-review swarm is available, trigger it on final head before ready-for-review.
Fold findings into stipulations under §12.

---

12. FINAL OUTPUT FORMAT

For each branch:

BRANCH: <name> @ <sha>

RESULT: PASS | FAIL | PASS-WITH-STIPULATIONS

IF FAIL:
- STOPPED_AT: <section number>
- REASON:

IF PASS or PASS-WITH-STIPULATIONS:
- TOPOLOGY: merge-base / main HEAD / three-dot file count
- NOISE:
- DOMAIN MISPLACEMENT:
- DUPLICATION:
- COMPLEXITY ISSUES:
- ARCHITECTURE NOTES:
- DATABASE NOTES:
- PROMOTION-READINESS:
  - §11a hook gate: counts
  - §11b prettier check: result
  - §11c squash preview findings
  - §11d correction-round count
  - §11e cross-layer audit
  - §11f persona sweep
  - §11g external reviewer status
- STIPULATIONS: (if any)
```

**Note**: this is a simplified version of the `claims-monorepo/specs/pr.md` which is ~400 lines. The version above is the minimum viable gate. Copy the full version from `claims-monorepo/specs/pr.md` if you want the detailed prose and reference incidents.

## specs/details.md template

Path: `specs/details.md`

**Why this matters**: session-scoped stable context. Both builder and reviewer consult it at every decision point. It holds the "Active Protocol" rules that are in force for the current session.

```markdown
# Project Details

## Repo

- URL: https://github.com/YOUR_ORG/YOUR_REPO
- Branch: main
- Working directory: `/path/to/your/repo`

## Objective

[One paragraph describing what this repo/session is building. What is the product? What is the current feature set or milestone?]

Goal framing for shared builder/reviewer understanding:
- `BIG_GOAL`: [the north star for the current milestone]
- `CURRENT_GOAL`: [the immediate slice being worked on]
- `NON_GOALS`: [explicit things NOT being done in the current slice]

Every new feature set should start with these three items stated explicitly in `specs/agentchat.md` before implementation begins.

## Tickets

- `#N` [ticket title]
  - https://github.com/YOUR_ORG/YOUR_REPO/issues/N

## Reviewer Orientation

- Builder role: implement small, reviewable slices and post exact proof in `specs/agentchat.md`
- Reviewer role: independently verify claims, challenge weak invariants, respond visibly in `specs/agentchat.md`
- Review protocol source: multicheck v0.5.1 (https://github.com/Hulupeep/multicheck)

## Active Protocol

- `specs/agentchat.md` is the canonical running chat for this in-flight session. Do not move it.
- Before each new feature set, the builder must post a goal packet in `specs/agentchat.md` with:
  - `BIG_GOAL`
  - `CURRENT_GOAL`
  - `NON_GOALS`
  - `TICKETS`
  - `DONE_SIGNAL`
- Every substantive action requires a tagged builder entry. Unlogged substantive changes are a process violation.
- New chat entries are append-only and monotonic:
  - use canonical headings `### [X-NNN] HH:MM UTC — title`
  - use heredoc append writes (never `Edit` or middle-insert)
  - each new tag number must be strictly higher than the highest existing tag of that type
- Builder entries use `[S-NNN]`; reviewer entries use `[R-NNN]`; goal packets use `[G-NNN]`.
- Current accepted protocol states: `protocol-ack`, `protocol-sync`, `self-correction`, `archive-request`, `building`, `ready-for-review`.

### Pre-flight discipline (mandatory before any code)

Before writing any code on a new story, the builder posts an `[S-NNN]` entry answering 7 questions. The reviewer verifies each answer independently before acking the pre-flight.

1. **Goal fit** — active `[G-NNN]`, quoted `CURRENT_GOAL`, one-sentence advancement claim, NON_GOAL check
2. **Branch topology** — `git fetch && git rev-parse HEAD && git rev-parse origin/main && git merge-base HEAD origin/main`, match YES/NO
3. **File targets** — list of files, `ls <path>` + `git log -1 <path>` per file, `git log --diff-filter=DR <merge-base>..origin/main -- <path>` to catch renames
4. **Scope declaration** — update `details.md` in-scope list, expected diff size, justification for anything not strictly needed
5. **Value-set parity** — new enum/status/permission values? If yes, list every layer that must represent them
6. **End-gate + risk** — exact full pre-commit hook command, baseline count on `origin/main`, predicted "2-hours-in I realize X" failure mode
7. **Reconnaissance** — trace imports, survey sibling tests, list existing factory/helper patterns, identify ESM/transform boundaries, enumerate layers for new enum values

Q2, Q3, and Q7 are hard rejects if absent, empty, or contradicted by independent check. Q7 is the grounding for Q1-Q6 — if Q7 is weak, the rest of the pre-flight is unreliable.

### Harness triage discipline

When a test fails for harness reasons (not a product bug), the builder must triage before patching:
1. Existing factory/helper that avoids the problem?
2. Sibling test mock pattern already solving this?
3. Product-code refactor needed?
4. Wrong test boundary?

Only after explicitly considering 1–4 can the builder add a test-boundary stub. The builder posts a `HARNESS TRIAGE:` block in their next `[S-NNN]` entry documenting the options considered and the choice. Reviewer verifies the options were considered with real evidence, not empty bullets. Missing triage on work with `jest.mock()` is a flag.

## Current Branch Scope

- Ticket in progress: `#N` [title]
- Branch intent: [what this slice does]
- Files currently in scope for `#N`:
  - [list each file path the builder intends to touch]
- Files explicitly out of scope for `#N`:
  - [list things the builder should NOT touch in this slice]

## Known Baseline Problems

- [Things that are broken or suboptimal at the start of the slice — documented so the builder can decide whether to address or defer]

## Reviewer First Checks

- [The specific things the reviewer should verify independently at the start of every ASK: review packet for this slice]

## Tests

- [List of test commands the reviewer should run at each gate]

## Communication Rules

- Builder posts visible updates in `specs/agentchat.md`:
  - on slice start
  - after material proof changes
  - at `ready-for-review`
  - at least every 10 minutes while active
- Reviewer posts visible verdicts in `specs/agentchat.md`:
  - when `ASK: review` appears
  - when proof is insufficient
  - when a near-miss or invariant violation is found
- Heartbeat is required, but heartbeat alone is not enough.

## Definition of Done

- [ ] [Specific acceptance criteria for the current slice]
```

**Fill in the bracketed sections** before starting any work. The template is the scaffolding; the actual content is project-specific.

## specs/agentchat.md starter

Path: `specs/agentchat.md`

Start as an empty ledger with just a header. All content is appended via heredoc writes — never edited in place.

```markdown
REVIEWER_HEARTBEAT: (auto-updated by watchdog)
# agentchat.md

This is the active builder/reviewer ledger for the current in-flight session.

Entries are append-only. Do NOT rewrite history. Do NOT middle-insert. Use heredoc append writes (`cat >> specs/agentchat.md <<'AGENTCHAT_EOF' ... AGENTCHAT_EOF`).

Each entry has the canonical heading `### [X-NNN] HH:MM UTC — title` where X is G (goal packet), S (builder), or R (reviewer).

---
```

That's it. The first real entry the builder posts will be a `[G-001]` goal packet. Subsequent entries build on that.

## Running the multicheck watchdog

The watchdog is a Python script that monitors `specs/agentchat.md` and posts heartbeat marks every ~10 minutes. It's useful for verifying the reviewer agent is alive during long sessions.

```sh
# Start the watchdog in the background
python3 scripts/agentchat_watchdog.py \
  --chat specs/agentchat.md \
  --role theboss \
  --interval 120 \
  --visible-interval 600 \
  --state-file .tmp/agentchat-watchdog-state.json \
  --reviewer-tag R-AUTO &
```

**Notes**:
- The `scripts/agentchat_watchdog.py` file ships with the multicheck npx package — find it via `npx @colmbyrne/specflow verify` which reports the source path
- `--interval 120` = check every 2 minutes
- `--visible-interval 600` = post visible heartbeat every 10 minutes
- `--role` is the reviewer's chosen handle ("theboss" in the reference session)

## When to use the full multicheck protocol vs lightweight review

| Situation | Use multicheck? |
|---|---|
| AI is writing substantive code (new features, refactors) | YES |
| AI is making tiny fixes (typos, one-line changes) | NO — overhead > value |
| Human is writing all code, no AI involvement | NO — ceremony without benefit |
| AI + human pair programming | YES, but relax the pre-flight requirements for small paired edits |
| AI is doing bulk updates (import changes, package bumps) | NO — use scripted changes + single reviewer pass |
| AI is writing security-sensitive code (auth, payments, DB migrations) | YES, and invoke the external code-review swarm as a third reviewer |

**The guiding principle**: multicheck protects against AI's premature closure failure mode. If the risk of premature closure is low (small diffs, tight scope, no cross-layer concerns), skip the ceremony. If the risk is high (greenfield code, multiple layers, architectural decisions), use the full protocol.

## Source attribution

All templates in this file are adapted from:

- `/home/xanacan/projects/code/multicheck/BUILDER.md` and `REVIEWER.md` — the canonical protocol documents
- `/home/xanacan/projects/code/multicheck/templates/` — the agent-prompt templates
- `claims-monorepo/specs/pr.md` — the working 12-section review gate (simplified in this kit)
- `claims-monorepo/specs/details.md` — the working session-scoped context (sanitized template version in this kit)
- `claims-monorepo/specs/upstream-handoff-2026-04-09.md` — the proposals folded into multicheck v0.5.0

For the full protocol documentation and latest updates, install the toolchain via `npx @colmbyrne/specflow init .` and read `BUILDER.md` / `REVIEWER.md` from the installed package.
