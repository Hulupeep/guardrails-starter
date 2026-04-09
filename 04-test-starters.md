# Test Starters

Ready-to-copy starter tests for the two test categories that matter most: contract tests (Tier 3, architectural boundary protection) and Playwright smoke tests (Tier 1, product truth).

## Contract test starter

Path: `tests/contracts/no-circular-deps.test.ts`

**Why this matters (Tier 3)**: contract tests protect architectural invariants. This starter checks that your package dependency graph has no cycles — a common hidden failure mode in monorepos that can cause runtime crashes only in production.

```typescript
import { globSync } from 'glob'
import { readFileSync } from 'fs'
import { dirname, join, relative, resolve } from 'path'

describe('Architectural contract: no circular imports', () => {
  it('should not have circular import cycles in src/', () => {
    const tsFiles = globSync('src/**/*.{ts,tsx}', {
      ignore: ['**/node_modules/**', '**/dist/**', '**/*.test.ts', '**/*.spec.ts'],
    })

    // Build an adjacency list: file → files it imports
    const graph = new Map<string, Set<string>>()

    for (const file of tsFiles) {
      const absPath = resolve(file)
      const content = readFileSync(absPath, 'utf-8')
      const importRegex = /^import\s+(?:type\s+)?(?:[^'"]*?from\s+)?['"]([^'"]+)['"]/gm

      const imports = new Set<string>()
      let match
      while ((match = importRegex.exec(content)) !== null) {
        const importPath = match[1]
        // Only follow relative imports (skip node_modules and aliases)
        if (importPath.startsWith('.')) {
          const resolved = resolve(dirname(absPath), importPath)
          // Try adding .ts and .tsx extensions
          const candidates = [
            resolved + '.ts',
            resolved + '.tsx',
            join(resolved, 'index.ts'),
            join(resolved, 'index.tsx'),
          ]
          for (const candidate of candidates) {
            if (tsFiles.some((f) => resolve(f) === candidate)) {
              imports.add(candidate)
              break
            }
          }
        }
      }
      graph.set(absPath, imports)
    }

    // DFS to detect cycles
    const cycles: string[][] = []
    const visited = new Set<string>()
    const stack = new Set<string>()
    const path: string[] = []

    const dfs = (node: string): void => {
      if (stack.has(node)) {
        // Cycle found — extract the cycle from the path
        const cycleStart = path.indexOf(node)
        cycles.push(path.slice(cycleStart).map((p) => relative(process.cwd(), p)))
        return
      }
      if (visited.has(node)) return

      visited.add(node)
      stack.add(node)
      path.push(node)

      const neighbors = graph.get(node) || new Set()
      for (const neighbor of neighbors) {
        dfs(neighbor)
      }

      stack.delete(node)
      path.pop()
    }

    for (const node of graph.keys()) {
      dfs(node)
    }

    if (cycles.length > 0) {
      const report = cycles.map((c) => c.join(' → ')).join('\n  ')
      throw new Error(`Found ${cycles.length} circular dependency cycle(s):\n  ${report}`)
    }
  })
})
```

**Validation**: run `npx jest tests/contracts/no-circular-deps.test.ts`. Should pass on a clean repo. To verify it catches real cycles, temporarily create two files that import each other and re-run — should fail with the cycle path.

## Additional contract test ideas

Use the pattern above as a template for other invariants. Examples:

### No console.log in production code

```typescript
import { globSync } from 'glob'
import { readFileSync } from 'fs'

describe('Architectural contract: no console.log in production code', () => {
  it('should not use console.log in src/ (use structured logger instead)', () => {
    const tsFiles = globSync('src/**/*.{ts,tsx}', {
      ignore: ['**/node_modules/**', '**/dist/**', '**/*.test.ts', '**/*.spec.ts'],
    })

    const violations: string[] = []
    for (const file of tsFiles) {
      const content = readFileSync(file, 'utf-8')
      const lines = content.split('\n')
      lines.forEach((line, idx) => {
        if (/console\.log\s*\(/.test(line) && !line.trim().startsWith('//')) {
          violations.push(`${file}:${idx + 1}`)
        }
      })
    }

    if (violations.length > 0) {
      throw new Error(
        `Found ${violations.length} console.log calls in src/. Use structured logger instead:\n  ` +
          violations.join('\n  '),
      )
    }
  })
})
```

