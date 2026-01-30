# ◈ GETTING STARTED ◈

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║                     ⟐ INITIALIZE YOUR LOCAL NODE ⟐                           ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## ⬡ PREREQUISITES ⬡

```
┌─────────────────────────────────────────────────┐
│  REQUIRED DEPENDENCIES                          │
├─────────────────────────────────────────────────┤
│                                                 │
│  ◈ Node.js ─────────── v18+ (LTS recommended)  │
│  ◈ Yarn ────────────── NOT npm (critical)      │
│  ◈ MongoDB ─────────── Local or Atlas          │
│  ◈ Git ─────────────── Latest                  │
│                                                 │
└─────────────────────────────────────────────────┘
```

> ⚠️ **WARNING:** Using `npm` instead of `yarn` will corrupt your `node_modules`. Don't do it.

---

## ◉ CLONE THE SOURCE ◉

```bash
# Download the source code
git clone https://github.com/soundchainio/soundchain-public.git

# Enter the matrix
cd soundchain-public
```

---

## ⟁ API SERVER SETUP ⟁

```
┌─────────────────────────────────────────────────┐
│  STEP 1: CONFIGURE ENVIRONMENT                  │
└─────────────────────────────────────────────────┘
```

```bash
cd api
cp .env.sample .env
```

**Edit `.env` with your values:**

```env
# ══════════════════════════════════════════════════
# ◈ CORE CONFIG ◈
# ══════════════════════════════════════════════════
NODE_ENV=development
PORT=4000

# ══════════════════════════════════════════════════
# ◈ DATABASE ◈
# ══════════════════════════════════════════════════
DATABASE_URL=mongodb://localhost:27017/soundchain

# ══════════════════════════════════════════════════
# ◈ AUTH ◈
# ══════════════════════════════════════════════════
JWT_SECRET="your-256-bit-secret-key-here"
JWT_NAMESPACE=http://localhost:4000/graphql

# ══════════════════════════════════════════════════
# ◈ FRONTEND ◈
# ══════════════════════════════════════════════════
WEB_APP_URL=http://localhost:3000
```

```
┌─────────────────────────────────────────────────┐
│  STEP 2: LAUNCH API                             │
└─────────────────────────────────────────────────┘
```

```bash
yarn install
yarn dev
```

```
◈ API ONLINE ────────── http://localhost:4000/graphql
```

---

## ⟁ WEB FRONTEND SETUP ⟁

```
┌─────────────────────────────────────────────────┐
│  STEP 1: CONFIGURE ENVIRONMENT                  │
└─────────────────────────────────────────────────┘
```

```bash
cd web
cp .env.sample .env.local
```

**Edit `.env.local`:**

```env
# ══════════════════════════════════════════════════
# ◈ API CONNECTION ◈
# ══════════════════════════════════════════════════
NEXT_PUBLIC_API_URL=http://localhost:4000/graphql

# ══════════════════════════════════════════════════
# ◈ BLOCKCHAIN ◈
# ══════════════════════════════════════════════════
NEXT_PUBLIC_POLYGON_RPC=https://polygon-rpc.com
NEXT_PUBLIC_OGUN_CONTRACT=0x45f1af89486aeec2da0b06340cd9cd3bd741a15c

# ══════════════════════════════════════════════════
# ◈ WALLET CONNECT (get from cloud.walletconnect.com) ◈
# ══════════════════════════════════════════════════
NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID=your-project-id
```

```
┌─────────────────────────────────────────────────┐
│  STEP 2: LAUNCH FRONTEND                        │
└─────────────────────────────────────────────────┘
```

```bash
yarn install
yarn dev
```

```
◈ FRONTEND ONLINE ────── http://localhost:3000
```

---

## ⧫ GRAPHQL CODEGEN ⧫

After modifying GraphQL schemas, regenerate TypeScript types:

```bash
cd web
yarn codegen
```

> **Note:** API server must be running on port 4000 for codegen to work.

---

## ◈ TROUBLESHOOTING MATRIX ◈

```
╔════════════════════════════════════════════════════════════════════════════╗
║  ERROR                           ║  SOLUTION                               ║
╠════════════════════════════════════════════════════════════════════════════╣
║  MongoDB connection failed       ║  Start mongod or use Atlas URI          ║
║  Codegen fails                   ║  Ensure API is running on :4000         ║
║  Wallet won't connect            ║  Add WalletConnect project ID           ║
║  "Cannot find module"            ║  Delete node_modules, run yarn install  ║
║  Type errors after pull          ║  Run yarn codegen                       ║
╚════════════════════════════════════════════════════════════════════════════╝
```

---

## ⟐ NEXT STEPS ⟐

```
┌─────────────────────────────────────────────────┐
│                                                 │
│  ◈ Read [[Architecture]] ── Understand the     │
│                              holographic design │
│                                                 │
│  ◈ Read [[Contributing]] ── PR guidelines      │
│                                                 │
│  ◈ Read [[Testing]] ─────── Run the test suite │
│                                                 │
└─────────────────────────────────────────────────┘
```

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║                    ◈ YOUR NODE IS NOW INITIALIZED ◈                          ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```
