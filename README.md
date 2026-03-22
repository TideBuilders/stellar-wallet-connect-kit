# stellar-wallet-connect-kit

> A HorizonForge primitive — plug-and-play React SDK for unified Stellar wallet
> connectivity across Freighter, Albedo, and xBull with a single composable hook.

## Overview

`stellar-wallet-connect-kit` eliminates the friction of integrating multiple Stellar
wallets into dApps. Inspired by RainbowKit on Ethereum, this kit gives developers
one unified `useWallet()` hook and a drop-in `<WalletModal>` component — no more
writing separate adapters for every wallet.

---

## 🏗️ Technical Architecture

### Core SDK (`/packages/core`)
- Pure **TypeScript** adapter pattern — each wallet (Freighter, Albedo, xBull) implements
  a common `WalletAdapter` interface
- Exports: `useWallet()`, `useAccount()`, `connect()`, `disconnect()`, `signTransaction()`
- Zero framework dependency — works with Next.js, Vite, Remix, or vanilla React

### UI Package (`/packages/ui`)
- **React 18** + **Tailwind CSS** components: `<WalletModal>`, `<WalletButton>`, `<AccountBadge>`
- Full **Storybook** documentation with interactive controls
- Themeable via CSS variables — fits any design system

### Examples (`/examples`)
- `nextjs-demo`: Full Next.js 14 app showing wallet connect + transaction signing
- `vite-demo`: Minimal Vite + React example for quick prototyping

---

## 🌊 Drips Wave Program

This repository is an **active participant in the [Drips Wave Program](https://www.drips.network/)**
under the **HorizonForge** organization — funding open-source contributors who solve
scoped GitHub issues with streaming token rewards.

### How to Earn Rewards

1. **Register on Drips** at [drips.network](https://www.drips.network/) and connect your wallet
2. **Find this project** by searching `HorizonForge / stellar-wallet-connect-kit`
3. **Browse labeled issues** in the [Issues tab](../../issues):
   - 🟢 `drips:trivial` — Storybook stories, type fixes, README updates (~$25–$50)
   - 🟡 `drips:medium` — New wallet adapter, UI component, test coverage (~$100–$250)
   - 🔴 `drips:high` — Core hook architecture, security review, new framework support (~$300–$800)
4. **Comment `/claim`** on your chosen issue and await maintainer approval
5. **Open a PR** referencing the issue — merged PRs trigger automatic Drips reward streaming

---

## 📁 Project Structure
```
stellar-wallet-connect-kit/
├── packages/
│   ├── core/src/
│   │   ├── index.ts
│   │   ├── adapters/
│   │   │   ├── freighter.ts
│   │   │   ├── albedo.ts
│   │   │   └── xbull.ts
│   │   ├── hooks/
│   │   │   ├── useWallet.ts
│   │   │   └── useAccount.ts
│   │   ├── types/index.ts
│   │   └── utils/format.ts
│   └── ui/src/
│       └── components/
│           ├── WalletModal/
│           ├── WalletButton/
│           └── AccountBadge/
├── examples/
│   ├── nextjs-demo/
│   └── vite-demo/
├── tests/
├── scripts/
└── turbo.json
```

## Getting Started
```bash
npm install @horizonforge/wallet-connect-core @horizonforge/wallet-connect-ui

# In your app
import { useWallet, WalletModal } from '@horizonforge/wallet-connect-ui'
```

## License
Tidebuilders
