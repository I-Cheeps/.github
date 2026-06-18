# StellarPay Africa

## What Is StellarPay Africa?

StellarPay Africa is an open-source payment infrastructure project that lets any African business accept Stellar USDC payments with a single embeddable React component — no custodian, no bank account, no intermediary.

Think of it as the open-source version of a payment button, but built entirely on the Stellar blockchain. Merchants embed the widget on their website or app, customers pay with USDC from any Freighter-compatible wallet, and funds arrive in the merchant's Stellar account in under 5 seconds.

The project was built to serve the Stellar ecosystem and is an active participant in the Stellar Wave Program on Drips — a monthly contributor sprint where open-source contributors earn rewards for merged pull requests.

---

# The Problem We Solve

Africa processes billions of dollars in cross-border remittances and business payments every year, but most payment rails are slow, expensive, and exclusionary.

Stellar's network — with sub-5-second settlement, near-zero fees, and a growing anchor network spanning over 500,000 fiat on/off ramps — is technically positioned to solve this. But the developer tooling to bring Stellar payments to everyday African businesses does not exist yet.

StellarPay Africa builds that tooling as an open-source public good.

---

# Repositories

| Repository             | Description                                               | Stack                                |
| ---------------------- | --------------------------------------------------------- | ------------------------------------ |
| `stellarpay-widget`    | Embeddable React payment button and modal                 | React, TypeScript, Vite, Stellar SDK |
| `stellarpay-api`       | Backend API for exchange rates, tx verification, webhooks | Node.js, Express, TypeScript, Prisma |
| `stellarpay-contracts` | Soroban smart contracts for escrow and merchant registry  | Rust, Soroban SDK                    |

---

# Architecture Overview

```text
┌──────────────────────────────────────────────────────────────────┐
│                        MERCHANT WEBSITE                          │
│                                                                  │
│   <StellarPayButton recipient="G..." amount={50} currency="NGN"> │
└──────────────────────┬───────────────────────────────────────────┘
                       │ embed
                       ▼
┌──────────────────────────────────────────────────────────────────┐
│                    stellarpay-widget                             │
│                                                                  │
│  PaymentModal → WalletConnector (Freighter)                      │
│  AmountInput  → GET /api/rates (NGN → USDC)                      │
│  usePayment   → build + sign → submit to Horizon                 │
│  TransactionStatus → show tx hash + Stellar Expert link          │
└──────────┬───────────────────────────┬───────────────────────────┘
           │ REST calls                │ Stellar SDK
           ▼                           ▼
┌──────────────────────┐    ┌──────────────────────────────────────┐
│   stellarpay-api     │    │         STELLAR NETWORK              │
│                      │    │                                      │
│  /api/rates          │    │  Horizon API (testnet / mainnet)     │
│  /api/transactions   │    │  Soroban RPC                         │
│  /api/merchants      │    │                                      │
│  /api/webhooks       │    │  ┌────────────────────────────────┐  │
│                      │    │  │    stellarpay-contracts        │  │
│  PostgreSQL (Prisma) │    │  │                                │  │
│  Webhook delivery    │    │  │  payment-escrow   (Soroban)    │  │
└──────────────────────┘    │  │  merchant-registry (Soroban)   │  │
                            │  └────────────────────────────────┘  │
                            └──────────────────────────────────────┘
```

---

# Quick Start

## For Businesses (Embedding the Widget)

```bash
npm install @stellarpay-africa/widget
```

```tsx
import { StellarPayButton } from '@stellarpay-africa/widget';

export default function CheckoutPage() {
  return (
    <StellarPayButton
      recipient="GXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
      amount={5000}
      currency="NGN"
      label="Pay Now"
      onSuccess={(txHash) => console.log('Paid!', txHash)}
      onError={(err) => console.error(err)}
    />
  );
}
```

## For Developers (Running Locally)

### Prerequisites

* Node.js 20+
* Rust (stable) + `wasm32-unknown-unknown` target
* PostgreSQL 14+
* Freighter wallet browser extension
* Stellar CLI

### Clone All Repositories

```bash
git clone https://github.com/stellarpay-africa/stellarpay-contracts
git clone https://github.com/stellarpay-africa/stellarpay-api
git clone https://github.com/stellarpay-africa/stellarpay-widget
```

### Run the Contracts (Testnet)

