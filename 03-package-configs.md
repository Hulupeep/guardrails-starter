# Package Configuration Files

Ready-to-copy contents for `package.json` scripts, `turbo.json`, `commitlint.config.js`, `.prettierrc.json`, and `jest.config.cjs`.

## package.json scripts

Add these to the `"scripts"` section of your `package.json`. Merge with your existing scripts rather than replacing wholesale.

```json
{
  "scripts": {
    "prepare": "husky || true",
    "dev": "your-dev-command",
    "build": "your-build-command",
    "test": "jest --config jest.config.cjs",
    "test:contracts": "jest --config jest.config.cjs --selectProjects contracts",
    "test:e2e": "playwright test",
    "test:smoke": "playwright test tests/e2e/journey_smoke_critical.spec.ts",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "commitlint": "commitlint --edit"
  }
}
```

**Notes**:
- Replace `"your-dev-command"` and `"your-build-command"` with your framework's actual commands (e.g., `"next dev"`, `"vite build"`, `"tsc && node dist/index.js"`)
- If you're using Turbo (Phase 8), replace `test`, `build`, `lint`, `dev` with the Turbo-routed versions (see Turbo section below)
- Don't add `eslint` as a dependency unless you plan to use it — Prettier alone is usually enough for formatting and ESLint adds configuration complexity

## Turbo config (only if monorepo)

Path: `turbo.json` at the repo root.

**Skip this file entirely if you don't have a monorepo.** For a repo with 1–2 packages, Turbo is overkill and adds magic without benefit.

```json
{
  "$schema": "https://turbo.build/schema.json",
  "globalDependencies": ["**/.env.*local"],
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", ".next/**", "build/**"]
    },
    "test": {
      "dependsOn": ["build"],
      "cache": false
    },
    "lint": {
      "dependsOn": ["^build"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    }
  }
}
```

**If you add Turbo**, update `package.json` scripts to route through Turbo:

```json
{
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "test": "turbo run test",
    "lint": "turbo run lint"
  }
}
```

**Validation**: `npx turbo run build` should build all packages in dependency order. If you have fewer than 3 packages, you don't need Turbo — revert the install.

## commitlint.config.js

Path: `commitlint.config.js` at the repo root.

```javascript
module.exports = {
  extends: ['@commitlint/config-conventional'],
  rules: {
    // Allow longer body lines for structured PR-linked commits
    'body-max-line-length': [2, 'always', 200],
    // Require scope for certain types (enforce thinking about impact)
    'scope-empty': [0, 'never'],
    // Allowed commit types
    'type-enum': [
      2,
      'always',
      [
        'feat',     // new feature
        'fix',      // bug fix
        'docs',     // documentation only
        'style',    // formatting, whitespace (no code change)
        'refactor', // code change that neither fixes nor adds a feature
        'perf',     // performance improvement
        'test',     // adding or fixing tests
        'chore',    // tooling, deps, build infra (no code change)
        'ci',       // CI/CD config changes
        'revert',   // reverting a previous commit
      ],
    ],
  },
};
```

**Example valid commits**:
- `feat: add user profile page`
- `fix: handle null case in auth middleware`
- `chore(deps): bump express from 4.18 to 4.19`
- `feat(billing): add Stripe webhook handler (#123)`

**Example invalid commits** (will be rejected):
- `fix stuff` — missing type
- `updated things` — missing type
- `FEAT: broken case` — type must be lowercase

## .prettierrc.json

Path: `.prettierrc.json` at the repo root.

```json
{
  "semi": false,
  "singleQuote": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```

**Opinionated defaults** (feel free to adjust):
- `"semi": false` — no semicolons (style preference; set to `true` if you prefer them)
- `"singleQuote": true` — single quotes for strings
- `"trailingComma": "all"` — trailing commas everywhere (makes diffs cleaner)
- `"printWidth": 100` — line length before wrapping (100 is a modern default)
- `"endOfLine": "lf"` — Unix line endings (cross-platform safe)

