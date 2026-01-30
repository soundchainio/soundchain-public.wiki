# ◈ ARCHITECTURE ◈

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║                    ⟐ THE HOLOGRAPHIC BLUEPRINT ⟐                             ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## ⬡ DOUBLE HELIX PATTERN ⬡

SoundChain uses a **Double Helix** sync pattern — two intertwined data layers that mirror each other like DNA strands:

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║                         ◈ DOUBLE HELIX SYNC ◈                                ║
║                                                                              ║
║     ┌─────────────────┐                      ┌─────────────────┐            ║
║     │                 │    ════════════►     │                 │            ║
║     │   MONGODB       │                      │   POLYGON       │            ║
║     │   ATLAS         │    ◄════════════     │   CHAIN         │            ║
║     │                 │       SYNC           │                 │            ║
║     │  ∙ Users        │                      │  ∙ OGUN Token   │            ║
║     │  ∙ Tracks       │                      │  ∙ NFT Ownership│            ║
║     │  ∙ Playlists    │                      │  ∙ Royalties    │            ║
║     │  ∙ Social Graph │                      │  ∙ Rewards      │            ║
║     │                 │                      │                 │            ║
║     └─────────────────┘                      └─────────────────┘            ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

**Sync Flow:**
```
WRITE ──► MongoDB ──► Queue TX ──► Blockchain ──► Confirm ──► Update MongoDB
                                      │
ON-CHAIN EVENT ──► Webhook ──► MongoDB Sync ──► UI Update
```

---

## ◉ SYSTEM TOPOLOGY ◉

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│                          ◈ SOUNDCHAIN MATRIX ◈                               │
│                                                                              │
│    ┌──────────────┐      ┌──────────────┐      ┌──────────────┐             │
│    │              │      │              │      │              │             │
│    │  ♫ STREAMING │      │  ◉ SOCIAL    │      │  ◈ MARKET   │             │
│    │              │      │              │      │              │             │
│    │  Music       │      │  Posts       │      │  NFT         │             │
│    │  Playback    │      │  Follows     │      │  Trading     │             │
│    │  Playlists   │      │  DMs         │      │  Auctions    │             │
│    │              │      │  Activity    │      │  Royalties   │             │
│    │              │      │              │      │              │             │
│    └──────┬───────┘      └──────┬───────┘      └──────┬───────┘             │
│           │                     │                     │                      │
│           └─────────────────────┼─────────────────────┘                      │
│                                 │                                            │
│                         ┌──────────────┐                                     │
│                         │              │                                     │
│                         │    $OGUN     │                                     │
│                         │   ◈◈◈◈◈◈◈   │                                     │
│                         │              │                                     │
│                         │  Staking     │                                     │
│                         │  Rewards     │                                     │
│                         │  Governance  │                                     │
│                         │              │                                     │
│                         └──────────────┘                                     │
│                                 │                                            │
│                    ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓                               │
│                         POLYGON NETWORK                                      │
│                    ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓                               │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## ⧫ OGUN TOKEN ECONOMY ⧫

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║                      ◈ OGUN CIRCULATION LOOP ◈                               ║
║                                                                              ║
║         ┌────────────┐    ┌────────────┐    ┌────────────┐                  ║
║         │            │    │            │    │            │                  ║
║         │  ♫ STREAM  │───►│ EARN OGUN  │───►│  ◈ TRADE   │                  ║
║         │            │    │            │    │            │                  ║
║         └─────┬──────┘    └─────┬──────┘    └─────┬──────┘                  ║
║               │                 │                 │                          ║
║               │           ┌─────┴─────┐          │                          ║
║               │           │  0.05%    │          │                          ║
║               │           │   FEE     │          │                          ║
║               │           └─────┬─────┘          │                          ║
║               │                 │                │                          ║
║               │                 ▼                │                          ║
║               │    ┌────────────────────┐       │                          ║
║               └───►│     TREASURY       │◄──────┘                          ║
║                    │     ◈◈◈◈◈◈◈◈◈     │                                   ║
║                    │  Funds perpetual   │                                   ║
║                    │  streaming rewards │                                   ║
║                    └────────────────────┘                                   ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

---

## ⬡ WIN-WIN STREAMING REWARDS ⬡

Every stream generates OGUN for **both** creator AND listener:

