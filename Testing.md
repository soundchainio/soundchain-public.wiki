# ◈ TESTING ◈

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║                      ⟐ VALIDATE THE SIMULATION ⟐                             ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## ⬡ TEST COMMANDS ⬡

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│   ╔═══════════════════╦══════════════════════════════════════════════════╗  │
│   ║  COMMAND          ║  DESCRIPTION                                     ║  │
│   ╠═══════════════════╬══════════════════════════════════════════════════╣  │
│   ║  yarn test        ║  Run unit tests                                  ║  │
│   ║  yarn test:e2e    ║  Run Playwright E2E tests                        ║  │
│   ║  yarn test:dex    ║  DEX integration tests                           ║  │
│   ║  yarn typecheck   ║  TypeScript validation                           ║  │
│   ║  yarn lint        ║  ESLint checks                                   ║  │
│   ╚═══════════════════╩══════════════════════════════════════════════════╝  │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## ◉ QUICK VALIDATION ◉

Before submitting a PR, run:

```bash
# From project root
cd web && yarn typecheck && yarn lint
cd ../api && yarn typecheck && yarn lint
```

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│   ✓ TypeScript compiles                                         │
│   ✓ No lint errors                                              │
│   ✓ Ready to push                                               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## ⟁ UNIT TESTS ⟁

### Running Tests

```bash
# API unit tests
cd api
yarn test

# Run specific test file
yarn test -- --grep "SCidService"

# Watch mode (re-run on changes)
yarn test:watch
```

### Test Structure

```
api/
├── src/
│   └── services/
│       └── SCidService.ts
└── tests/
    └── services/
        └── SCidService.test.ts    ◄── Test file mirrors source
```

### Writing Tests

```typescript
// Example: api/tests/services/Example.test.ts

import { ExampleService } from '../../src/services/ExampleService'

describe('ExampleService', () => {
  describe('someMethod', () => {
    it('should return expected result', async () => {
      const service = new ExampleService()
      const result = await service.someMethod()

      expect(result).toBeDefined()
      expect(result.status).toBe('success')
    })

    it('should handle edge case', async () => {
      // Test edge cases
    })
  })
})
```

---

## ⧫ E2E TESTS ⧫

End-to-end tests use **Playwright** to simulate real user interactions.

### Setup

```bash
cd web
yarn playwright install    # Install browsers
```

### Running E2E Tests

```bash
# Run all E2E tests
yarn test:e2e

# Run with UI (debug mode)
yarn test:e2e --ui

# Run specific test file
yarn test:e2e tests/auth.spec.ts

# Run in headed mode (see browser)
yarn test:e2e --headed
```

### E2E Test Structure

```
web/
└── tests/
    ├── auth.spec.ts        ◄── Login/logout flows
    ├── player.spec.ts      ◄── Audio player tests
    ├── marketplace.spec.ts ◄── NFT buying/selling
    └── fixtures/
        └── test-data.ts    ◄── Shared test data
```

### Writing E2E Tests

```typescript
// Example: web/tests/example.spec.ts

import { test, expect } from '@playwright/test'

test.describe('Feature Name', () => {
  test('should do something', async ({ page }) => {
    await page.goto('/dex/feed')

    // Wait for element
    await expect(page.locator('[data-testid="feed"]')).toBeVisible()

    // Interact
    await page.click('[data-testid="new-post-button"]')

    // Assert
    await expect(page.locator('[data-testid="post-modal"]')).toBeVisible()
  })
})
```

---

## ◈ DEX INTEGRATION TESTS ◈

Test blockchain interactions and DEX functionality:

```bash
yarn test:dex
```

```
┌─────────────────────────────────────────────────────────────────┐
│  DEX TESTS COVER:                                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ◈ Token swaps (POL ↔ OGUN)                                    │
│  ◈ Staking operations                                          │
│  ◈ NFT minting flow                                            │
│  ◈ Marketplace transactions                                    │
│  ◈ Wallet connections                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

> **Note:** DEX tests require a configured wallet and may use testnet.

---

## ⬡ TYPE CHECKING ⬡

TypeScript validation is critical. Always run before pushing:

```bash
# Frontend
cd web
yarn typecheck

# Backend
cd api
yarn typecheck
```

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                                                                               ║
║  ⚠️  COMMON TYPE ERRORS                                                       ║
║                                                                               ║
║  • "Cannot find module" ──► Run yarn codegen                                  ║
║  • "Property does not exist" ──► Check GraphQL schema                         ║
║  • "Type X not assignable" ──► Verify interface definitions                   ║
║                                                                               ║
╚═══════════════════════════════════════════════════════════════════════════════╝
```

---

## ◉ LINTING ◉

```bash
# Check for lint errors
yarn lint

# Auto-fix where possible
yarn lint --fix
```

### ESLint Rules

```
┌─────────────────────────────────────────────────────────────────┐
│  RULE                    │  ENFORCEMENT                         │
├─────────────────────────────────────────────────────────────────┤
│  No unused variables     │  Error                               │
│  No console.log          │  Warning (remove before PR)          │
│  Prefer const            │  Error                               │
│  No any type             │  Warning                             │
│  React hooks rules       │  Error                               │
└─────────────────────────────────────────────────────────────────┘
```

---

## ⟁ CI/CD PIPELINE ⟁

When you push a PR, GitHub Actions runs:

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│   PUSH ──► INSTALL ──► TYPECHECK ──► LINT ──► TEST ──► BUILD ──► ✓ PASS    │
│                                                                              │
│   If any step fails, the PR cannot be merged.                                │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## ◈ DEBUGGING TIPS ◈

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║  ISSUE                         ║  SOLUTION                                    ║
╠═══════════════════════════════════════════════════════════════════════════════╣
║  Tests timeout                 ║  Increase timeout in test config             ║
║  E2E flaky                     ║  Add explicit waits, use data-testid         ║
║  Mock not working              ║  Check jest.mock() path is correct           ║
║  Type error in test            ║  Run yarn codegen first                      ║
║  Can't find element            ║  Use page.waitForSelector() or locator       ║
╚═══════════════════════════════════════════════════════════════════════════════╝
```

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║                    ◈ TEST BEFORE YOU PUSH ◈                                  ║
║                                                                              ║
║                   "Trust but verify" — The Matrix                            ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```
