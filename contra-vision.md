# Contra Protocol — Identity & Payment Infrastructure for the Agentic Economy

> *Compliance, card issuance, and authenticated execution for AI agents. Built on-chain. Verified by zero-knowledge proofs.*

---

## The Problem Nobody Is Talking About Yet

AI agents are no longer demos.

They sit in your Slack. They respond to your WhatsApp. They spawn sub-agents to run research, execute trades, file reports, and increasingly — move real money.

And nobody knows who is behind them.

If an AI agent calls a DeFi protocol today, that protocol cannot answer:
- Is there a real human behind this agent?
- Where are they from?
- Are they sanctioned?
- If something goes wrong, who is responsible?

Regulators are starting to ask these questions. The answer does not exist yet.

**That is what Contra solves.**

---

## What We Built

Contra is three integrated products that share a single SDK and MCP surface:

1. **Compliance** — on-chain risk scoring, agent identity, and partner-issued human attestations
2. **Agentic credit cards** — x402 USDC payments (Base / Solana) trigger fiat card issuance and merchant settlement
3. **Multi-agent browser automation** — authenticated browser sessions on Cloudflare Containers for sites without APIs

A partner integrates the SDK once. From that point forward, every agent they spawn carries verifiable attestations that flow through all three products.

---

## Part 1 — Compliance

A cryptographic proof system that answers *"who is behind this agent?"* without storing any personal data. Three on-chain primitives, one identity tree.

### Know Your Customer (KYC)
We use **Reclaim Protocol's zkTLS** to prove a human owns a real account — Binance, Luno, a bank account, a ChatGPT account — without revealing their credentials. The proof is verified on-chain. No documents. No selfies. No 3-day wait.

```
Human logs into Binance on their phone
        ↓
Reclaim captures TLS session cryptographically
        ↓
Zero-knowledge proof generated
        ↓
Proof verified on-chain in seconds
        ↓
Human identity anchored to wallet — permanently
```

If Binance already KYC'd them, we inherit that verification. One proof. Done.

### Know Your Agent (KYA)
Every AI agent gets an **SSI8004 identity NFT** — an ERC-721 on-chain identity that is:
- Tied to the verified human operator
- Transferable to sub-agents they spawn
- Queryable by any protocol in one call

```solidity
// Any DeFi protocol. One line.
require(contra.isAgentVerified(msg.sender), "Agent not KYC verified");
```

The identity tree mirrors how organisations actually work:

```
Company Root (agentId = 0)
    ├── Alice/Finance (agentId = 1) → virtual card → sub-agents
    ├── Bob/Dev (agentId = 2)       → virtual card → sub-agents
    └── Carol/Ops (agentId = 3)     → virtual card → sub-agents
```

Every node is on-chain. Every spend is traceable. Every agent is accountable.

### Know Your Transaction (KYT)
A Substreams indexer on Base captures every on-chain interaction in real time. A GPT-4o powered AI agent runs autonomous risk scoring — up to 10 tool calls per address — and writes compliance verdicts on-chain via **Chainlink Runtime Environment (CRE)**.

116,500 wallet addresses indexed. Live.

### Partner attestations

The SDK lets integrators — OpenAI, Anthropic, OpenClaw, a CEX, a wallet — emit signed attestations about the human behind an agent: *"this is our verified user, jurisdiction GH, KYC tier 2, daily spend limit $500."* The attestation is hashed and anchored on-chain via SSI8004. Any downstream consumer — a DeFi protocol, a counter-agent, the card-issue gate in Part 2, the browser-session attach in Part 3 — reads the attestation directly with no API call back to the partner.

```
OpenAI integrates @usecontra/compliance
        ↓
User authenticates with their ChatGPT account
        ↓
OpenAI emits attestation: { jurisdiction, billing_country, kyc_tier, spend_limit }
        ↓
Attestation hash anchored on-chain via SSI8004
        ↓
Any protocol, any agent, any card-issue check reads it without trusting OpenAI directly
```

Partners get instant compliance for every agent their platform spawns. Contra inherits the partner's existing KYC instead of asking users to verify a second time.

---

## The Entry Point — zkTLS as OAuth

The key insight is simple:

> Instead of "Login with Google", we built "Verify with Contra."

One zkTLS proof on your phone. Your identity is on-chain permanently. Every agent you ever spawn inherits it automatically.

We built an **OpenClaw extension** (OpenClaw is an open-source personal AI assistant framework with 288,000+ commits, used to run agents on WhatsApp, Slack, Discord) that hooks into the agent spawn lifecycle:

