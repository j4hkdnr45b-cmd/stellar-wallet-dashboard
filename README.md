# ⭐ Stellar Wallet Dashboard

**Yellow Belt · Level 2 — Stellar Journey to Mastery**

A browser-based Stellar wallet dashboard with multi-wallet management, Soroban smart contract interaction, real-time event streaming, and DEX path payments. No backend required — runs entirely in the browser.

---

## Features

### 👛 Multi-Wallet Manager
- Create new wallets or import via secret key
- Manage multiple wallets simultaneously
- View XLM and custom asset balances per wallet
- One-click Friendbot funding (testnet)
- Transaction history per wallet

### 📤 Transaction Center
- **XLM Payment** — send with optional memo
- **Multi-Operation Transactions** — bundle multiple operations in a single transaction (payment, create account, set options)
- **Trustlines** — add custom token trustlines

### 📜 Smart Contracts (Soroban)
- Deploy a Counter contract (flow walkthrough)
- Invoke contract functions on-chain
- Simulate contract calls (read-only, fee estimation)

### 📡 Real-Time Event Stream
- Stream live payments, transactions, and account effects from the Stellar network
- Supports network-wide and account-specific streams
- Auto-scrolling live feed

### 🔀 Path Payment (DEX Swap)
- Find best swap paths via Stellar's built-in DEX
- Strict-send path payments
- Live order book viewer

---

## Getting Started

No installation needed. Open `index.html` in any modern browser.

```bash
git clone https://github.com/j4hkdnr45b-cmd/stellar-wallet-dashboard.git
cd stellar-wallet-dashboard
open index.html
```

Or serve locally:

```bash
npx serve .
```

---

## Network Support

| Network | Horizon | Soroban RPC |
|---------|---------|-------------|
| Testnet | horizon-testnet.stellar.org | soroban-testnet.stellar.org |
| Mainnet | horizon.stellar.org | soroban-mainnet.stellar.org |

Switch between networks with the toggle in the sidebar.

---

## Security

- All keys are stored in `localStorage` in your browser only
- No data is sent to any external server other than Stellar's official APIs
- Never share your secret key

---

## Built With

- [Stellar SDK](https://github.com/stellar/js-stellar-sdk) v11.3
- Stellar Horizon REST API
- Soroban RPC API
- Vanilla HTML/CSS/JS — zero frameworks, zero dependencies

---

## Program

Built as part of the [Stellar Journey to Mastery](https://risein.com) Monthly Builder Challenges.

🥋 **Yellow Belt — Level 2** requirements covered:
- Multi-wallet integrations
- Smart contract interaction (Soroban)
- Advanced transaction handling (multi-op, trustlines, path payments)
- Real-time event synchronization (SSE streaming)