### No hardcoded secrets

```typescript
import { globSync } from 'glob'
import { readFileSync } from 'fs'

describe('Architectural contract: no hardcoded secrets', () => {
  it('should not have hardcoded API keys, tokens, or passwords in src/', () => {
    const tsFiles = globSync('src/**/*.{ts,tsx}', {
      ignore: ['**/node_modules/**', '**/dist/**', '**/*.test.ts', '**/*.spec.ts'],
    })

    const patterns = [
      /['"](sk_live_|sk_test_)[a-zA-Z0-9]{20,}['"]/,  // Stripe secret keys
      /['"](pk_live_)[a-zA-Z0-9]{20,}['"]/,            // Stripe live publishable
      /['"]AKIA[0-9A-Z]{16}['"]/,                       // AWS access key
      /['"]gh[ps]_[a-zA-Z0-9]{36,}['"]/,                // GitHub PAT
      /api[_-]?key\s*[:=]\s*['"][a-zA-Z0-9]{20,}['"]/i, // generic api key literal
      /password\s*[:=]\s*['"][^'"]{5,}['"]/i,           // hardcoded password
    ]

    const violations: string[] = []
    for (const file of tsFiles) {
      const content = readFileSync(file, 'utf-8')
      for (const pattern of patterns) {
        if (pattern.test(content)) {
          violations.push(`${file} (pattern: ${pattern})`)
        }
      }
    }

    if (violations.length > 0) {
      throw new Error(`Found potential hardcoded secrets:\n  ` + violations.join('\n  '))
    }
  })
})
```

### Every route has input validation (Zod example)

```typescript
import { globSync } from 'glob'
import { readFileSync } from 'fs'

describe('Architectural contract: all routes have input validation', () => {
  it('should have Zod schema imports in every routes file', () => {
    const routeFiles = globSync('src/routes/**/*.routes.ts', {
      ignore: ['**/node_modules/**', '**/dist/**'],
    })

    const violations: string[] = []
    for (const file of routeFiles) {
      const content = readFileSync(file, 'utf-8')
      const hasZodImport = /from\s+['"]zod['"]|from\s+['"]@claims\/.*schemas?['"]/.test(content)
      const hasSafeParse = /safeParse\(/.test(content)
      if (!hasZodImport || !hasSafeParse) {
        violations.push(`${file} — missing Zod import or .safeParse() call`)
      }
    }

    if (violations.length > 0) {
      throw new Error(
        `Found routes without input validation:\n  ` + violations.join('\n  '),
      )
    }
  })
})
```

**Guidance**: start with 3–5 contract tests, not 30. Each test protects one invariant. Over-specifying freezes architecture and makes refactoring expensive. Add more tests when specific bugs motivate them, not preemptively.

## Playwright smoke test starter

Path: `tests/e2e/journey_smoke_critical.spec.ts`

**Why this matters (Tier 1)**: ONE end-to-end test covering the revenue-critical user path. Runs in CI against the preview deploy on every PR. If it fails, the PR is blocked from merging.

This is a TEMPLATE. You MUST adapt it to your actual product. The revenue-critical path is the one user flow that, if broken, costs you money or hurts user trust.

