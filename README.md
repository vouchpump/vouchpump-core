<div align="center">
  <h1>Vouchpump Core</h1>
  <p>Get Vouched. Launch Safe.</p>
  <p>The first launchpad where anon devs earn reputation — and retail can finally tell who's clean.</p>
  
  [![App](https://img.shields.io/badge/App-vouchpump.fun-blue)](https://vouchpump.fun)
  [![Twitter](https://img.shields.io/badge/Twitter-@vouchpump-1DA1F2)](https://twitter.com/vouchpump)
  [![Docs](https://img.shields.io/badge/Docs-API-green)](https://vouchpump.fun/api)
  [![Chain](https://img.shields.io/badge/Chain-Solana-purple)](https://solana.com)
</div>

## What is Vouchpump?

Vouchpump ($VOUCH) is the first launchpad with a Zero-Knowledge (ZK) dev reputation primitive on Solana. It allows anon developers to earn colored trust badges while ruggers get perma-banned via ZK nullifier.

## Core Mechanics

| Feature | Description |
|---------|-------------|
| **Human Check** | ZK-proof of unique humanity preventing sybil-spammed launches. |
| **Rug Registry** | Merkle-root of known rug wallets preventing dirty wallets from launching. |
| **Reputation Stamp** | On success, launch is stamped with dev's tier, giving retail historical stats. |

## Token & Holder Tiers ($VOUCH)

| Tier | Requirement | Benefits |
|------|-------------|----------|
| **Grey** | 0% Hold | Trade all tokens, default launch. |
| **Vouched** | 0.1%+ | 20% launch fee rebate, 1000 API queries, Vouched badge. |
| **Proven** | 0.5%+ | 35% rebate, custom anon handle, 1-tier fast-track. |
| **Elite** | 1.0%+ | 50% rebate, governance voting, elite Telegram, V2 early access. |

## How It Works

```text
┌──────────────────────────────────────────────┐
│  Dev connects wallet                         │
│       ↓                                      │
│  ZK Gate 1: Prove Human                      │
│       ↓                                      │
│  ZK Gate 2: Prove "Not in rug registry"      │
│       ↓                                      │
│  Token deploys with Reputation Stamp         │
│       ↓                                      │
│  Trading opens with Retail visibility        │
└──────────────────────────────────────────────┘
```

## Architecture

```text
Frontend (Next.js) ──▶ API Gateway (Node/Hono) ──▶ Solana Programs
                                 │
                   ┌─────────────┴─────────────┐
                   ▼                           ▼
           Managed DB & ZK Prover         Helius & Rug Scanner
```

## Tech Stack

| Component | Technology |
|-----------|------------|
| **Frontend** | Next.js, Tailwind, Wallet SDK |
| **Backend API** | Node.js, Hono |
| **Database** | Managed PostgreSQL, Auth |
| **On-Chain** | Anchor (Solana Programs) |
| **ZK Prover** | Circom/Noir, Semaphore |
| **Data Oracle** | Helius RPC, BirdEye |

## Roadmap

- **Phase 1 (MVP)**: Bonding curve, Rep NFT, Rug registry, Mainnet launch.
- **Phase 2 (Growth)**: Leaderboard, Reputation API beta, Governance MVP.
- **Phase 3 (Upgrade)**: Custom Noir ZK circuits, Cross-chain registry, Social graph.
- **Phase 4 (Ecosystem)**: Free reputation widget, Multi-chain passport, DAO handover.

## Reference Links

| Resource | Link |
|----------|------|
| **Domain** | [vouchpump.fun](https://vouchpump.fun) |
| **Mini App** | [app.vouchpump.fun/tg](https://app.vouchpump.fun/tg) |
| **Telegram** | [t.me/vouchpump](https://t.me/vouchpump) |
| **Bot** | [@vouchpump_bot](https://t.me/vouchpump_bot) |
| **GitHub** | [github.com/vouchpump](https://github.com/vouchpump) |

<br/>
<div align="center">
  <sub>Vouchpump is permissionless infrastructure. Trading tokens is risky. Not financial advice.</sub>
</div>
