# RPC Hub

> EVM RPC Chain Explorer — Discover, test, and monitor RPC endpoints across 500+ EVM-compatible blockchains.

🌐 [rpchub.top](https://rpchub.top)

---

## What is RPC Hub?

RPC Hub is a free Web3 infrastructure discovery, testing, and monitoring platform. It solves a fundamental pain point for blockchain developers: **finding reliable RPC endpoints and knowing which ones actually work well right now.**

[Chainlist](https://chainlist.org) only tells you whether an RPC is reachable from your browser — with CORS limitations causing many false offline reports. RPC Hub performs **server-side probing** to give you accurate, real-time latency, block height, and availability data.

| Pain Point | RPC Hub Solution |
|---|---|
| Chainlist only checks reachability, not performance | Real-time latency, block height verification, and availability rates |
| Browser detection has CORS false positives | Server-side probing with zero CORS restrictions |
| Infura / Alchemy / QuickNode each in their own silo | One dashboard to compare all providers + self-hosted nodes |
| RPC outages go unnoticed until users complain | 24/7 monitoring with email alerts |
| No built-in debugging tools | JSON-RPC Playground + Cast Terminal + a full developer tools suite |

---

## Features

### 🔗 Chain Explorer

- **500+ EVM chains** with full metadata (chain ID, native currency, explorers, faucets)
- **Real-time RPC status** — latency, online/offline, block height for every endpoint
- **One-click wallet integration** — add any network to MetaMask or other wallets
- **Search & filter** by chain name, chain ID, or RPC URL
- Data source: [chainlist.org/rpcs.json](https://chainlist.org/rpcs.json)

### 📡 Server-Side RPC Probing

- Latency, block height, and availability measured from servers — not your browser
- No CORS limitations, so no false "offline" reports
- Batch probing to compare all endpoints on a chain at once

### 💰 Multi-Chain Balance Checker

- Query native token balances (ETH, BNB, MATIC, AVAX, etc.) and popular ERC-20 tokens (USDT, USDC, WBTC, WETH) across all major EVM chains
- Real-time USD valuation with concurrent querying

### ⛽ Real-Time Gas Tracker

- Gas prices across the top 24 EVM chains, auto-refreshed every 15 seconds
- Supports both EIP-1559 (base fee + priority fee) and legacy gas formats
- Slow / Standard / Fast fee tiers with instant latency data

### 🛠 JSON-RPC Playground

- Send raw JSON-RPC requests directly from the browser via a server-side proxy
- Method presets for common calls (`eth_blockNumber`, `eth_getBalance`, `eth_call`, etc.)
- Request history saved locally
- Export requests as cURL commands

### 🖥 Cast Terminal

- Web-based terminal for [Foundry's cast](https://book.getfoundry.sh/cast/) CLI
- 70+ read-only commands: `cast block-number`, `cast balance`, `cast call`, and more
- Safety restrictions prevent dangerous operations (`cast send`, `cast wallet`)

### 🧰 Developer Tools Suite

15 utilities that run entirely in the browser — no uploads, no API keys, no accounts:

| Tool | Description |
|---|---|
| ABI Encoder / Decoder | Encode function calls and decode calldata / return values |
| Transaction Decoder | Turn raw calldata into readable calls and token transfers |
| Smart Contract Explorer | Analyze bytecode, detect functions, generate ABI |
| 4Bytes Lookup | Compute and look up function selectors |
| Event Topic Calculator | Generate event topic hashes from signatures |
| Unit Converter | Convert between wei, gwei, ether and more |
| Hex Converter | Convert between hex, text, decimal and more |
| Hash Calculator | Compute keccak256, SHA-256, MD5 hashes |
| Base58 Encoder / Decoder | Encode and decode Base58 (BTC, SOL, IPFS) |
| Address Validator | Validate multi-chain addresses (ETH, BTC, SOL, TRX) |
| Timestamp Converter | Convert Unix timestamps to dates and vice versa |
| Gas Fee Calculator | Estimate Ethereum gas fees in ETH and USD |
| Private Key Generator | Generate Ethereum private keys and addresses |
| PK to Address | Derive an Ethereum address from a private key |

### 🚰 Faucet Directory

- Discover testnet token faucets for EVM-compatible chains, organized by network

### 📈 RPC Monitor

- Monitor your own RPC endpoints for uptime and latency
- Email alerts when endpoints go offline
- **Free plan:** 3 monitors + 1 email
- **VIP plan:** 100 monitors + 10 emails for 5 USDT/month

### 🔐 Wallet Sign-In

- Passwordless sign-in using Ethereum wallet signatures (MetaMask, etc.)
- Nonce-based challenge to prevent replay attacks

### 🌍 Multi-Language

- Available in 10 languages: English, 中文, 日本語, 한국어, Español, Français, Deutsch, Português, Русский, العربية

---

## How It Differs from Chainlist

| Dimension | Chainlist | RPC Hub |
|---|---|---|
| Detection Method | Browser frontend fetch | Server-side probing |
| CORS Limitations | Yes — many false offline reports | None |
| Latency Data | None | Real-time latency |
| Block Height Verification | None | Yes |
| Historical Data | None | Time-series monitoring |
| Alerting | None | Email alerts |
| Developer Tools | None | Playground + Cast + 15-tool suite |
| Balance / Gas Tools | None | Multi-chain balance + gas tracker |

---

## Target Users

| User | Core Need |
|---|---|
| Web3 Independent Developers | Find free/affordable reliable RPCs |
| DeFi Protocol Teams | Multi-RPC failover, on-chain data verification |
| MEV Searchers / Trading Bots | Low-latency RPC selection |
| NFT Projects | RPC stability during high-traffic mints |
| Exchanges / Custodians | Node sync status monitoring |

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS |
| i18n | next-intl (10 locales) |
| Backend | Go, Gin |
| Database | PostgreSQL |
| Payments | QbitFlow (USDT) |
| Email Alerts | Resend |

---

## License

MIT
