# ◈ CONTRIBUTING ◈

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║                       ⟐ JOIN THE COLLECTIVE ⟐                                ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## ⬡ THE PRIME DIRECTIVE ⬡

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│   We welcome all contributions that align with SoundChain's mission:         │
│                                                                              │
│            ◈ EMPOWER ARTISTS                                                 │
│            ◈ REWARD LISTENERS                                                │
│            ◈ DECENTRALIZE MUSIC                                              │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## ◉ CONTRIBUTION TYPES ◉

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║  TYPE           ║  DESCRIPTION                        ║  DIFFICULTY          ║
╠═══════════════════════════════════════════════════════════════════════════════╣
║  🐛 Bug Fix     ║  Fix broken functionality           ║  ◈ Low-Medium        ║
║  ✨ Feature     ║  Add new capabilities               ║  ◈◈ Medium-High      ║
║  📝 Docs        ║  Improve documentation              ║  ◈ Low               ║
║  🎨 UI/UX       ║  Design improvements                ║  ◈◈ Medium           ║
║  ⚡ Performance ║  Optimize speed/efficiency          ║  ◈◈◈ High            ║
║  🔒 Security    ║  Fix vulnerabilities                ║  ◈◈◈ Critical        ║
╚═══════════════════════════════════════════════════════════════════════════════╝
```

---

## ⟁ WORKFLOW ⟁

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│   1. FORK ──► 2. BRANCH ──► 3. CODE ──► 4. TEST ──► 5. PR ──► 6. REVIEW     │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

### Step 1: Fork & Clone

```bash
# Fork on GitHub, then:
git clone https://github.com/YOUR-USERNAME/soundchain-public.git
cd soundchain-public
git remote add upstream https://github.com/soundchainio/soundchain-public.git
```

### Step 2: Create Branch

```bash
# Branch naming convention:
git checkout -b feat/your-feature-name    # New feature
git checkout -b fix/bug-description       # Bug fix
git checkout -b docs/what-you-documented  # Documentation
git checkout -b refactor/what-changed     # Refactoring
```

### Step 3: Code

```
┌─────────────────────────────────────────────────────────────────┐
│  ◈ CODING GUIDELINES                                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  • Use TypeScript (strict mode)                                 │
│  • Follow existing code patterns                                │
│  • Keep functions small and focused                             │
│  • Add comments only where logic isn't self-evident             │
│  • Don't over-engineer — solve the problem at hand              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Step 4: Test

```bash
cd web && yarn typecheck    # TypeScript validation
cd api && yarn test         # Unit tests
yarn test:e2e               # E2E tests (if applicable)
```

### Step 5: Commit

```bash
# Commit message format:
git commit -m "feat: add dark mode toggle"
git commit -m "fix: resolve wallet connection timeout"
git commit -m "docs: update API reference"
git commit -m "refactor: simplify auth flow"
```

```
╔═════════════════════════════════════════════════════════════════╗
║  PREFIX    ║  USE FOR                                           ║
╠═════════════════════════════════════════════════════════════════╣
║  feat:     ║  New feature                                       ║
║  fix:      ║  Bug fix                                           ║
║  docs:     ║  Documentation only                                ║
║  refactor: ║  Code restructuring (no behavior change)           ║
║  test:     ║  Adding/updating tests                             ║
║  chore:    ║  Maintenance tasks                                 ║
╚═════════════════════════════════════════════════════════════════╝
```

### Step 6: Submit PR

```bash
git push origin your-branch-name
```

Then open a Pull Request on GitHub with:

```
## Summary
[1-3 bullet points describing changes]

## Test Plan
- [ ] Tested locally
- [ ] TypeScript compiles
- [ ] No console errors
- [ ] [Specific test steps...]

## Screenshots (if UI change)
[Before/after screenshots]
```

---

## ⧫ CODE REVIEW CRITERIA ⧫

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│  PRs are reviewed for:                                                       │
│                                                                              │
│    ✓ Does it solve the stated problem?                                       │
│    ✓ Is the code readable and maintainable?                                  │
│    ✓ Are there any security concerns?                                        │
│    ✓ Does it follow existing patterns?                                       │
│    ✓ Are tests included (for features/fixes)?                                │
│    ✓ Does TypeScript compile without errors?                                 │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## ◈ PROTECTED FILES ◈

> ⚠️ **CAUTION:** These files are critical and require extra review:

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║  FILE                                  ║  REASON                              ║
╠═══════════════════════════════════════════════════════════════════════════════╣
║  web/src/hooks/useMagicContext.tsx     ║  OAuth flow — breaks login easily    ║
║  web/src/hooks/useMe.ts                ║  Global user hook — coupled tightly  ║
║  api/src/services/SCidService.ts       ║  Streaming rewards — money involved  ║
║  web/src/pages/login.tsx               ║  Auth entry point — fragile          ║
╚═══════════════════════════════════════════════════════════════════════════════╝
```

---

## ⬡ GETTING HELP ⬡

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  ◈ Discord ────── discord.com/invite/5yZG6BTTHV                │
│  ◈ Twitter ────── @soundchain_io                               │
│  ◈ Issues ─────── github.com/soundchainio/soundchain-public    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║                     ◈ EVERY LINE OF CODE MATTERS ◈                           ║
║                                                                              ║
║                           WAGMI                                              ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```