```typescript
// Install once
openclaw extension install @usecontra/compliance

// Every agent spawned after this is automatically:
// - KYC verified (via partner attestation or zkTLS)
// - Registered on SSI8004
// - Eligible to be issued a virtual card (Part 2)
// - Eligible for authenticated browser sessions (Part 3)
// - Building a reputation score
```

No code changes. No developer friction. Infrastructure level.

---

## Part 2 — Agentic Credit Cards

When an agent needs to pay a merchant that doesn't accept stablecoins, x402 routes the payment through Contra to a fiat card issuer. The card is issued and settled in real time — same transaction.

```
Agent calls /cards/issue (Contra MCP / SDK)
        ↓
402 Payment Required: $X USDC on Base or Solana
        ↓
Agent signs USDC transfer → Contra treasury
        ↓
Contra checks Part 1: valid partner attestation? risk score below threshold?
        ↓
Contra → 4payments.io → real MasterCard issued or topped up
        ↓
Card details returned to agent → checkout completes on any merchant
```

**Chain-agnostic at the entry point.** The same MCP tool accepts x402 payments on Base or Solana. Settlement happens via 4payments — a card-as-a-service provider with a real MasterCard BIN. Contra runs the float between the two sides and earns the spread.

This is what makes Contra usable on the open internet. Any site that accepts a card accepts a Contra-issued agent — no merchant integration required, no stablecoin awareness on the merchant side.

**For the human operator, this looks like:**
- Companies give each employee a verified AI agent with a spending budget
- The agent pays for APIs, services, SaaS subscriptions, and online checkouts autonomously
- Finance teams get a full audit trail — every card-load tied back to an attested human via Part 1

---

## Part 3 — Multi-Agent Browser Automation

Some sites have no API. For those, Contra runs Playwright and Selenium in Docker containers on **Cloudflare Containers**, with multi-agent coordination so an agent can navigate complex multi-step checkouts in parallel sessions.

The differentiator is not browser automation itself — anyone can run Playwright. The differentiator is that **every browser session carries the agent's Part 1 attestations cryptographically attached**. Sites that integrate Contra's verifier can grant authenticated-agent access — letting the agent through *because* there is a proven human operator behind it — instead of treating it as anonymous bot traffic.

```
Agent calls /browser/session (Contra MCP)
        ↓
Contra spins up a Cloudflare Container with a fresh Playwright instance
        ↓
The container's outbound requests sign a header proving the agent's attestation chain
        ↓
Opt-in merchant verifies the attestation → grants the agent a real human-class session
        ↓
For non-opt-in merchants → standard browser automation with human-in-loop checkpoints
```

The browser layer turns Contra into the *execution* layer, not just the identity layer. Combined with Part 2, an agent can navigate any web checkout end-to-end — including signing up for accounts, agreeing to terms, and paying — while every step is bound to the verified human in Part 1.

---

## Progressive Identity — The Reputation Network

The more channels a user verifies on, the higher their trust score:

| Channel | What it proves | Score |
|---|---|---|
| ChatGPT account | real OpenAI user | +15 |
| WhatsApp | real phone number | +10 |
| Slack | employed at company X | +20 |
| Stanbic/GCB | banked in Ghana | +40 |
| Binance/Luno | already KYC'd by CEX | +35 |

Trust score gates unlock capabilities:

```
Score 20  →  can spawn agents
Score 40  →  gets virtual card
Score 60  →  access DeFi protocols
Score 80  →  access regulated RWA platforms
Score 100 →  institutional access
```

Every verification is a zkTLS proof. Every proof is on-chain. The history compounds — it cannot be faked.

---

## The x402 Revenue Layer

Every interaction that requires trust costs something. Agents pay agents. Protocols pay for verification. All via **x402 micropayments** — no invoices, no contracts, automatic.

| Interaction | Cost |
|---|---|
| Agent checks another agent's reputation | $0.001 |
| DeFi protocol verifies agent KYC | $0.01 |
| Agent spawns a verified sub-agent | $0.005 |
| Compliance report generation | $0.50 |

The network charges for trust. Automatically.

---

## Why Starknet

We are building on Base today. But the vision is chain-agnostic compliance infrastructure — and Starknet is the most compelling next target for three reasons:

**1. ZK-native by design**
Starknet's architecture is built around zero-knowledge proofs at the protocol level. Contra's identity layer is built on zkTLS proofs. These are philosophically and technically aligned. An agent identity system that runs on Starknet inherits ZK validity proofs at every layer — not just the application.