```bash
cd stellarpay-contracts
./scripts/deploy_testnet.sh
```

### Run the API

```bash
cd stellarpay-api
cp .env.example .env   # fill in your values
npm install
npx prisma generate
npm run dev
```

API available at:

```text
http://localhost:3001
```

### Run the Widget Dev Server

```bash
cd stellarpay-widget
cp .env.example .env   # set VITE_API_URL=http://localhost:3001
npm install
npm run dev
```

Widget demo available at:

```text
http://localhost:5173
```

---

# Supported Currencies

The widget accepts amounts in the following currencies and automatically converts to USDC at the time of payment using live exchange rates from the API:

| Currency         | Code | Country         |
| ---------------- | ---- | --------------- |
| US Dollar (USDC) | USDC | On-chain stable |
| Nigerian Naira   | NGN  | Nigeria         |
| Ghanaian Cedi    | GHS  | Ghana           |
| Kenyan Shilling  | KES  | Kenya           |

More currencies are added by contributors each Wave sprint. See open issues.

---

# Contributing

StellarPay Africa is part of the Stellar Wave Program on Drips. This means every merged pull request during a Wave sprint earns the contributor a share of the USDC reward pool funded by the Stellar Development Foundation.

## How Wave Works

1. At the start of each monthly Wave, issues are labeled with Point values based on complexity (`5pts`, `10pts`, `20pts`).
2. Contributors claim issues by commenting on them and submit a pull request.
3. Merged PRs within the sprint window earn the contributor's wallet a payout proportional to Points earned.

## Getting Started as a Contributor

1. Pick an issue — browse good first issues across all repos.
2. Comment on the issue — state you are working on it. This prevents duplicate work.
3. Fork the repo and create a branch named:

```text
feat/issue-number-short-description
```

4. Open a PR against `main` with a clear description linking the issue.
5. Add your Stellar wallet address to the PR description so Drips can route your reward.

---

# Contribution Areas

Contributors are especially needed for:

* Adding new African currency support (`rateService.ts`)
* Translating the widget UI to French, Swahili, Hausa, or Yoruba
* Writing test coverage for edge cases (network timeouts, insufficient balance, etc.)
* Improving mobile responsiveness in `PaymentModal.tsx`
* Writing documentation and usage guides
* Security review of Soroban contracts

---

# Code Standards

### TypeScript

* Strict mode enabled
* No `any`
* Full JSDoc on all exports

### Rust

* `clippy` clean
* No `unsafe` blocks
* Documentation comments on all public functions

### General

* All PRs must pass CI before review
* Commits follow Conventional Commits (`feat:`, `fix:`, `docs:`, etc.)

---

# Roadmap

## Phase 1 — Foundation (Current)

* [x] Widget repo scaffold and npm package setup
* [x] API repo with rates, transactions, and webhooks
* [x] Soroban escrow and merchant registry contracts
* [ ] Testnet deployment of all three repos
* [ ] First Wave sprint issue batch published

## Phase 2 — Currency Expansion

* [ ] Add GHS, KES, UGX, TZS, XOF (West African CFA) support
* [ ] French language localisation for Francophone Africa
* [ ] Mobile-first redesign of PaymentModal

## Phase 3 — Merchant Dashboard

* [ ] Web dashboard for merchants to view transaction history
* [ ] Webhook configuration UI
* [ ] QR code payment links for offline/in-person use

## Phase 4 — Anchor Integration

* [ ] SEP-24 interactive deposit/withdrawal via Stellar anchors
* [ ] Direct NGN/GHS fiat off-ramp from widget
* [ ] MoneyGram (MGUSD) payment path support

---

# Security

If you discover a security vulnerability, please do not open a public issue.

Email:

```text
security@stellarpay-africa.dev
```

with details. We aim to respond within 48 hours.

All Soroban contracts will be submitted for community audit before mainnet deployment. Audit reports will be published in the `stellarpay-contracts` repository.

---

# License

Apache License 2.0 — see `LICENSE` for full text.

All contributions are made under the same license. By submitting a pull request, you agree that your contribution will be licensed under Apache-2.0.

---

# Acknowledgements

Built with ❤️ for Africa on:

* Stellar — the payments-first Layer-1 blockchain
* Soroban — Stellar's Rust smart contracts platform
* Drips Wave Program — open-source contributor funding by the Stellar Development Foundation
* Freighter — the Stellar browser wallet