**Validation**: run `npx prettier --check .` across your repo after adding this file. It should report formatting issues on any existing files that don't match. Run `npx prettier --write .` to fix them.

## jest.config.cjs

Path: `jest.config.cjs` at the repo root.

**Why `.cjs`**: Jest has historically had ESM interop issues. Using CommonJS config avoids several classes of "Jest can't find your modules" errors.

```javascript
/** @type {import('jest').Config} */
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  rootDir: '.',
  roots: ['<rootDir>/tests', '<rootDir>/src'],
  testMatch: [
    '**/*.test.ts',
    '**/*.test.tsx',
    '**/*.spec.ts',
  ],
  // Separate projects so you can run contract tests in isolation
  projects: [
    {
      displayName: 'contracts',
      testMatch: ['<rootDir>/tests/contracts/**/*.test.ts'],
      testEnvironment: 'node',
      preset: 'ts-jest',
    },
    {
      displayName: 'unit',
      testMatch: ['<rootDir>/src/**/*.test.ts', '<rootDir>/tests/unit/**/*.test.ts'],
      testEnvironment: 'node',
      preset: 'ts-jest',
    },
  ],
  coverageReporters: ['text', 'lcov'],
  verbose: false,
  bail: 0,
};
```

**Notes**:
- The `projects` section lets you run just contract tests via `npm run test:contracts` and unit tests via `npm test`
- Adjust `rootDir` and `roots` if your project structure differs
- If you're not using TypeScript, remove `preset: 'ts-jest'` and the ts-jest dependency

**Required dependencies** for this config:

```sh
npm install --save-dev jest @types/jest ts-jest typescript
```

## package.json dev dependencies summary

After Phases 1–3 of the setup, your `devDependencies` should include:

```json
{
  "devDependencies": {
    "@commitlint/cli": "^19.0.0",
    "@commitlint/config-conventional": "^19.0.0",
    "@types/jest": "^29.0.0",
    "husky": "^9.0.0",
    "jest": "^29.0.0",
    "prettier": "^3.0.0",
    "ts-jest": "^29.0.0",
    "typescript": "^5.0.0"
  }
}
```

After Phase 5 (Playwright smoke test):

```json
{
  "devDependencies": {
    "@playwright/test": "^1.40.0"
  }
}
```

After Phase 8 (Turbo, only if monorepo):

```json
{
  "devDependencies": {
    "turbo": "^2.0.0"
  }
}
```

Use the latest minor versions available at install time — pinning exact versions is overly strict for dev dependencies.

## Order of operations

Install dependencies in this order to minimize "cannot find module" errors during the setup:

```sh
# 1. Core testing and formatting
npm install --save-dev jest @types/jest ts-jest typescript prettier

# 2. Husky and commitlint
npm install --save-dev husky @commitlint/cli @commitlint/config-conventional
npx husky init

# 3. (Only if monorepo) Turbo
npm install --save-dev turbo

# 4. (Only for Phase 5) Playwright
npm install --save-dev @playwright/test
npx playwright install --with-deps chromium
```

After all installs, run `npx prettier --check .` to sanity-check the formatter works against your codebase. Any formatting violations should be fixed via `npx prettier --write .` before you enable the pre-commit hook, otherwise every future commit will stumble over pre-existing formatting debt.

## Source attribution

These configs are adapted from `claims-monorepo`:

- `package.json` scripts — same shape, simplified for non-monorepo use
- `turbo.json` — identical structure, identical schema
- `commitlint.config.js` — not present in claims-monorepo (they use default config); this kit adds an explicit config with type-enum allowlist
- `.prettierrc.json` — not present at claims-monorepo root as a separate file (they use package.json config); this kit provides an explicit file for clarity
- `jest.config.cjs` — same structure as claims-monorepo's, simplified for non-monorepo projects