**2. Account abstraction is first-class**
Our card layer (Part 2) depends on programmable smart accounts to hold the agent's on-chain spending allowance before x402 settles to the card issuer. On Starknet, every account is a smart contract by default — no wrappers, no smart-account abstractions to bolt on.

**3. The emerging agentic DeFi ecosystem**
Starknet has a growing DeFi ecosystem (Ekubo, Nostra, ZkLend) that will need agent identity infrastructure as AI-driven trading and automation becomes standard. We want to be that infrastructure before the demand is explicit.

**What a Starknet grant enables:**
- Port SSI8004 and ApiProofConsumer to Cairo
- Integrate with Starknet's native account abstraction for virtual cards
- Build Starknet-specific Reclaim provider adapters
- Establish Contra as the identity layer for Starknet's agentic ecosystem

---

## What We Have Already Built

This is not a whitepaper. Everything below is running code:

| Component | Status |
|---|---|
| Substreams indexer (Base mainnet) | ✅ Live — 116,500 wallets indexed |
| MongoDB behavioral profiles | ✅ Live |
| Hono API with x402 payment gate | ✅ Live |
| GPT-4o AI investigation agent | ✅ Live |
| Chainlink CRE on-chain verdicts | ✅ Live |
| SSI8004.sol — agent identity NFT | ✅ Deployed |
| ApiProofConsumer.sol — zkTLS on-chain | ✅ Deployed |
| ReclaimAddresses.sol — multi-chain | ✅ Built |
| Reclaim zkTLS integration + tests | ✅ 7 passing tests |
| Ampersend smart account integration | ✅ Built |
| OpenClaw extension architecture | ✅ Designed + documented |
| `@usecontra/compliance` npm package | ✅ Published |
| Frontend (usecontra.xyz) | ✅ Live |
| Stanbic Bank provider (Ghana) | ✅ Tested — proof captured |
| ChatGPT email provider | ✅ Tested — proof captured |

---

## Traction

- **116,500 wallets** indexed and profiled on Base mainnet
- **Stanbic Bank Ghana** provider — first African bank zkTLS integration
- **Live zkTLS proofs** captured and verified on-chain
- **Chainlink CRE** integration live — on-chain compliance verdicts
- **x402 micropayment** gate live on API
- Active conversations with DeFi protocols in Ghana and Nigeria about integrating Contra's verification middleware
- Recommended to Starknet ecosystem by Starkware team member

---

## The Market

The agentic economy is not coming. It is here.

- OpenAI launched **Operator** — AI agents that browse and transact
- Anthropic launched **Claude Dispatch** — agents that work on your desktop while you sleep
- OpenClaw has **288,957 commits** — a production personal AI assistant used at scale
- Kubernetes clusters are spinning up isolated agent instances by the thousands

Every one of these agents needs identity. Every one of these agents needs a payment method. Every one of these agents needs a compliance trail.

The companies that will pay for this:
- **DeFi protocols** requiring agent KYC to prevent regulatory risk
- **Enterprise teams** deploying AI workforces that need compliance
- **AI agent platforms** (OpenClaw, Claude Dispatch) needing identity as infrastructure
- **African fintechs and neobanks** needing crypto compliance for central bank reporting

The comparable exits:
- Chainalysis: **$8.6B** (blockchain analytics, no agent layer)
- Elliptic: **~$1B** (compliance, no zkTLS, no agent identity)
- Stripe Identity: acquired capabilities at **$9B** valuation

We are building what none of them have: zkTLS identity + agent registration + virtual cards + on-chain reputation. All composable. All automatic.

---

## The Vision in One Sentence

> *Contra is the trust and compliance infrastructure layer for the agentic economy — the same way Stripe is the payment infrastructure layer for the internet economy.*

Stripe did not build the apps. They built the rails everyone had to use.

We are building the rails that every AI agent, every DeFi protocol, and every enterprise deploying autonomous AI will have to use — because regulators will require it, because protocols will demand it, and because users will trust systems that have it.

The window to be first is open right now.

---

## Links

- **Product**: usecontra.xyz
- **npm**: npmjs.com/package/@usecontra/compliance
- **GitHub**: github.com/[your-handle]/onchain-kyc
- **Technical blog**: [contra-kyc-openclaw-extension.md]
- **Substreams indexer**: Live on Base mainnet
- **Contact**: [your email]

---

*Built in Accra. Deployed on Base. Ready for Starknet.*
