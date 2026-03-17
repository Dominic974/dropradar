# 🎯 DropRadar

**Find the airdrops you've already earned but never claimed.**

[![Vibestarter](https://img.shields.io/badge/Raising%20on-Vibestarter-blue)](https://testnet.vibestarter.xyz)
[![Built with AI](https://img.shields.io/badge/Built%20with-Claude%20%26%20AI-orange)]()
[![License](https://img.shields.io/badge/license-MIT-green)]()

---

## 🚀 What is DropRadar?

DropRadar is an **AI-powered airdrop eligibility checker** that tells you exactly which airdrops your wallet qualifies for—including the ones you never knew existed.

No more manually checking dozens of projects. No more discovering months later that you missed a six-figure airdrop. Just connect your wallet and see everything.

---

## 💡 The Problem

Discovering airdrops today is **chaotic**:

- Eligibility rules are scattered across governance forums, X threads, Discord, and blog posts
- You need to follow 100+ projects 24/7 to catch opportunities
- Even active on-chain users miss airdrops they were eligible for
- Claim windows close before you even know they existed

**Result:** You leave money on the table simply because you didn't know.

---

## ✨ The Solution

DropRadar automates airdrop discovery using **AI agents + on-chain data**:

### How it works:

1. **Connect Your Wallet**  
   We index your transaction history across major EVM chains and protocols.

2. **AI-Powered Discovery**  
   Our AI agents constantly scan:
   - Social media (X, Discord, Telegram)
   - Project docs and governance forums
   - On-chain events and announcements
   
   They extract and formalize eligibility criteria (volume, dates, interactions, LP positions, governance, etc.)

3. **Automatic Matching**  
   We apply those rules to your wallet data and instantly tell you:
   - ✅ **Eligible** — You can claim now
   - ⏰ **Expired** — You were eligible but missed it
   - 📊 **Close** — You're almost eligible for future rounds

4. **Actionable Insights**  
   For each airdrop you see:
   - Eligibility status
   - Estimated value (when available)
   - Claim deadline
   - One-click link + step-by-step instructions

5. **Alerts** *(Coming Soon)*  
   Subscribe with your wallet addresses and get notified when new airdrops match your activity.

---

## 🛠️ Tech Stack

### Frontend
- **Next.js 14** (App Router)
- **RainbowKit** / **wagmi** for wallet connection
- **TailwindCSS** for styling
- **shadcn/ui** for components

### Backend & Infrastructure
- **Node.js** + **Express** for API
- **PostgreSQL** for data storage
- **The Graph** / **Alchemy** / **QuickNode** for on-chain indexing
- **Redis** for caching eligibility checks

### AI Pipeline
- **Claude (Anthropic)** for rule extraction from docs/social
- **OpenAI GPT-4** for fallback parsing
- **LangChain** for agent orchestration
- **Puppeteer** / **Playwright** for web scraping
- **Airflow** for scheduled data pipelines

### Blockchain
- **Base** (primary testnet)
- **Ethereum**, **Arbitrum**, **Optimism** (roadmap)
- **Solana** (future expansion)

---

## 🗺️ Roadmap

### Phase 1: MVP (Months 1-2)
- [ ] Basic wallet connection (Base + Ethereum)
- [ ] Manual airdrop database (10-20 major drops)
- [ ] Simple eligibility matching engine
- [ ] Clean frontend: connect → see results

### Phase 2: AI Pipeline (Months 2-4)
- [ ] AI agent for scraping X/Discord/forums
- [ ] Rule extraction from natural language
- [ ] Automated eligibility rule generation
- [ ] Expand to 50+ tracked airdrops

### Phase 3: Multi-Chain & Alerts (Months 4-6)
- [ ] Add Arbitrum, Optimism, Polygon support
- [ ] Email/Telegram alerts for new eligibility
- [ ] Historical airdrop analytics ("You missed X worth $Y")
- [ ] Community-submitted airdrop suggestions

### Phase 4: Advanced Features (Months 6+)
- [ ] Solana integration
- [ ] "Airdrop farming recommendations" (what to do to qualify for future drops)
- [ ] API for developers
- [ ] Mobile app (iOS/Android)

---

## 🤖 AI-Assisted Development

This project is **vibe-coded** and built with heavy AI assistance:

- **Claude (Anthropic)** for architecture, backend logic, and smart contract interactions
- **Cursor AI** for frontend development and rapid prototyping
- **GitHub Copilot** for code completion and refactoring
- **ChatGPT** for documentation, testing strategies, and data processing scripts

We believe in the power of **human vision + AI execution**. This README, the core logic, and the initial codebase were all developed collaboratively with AI agents.

**ERC-8004 Attestation:** Available in `/docs/attestation.md`

---

## 📦 Getting Started

### Prerequisites
```bash
Node.js 18+
pnpm (or npm/yarn)
PostgreSQL 14+
Redis (optional, for caching)