```typescript
import { test, expect } from '@playwright/test'

/**
 * CRITICAL SMOKE JOURNEY
 *
 * This is the ONE journey that must pass in CI on every PR. It exercises
 * the revenue-critical user path end-to-end against the preview deploy.
 *
 * If this test is flaky, fix the test OR fix the product. Do NOT add retries.
 * Flaky smoke tests train everyone to ignore CI failures, which destroys the
 * entire trust-reduction system.
 *
 * ADAPT THIS FILE TO YOUR ACTUAL PRODUCT:
 * - Replace the placeholder assertions with the real user path
 * - Use stable selectors (data-testid attributes, not CSS classes)
 * - Keep the test under 60 seconds total runtime
 * - Test the HAPPY PATH only — error cases belong in targeted tests
 */

test.describe('CRITICAL: revenue-protective smoke journey', () => {
  test('the primary user path works end-to-end', async ({ page }) => {
    // 1. Navigate to the app
    await page.goto('/')
    await expect(page).toHaveTitle(/your app name/i)

    // 2. STEP ONE of the critical path
    // Example: user signs up or logs in
    // await page.getByTestId('signup-button').click()
    // await page.getByTestId('email-input').fill('test@example.com')
    // await page.getByTestId('password-input').fill('test-password-123')
    // await page.getByTestId('submit-signup').click()
    // await expect(page.getByTestId('dashboard-welcome')).toBeVisible()

    // 3. STEP TWO of the critical path
    // Example: user creates the core resource your product revolves around
    // await page.getByTestId('create-resource-button').click()
    // await page.getByTestId('resource-name').fill('Smoke Test Resource')
    // await page.getByTestId('save-resource').click()
    // await expect(page.getByTestId('resource-detail-heading')).toHaveText(/smoke test resource/i)

    // 4. STEP THREE of the critical path
    // Example: user completes the revenue action
    // await page.getByTestId('take-revenue-action').click()
    // await expect(page.getByTestId('success-confirmation')).toBeVisible()

    // 5. Verify persistence (the thing that ties it all together)
    // Reload the page and confirm the state persisted
    // await page.reload()
    // await expect(page.getByTestId('resource-detail-heading')).toHaveText(/smoke test resource/i)

    // TODO: REPLACE THIS PLACEHOLDER WITH YOUR ACTUAL JOURNEY
    // Until you do, this test will always pass trivially and provide no protection.
    console.warn('⚠️  journey_smoke_critical.spec.ts is still a PLACEHOLDER. Adapt it to your product before shipping.')
  })
})
```

**Validation**: run it locally 5 times in a row. All 5 must pass. If ANY run flakes, do not add it to CI.

```sh
for i in 1 2 3 4 5; do
  echo "Run $i:"
  npx playwright test tests/e2e/journey_smoke_critical.spec.ts
  if [ $? -ne 0 ]; then
    echo "FLAKY — fix before shipping to CI"
    exit 1
  fi
done
echo "All 5 runs passed — safe to add to CI"
```

## Playwright config

Path: `playwright.config.ts` at the repo root.

```typescript
import { defineConfig, devices } from '@playwright/test'

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: false,  // Smoke tests run sequentially to avoid racing
  forbidOnly: !!process.env.CI,  // No .only() in CI
  retries: process.env.CI ? 0 : 0,  // NO RETRIES — flakes must be fixed, not papered over
  workers: 1,  // One worker for smoke tests (deterministic order)
  reporter: process.env.CI ? [['list'], ['github']] : 'list',
  use: {
    baseURL: process.env.PLAYWRIGHT_BASE_URL || 'http://localhost:3000',
    trace: 'retain-on-failure',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
  ],
})
```

**Why `retries: 0`**: flaky tests must be fixed or removed. Adding retries hides flakes, which trains developers to ignore failures, which destroys the trust-reduction system. This is non-negotiable for a smoke journey.

**Why `workers: 1` and `fullyParallel: false`**: smoke tests are few and should run in deterministic order. Parallel execution adds race conditions and debugging complexity for no benefit at this scale.

## Installing the dependencies

```sh
npm install --save-dev @playwright/test glob @types/glob
npx playwright install --with-deps chromium
```

**Only install chromium** (not all browsers) to keep CI runtime minimal. If you need cross-browser smoke testing later, you can add Firefox and WebKit, but one browser is sufficient for a revenue-protective smoke journey.

## Running the tests

- **All tests**: `npm test`
- **Contract tests only**: `npm run test:contracts`
- **E2E all journeys**: `npm run test:e2e`
- **Smoke test only**: `npm run test:smoke`

Add the scripts to `package.json` per [`03-package-configs.md`](03-package-configs.md).

## Source attribution

The contract test starter is adapted from the patterns in `claims-monorepo/tests/contracts/`:

- `circular-dependencies.test.ts` — the claims-monorepo version is more sophisticated but the same idea
- `structured-logging.test.ts` — covers the "no console.log" pattern
- `security_defaults.test.ts` — covers the secrets scanning pattern

The Playwright smoke starter is NOT adapted from claims-monorepo because claims-monorepo does not currently run Playwright in CI. This kit adds it as a Tier 1 gap close.