```
╔═══════════════════╦═══════════════════╦═══════════════════╦═════════════════╗
║    TRACK TYPE     ║     CREATOR       ║     LISTENER      ║      TOTAL      ║
╠═══════════════════╬═══════════════════╬═══════════════════╬═════════════════╣
║  ◈ NFT Track      ║  0.35 OGUN (70%)  ║  0.15 OGUN (30%)  ║  0.50 OGUN      ║
║  ◉ Regular Track  ║  0.035 OGUN (70%) ║  0.015 OGUN (30%) ║  0.05 OGUN      ║
╚═══════════════════╩═══════════════════╩═══════════════════╩═════════════════╝
```

> **NFT tracks earn 10x more.** Mint your music.

---

## ◈ SMART CONTRACT MATRIX ◈

```
┌──────────────────────────────────────────────────────────────────────────────┐
│  CONTRACT          │  ADDRESS                                    │  NETWORK  │
├──────────────────────────────────────────────────────────────────────────────┤
│  $OGUN Token       │  0x45f1af89486aeec2da0b06340cd9cd3bd741a15c │  Polygon  │
│  NFT (Editions)    │  0xF0287926D495719b239340Fc31d268b76bAD8B42 │  Polygon  │
│  Marketplace       │  0xD772ccf784Df67E14186AA6E512c1A1bd32F394f │  Polygon  │
│  Staking Rewards   │  0xe6c3F86a250b5AAd762405ce5F579F81Fddc426a │  Polygon  │
│  Stream Rewards    │  0xcf9416c49D525f7a50299c71f33606A158F28546 │  Polygon  │
│  Treasury (Safe)   │  0x519bed3fe32272fa8f1aecaf86dbfbd674ee703b │  Polygon  │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## ⟁ AUTHENTICATION FLOW ⟁

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│   USER ──► MagicLink OAuth ──► JWT Cookie ──► GraphQL API                    │
│                  │                                                           │
│                  └──► Auto-creates Polygon wallet                            │
│                                                                              │
│   SUPPORTED PROVIDERS:                                                       │
│   ┌────────────┬────────────┬────────────┬────────────┐                     │
│   │  ◈ Google  │  ◈ Discord │  ◈ Twitch  │  ◈ Email   │                     │
│   └────────────┴────────────┴────────────┴────────────┘                     │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## ◉ DATA FLOW: NFT MINT ◉

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                                                                              │
│   1. User uploads audio                                                      │
│            │                                                                 │
│            ▼                                                                 │
│   ┌─────────────────┐                                                        │
│   │  PINATA IPFS    │ ◄─── Decentralized storage                            │
│   └────────┬────────┘                                                        │
│            │                                                                 │
│            ▼                                                                 │
│   2. User submits mint                                                       │
│            │                                                                 │
│            ▼                                                                 │
│   ┌─────────────────┐                                                        │
│   │  createEdition()│ ◄─── On-chain transaction                             │
│   └────────┬────────┘                                                        │
│            │                                                                 │
│            ▼                                                                 │
│   3. BlockchainWatcher detects                                               │
│            │                                                                 │
│            ▼                                                                 │
│   ┌─────────────────┐                                                        │
│   │  MongoDB Sync   │ ◄─── Double helix update                              │
│   └────────┬────────┘                                                        │
│            │                                                                 │
│            ▼                                                                 │
│   4. SCid generated ──► Streaming rewards enabled                            │
│                                                                              │
└──────────────────────────────────────────────────────────────────────────────┘
```

---

## ⧫ KEY FILES REFERENCE ⧫

```
╔═════════════════════════════╦════════════════════════════════════════════════╗
║  FEATURE                    ║  PRIMARY FILE                                  ║
╠═════════════════════════════╬════════════════════════════════════════════════╣
║  Authentication             ║  web/src/hooks/useMagicContext.tsx             ║
║  Wallet Management          ║  web/src/contexts/UnifiedWalletContext.tsx     ║
║  NFT Minting                ║  web/src/hooks/useBlockchainV2.ts              ║
║  Streaming Rewards          ║  api/src/services/SCidService.ts               ║
║  Audio Player               ║  web/src/hooks/useAudioPlayer.tsx              ║
║  Social Feed                ║  web/src/components/Post/Posts.tsx             ║
║  GraphQL Resolvers          ║  api/src/resolvers/*                           ║
╚═════════════════════════════╩════════════════════════════════════════════════╝
```

---

```
╔══════════════════════════════════════════════════════════════════════════════╗
║                                                                              ║
║                 ◈ THE SOURCE CODE IS THE DOCUMENTATION ◈                     ║
║                                                                              ║
╚══════════════════════════════════════════════════════════════════════════════╝
```
