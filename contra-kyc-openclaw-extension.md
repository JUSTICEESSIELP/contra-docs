# Building the `contra-kyc` OpenClaw Extension
### How to wire zkTLS identity, on-chain agent registration, and virtual credit cards into every OpenClaw agent — automatically

---

## Introduction: Why Agent Identity Matters

AI agents are no longer demos. They sit in Slack channels, respond to WhatsApp messages, spawn sub-agents to run research, and increasingly — touch real money.

The problem is nobody knows who is behind them.

If an AI agent calls a DeFi protocol, that protocol cannot answer:
- Is there a real human behind this agent?
- Where are they from?
- Are they sanctioned?
- Can they be held accountable?

Regulators are starting to ask these questions. The answer does not exist yet.

**Contra solves this.** And the entry point is an OpenClaw extension.

OpenClaw is a personal AI assistant framework — open source, self-hosted, connecting to WhatsApp, Slack, Discord, Telegram and more, with a full sub-agent system. Every OpenClaw instance that installs `contra-kyc` gets:

- A verified on-chain identity (SSI8004 NFT) tied to a real human
- A virtual credit card (Ampersend smart account) per agent
- A trust score that compounds over time
- Automatic KYC for every sub-agent spawned
- x402 pay-per-check reputation API for DeFi protocols

This post walks through building the extension from scratch.

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    OpenClaw Instance                     │
│                                                          │
│  ┌──────────────┐    ┌──────────────────────────────┐   │
│  │   Channels   │    │       contra-kyc Extension    │   │
│  │  WhatsApp    │    │                              │   │
│  │  Slack       │───▶│  1. zkTLS verify (onboard)   │   │
│  │  Discord     │    │  2. SSI8004 register agent   │   │
│  │  Telegram    │    │  3. Deploy virtual card      │   │
│  └──────────────┘    │  4. Hook subagent-spawn      │   │
│                      │  5. x402 reputation checks   │   │
│  ┌──────────────┐    └──────────────┬───────────────┘   │
│  │  Sub-agents  │                   │                    │
│  │  agent A  ───┼───────────────────┤ auto-register      │
│  │  agent B  ───┼───────────────────┤ child identity     │
│  │  agent C  ───┼───────────────────┘                    │
│  └──────────────┘                                        │
└─────────────────────────────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────┐
│                    Contra Protocol (Base)                 │
│                                                          │
│  ApiProofConsumer  →  verifies Reclaim zkTLS proof       │
│  SSI8004           →  mints agentId NFT                  │
│  Ampersend         →  deploys virtual card               │
│  Contra AI         →  risk scores + reputation           │
│  Substreams        →  indexes all on-chain activity      │
│  Chainlink CRE     →  writes compliance verdict          │
└─────────────────────────────────────────────────────────┘
```

---

## The Identity Tree

Every OpenClaw instance maps to a node in an on-chain identity tree:

```
Company Root (agentId = 0)
    ├── Alice/HR (agentId = 1)
    │       ├── Alice's research agent (agentId = 3)
    │       └── Alice's scheduler agent (agentId = 4)
    ├── Bob/Finance (agentId = 2)
    │       └── Bob's reporting agent (agentId = 5)
    └── Carol/Dev (agentId = 6)
            ├── Carol's code reviewer (agentId = 7)
            └── Carol's deployment agent (agentId = 8)
```

Every node is:
- An ERC-721 NFT on Base
- Linked to its parent
- Inheriting the parent's KYC status
- Holding its own virtual card
- Building its own reputation score

---

## Extension Package Structure

```
extensions/contra-kyc/
├── index.ts                    # definePluginEntry — main entry
├── openclaw.plugin.json        # manifest
├── package.json
├── src/
│   ├── kyc-flow.ts            # Reclaim zkTLS verification
│   ├── identity.ts            # SSI8004 on-chain registration
│   ├── wallet.ts              # Ampersend virtual card
│   ├── reputation.ts          # trust score + x402 checks
│   ├── tools.ts               # /verify /reputation /pay /balance
│   ├── hooks.ts               # subagent-spawn lifecycle hook
│   ├── http.ts                # Reclaim OAuth callback route
│   └── config.ts              # extension config schema
└── tsconfig.json
```

---

## Step 1 — The Manifest

```json
// openclaw.plugin.json
{
  "id": "contra-kyc",
  "name": "Contra KYC",
  "description": "zkTLS identity verification, on-chain agent registration, and virtual credit cards for OpenClaw agents",
  "version": "1.0.0",
  "providerAuthChoices": [
    {
      "provider": "contra",
      "method": "oauth",
      "choiceId": "contra-zktls",
      "choiceLabel": "Verify with Contra (zkTLS)",
      "choiceHint": "Prove your identity without sharing credentials",
      "groupId": "contra",
      "groupLabel": "Contra KYC",
      "groupHint": "On-chain agent identity"
    }
  ],
  "configSchema": {
    "type": "object",
    "additionalProperties": false,
    "properties": {
      "rpcUrl": {
        "type": "string",
        "description": "Base mainnet RPC URL"
      },
      "chain": {
        "type": "string",
        "enum": ["base", "base-sepolia"],
        "default": "base"
      },
      "minTrustScore": {
        "type": "number",
        "default": 20,
        "description": "Minimum trust score required to spawn agents"
      }
    }
  }
}
```

---

## Step 2 — The Entry Point

```typescript
// extensions/contra-kyc/index.ts
import { definePluginEntry } from "openclaw/plugin-sdk/plugin-entry";
import { buildKYCVerifyTool } from "./src/tools.js";
import { buildReputationTool } from "./src/tools.js";
import { buildPayTool } from "./src/tools.js";
import { buildBalanceTool } from "./src/tools.js";
import { registerSubagentSpawnHook } from "./src/hooks.js";
import { handleReclaimCallback } from "./src/http.js";
import { contraConfigSchema } from "./src/config.js";

export default definePluginEntry({
  id: "contra-kyc",
  name: "Contra KYC",
  description: "zkTLS identity + virtual card for every OpenClaw agent",

  register(api) {
    // Tools exposed to the agent
    api.registerTool(buildKYCVerifyTool())       // /verify — run zkTLS proof
    api.registerTool(buildReputationTool())       // /reputation — check another agent
    api.registerTool(buildPayTool())              // /pay — spend from virtual card
    api.registerTool(buildBalanceTool())          // /balance — check card balance

    // Lifecycle hook — fires every time a sub-agent spawns
    api.registerHook("subagent:spawn", registerSubagentSpawnHook)

    // HTTP route — Reclaim OAuth returns here after proof
    api.registerHttpRoute("POST", "/contra/callback", handleReclaimCallback)

    // Init — runs once on extension load
    api.onInit(async (ctx) => {
      const agentId = ctx.config.get("contra.agentId")
      if (!agentId) {
        ctx.log.info("contra-kyc: no identity found. Run /verify to get started.")
      } else {
        ctx.log.info(`contra-kyc: identity loaded. agentId=${agentId}`)
      }
    })
  },
})
```

---

## Step 3 — The zkTLS Verification Flow

This is the core. When a user runs `/verify`, we initiate a Reclaim proof request. The user completes the flow on their phone. The proof comes back, gets verified on-chain, and the identity is registered.

```typescript
// src/kyc-flow.ts
import { ReclaimProofRequest } from "@reclaimprotocol/js-sdk";
import type { Proof } from "@reclaimprotocol/js-sdk";

const APP_ID     = "0x2DA808107C3a3205a05Df8f8e2b0fD31Dad48d51";
const APP_SECRET = process.env.CONTRA_RECLAIM_SECRET!;

export type VerificationChannel =
  | "chatgpt"      // proves OpenAI account — provider: 56c71aaf-8346-48a9-9f4a-69d42b066e94
  | "whatsapp"     // proves phone number
  | "slack"        // proves work email + company
  | "discord"      // proves community presence
  | "stanbic"      // proves banked in Ghana
  | "binance"      // inherits Binance KYC
  | "luno"         // inherits Luno KYC

// Trust score weights per channel
export const CHANNEL_TRUST_WEIGHTS: Record<VerificationChannel, number> = {
  chatgpt:  15,
  whatsapp: 10,
  slack:    20,
  discord:  10,
  stanbic:  40,
  binance:  35,
  luno:     35,
}

// Provider IDs on Reclaim
const PROVIDER_IDS: Record<VerificationChannel, string> = {
  chatgpt:  "56c71aaf-8346-48a9-9f4a-69d42b066e94",
  whatsapp: "...",  // add provider IDs as you build them
  slack:    "...",
  discord:  "...",
  stanbic:  "5e90645c-4a3f-49f0-9c3b-417133c10876",
  binance:  "...",
  luno:     "...",
}

export async function initiateVerification(
  channel: VerificationChannel
): Promise<{ requestUrl: string; statusUrl: string; sessionId: string }> {
  const providerId = PROVIDER_IDS[channel];

  const request = await ReclaimProofRequest.init(APP_ID, APP_SECRET, providerId);

  // Callback points back to our extension HTTP route
  request.setAppCallbackUrl(`${process.env.CONTRA_BASE_URL}/contra/callback`);

  const requestUrl  = await request.getRequestUrl();
  const statusUrl   = request.getStatusUrl();
  const sessionId   = request.getSessionId();

  return { requestUrl, statusUrl, sessionId };
}

export async function waitForProof(
  request: ReclaimProofRequest
): Promise<Proof> {
  return new Promise((resolve, reject) => {
    request.startSession({
      onSuccess: (proof) => resolve(proof as Proof),
      onError:   (err)   => reject(err),
    });
  });
}

export function extractProofFields(proof: Proof): {
  email?:    string;
  geo?:      string;
  proofId:   string;
  witness:   string;
  signature: string;
} {
  const params   = proof.claimInfo?.context
    ? JSON.parse(proof.claimInfo.context)?.extractedParameters
    : {};

  return {
    email:     params?.email,
    geo:       params?.DYNAMIC_GEO,
    proofId:   "0x" + proof.identifier,
    witness:   proof.witnessAddresses?.[0] ?? "",
    signature: proof.signatures?.[0] ?? "",
  };
}
```

---

## Step 4 — On-Chain Identity Registration

After the proof is verified, we register the agent on SSI8004 and submit the proof to ApiProofConsumer.

```typescript
// src/identity.ts
import { ethers } from "ethers";
import { ReclaimAddresses } from "contra-kyc/contracts";

// Contract ABIs (simplified)
const SSI8004_ABI = [
  "function registerAgent(string salt) returns (uint256 agentId, address identity)",
  "function registerSubAgent(uint256 parentId, address wallet, string salt) returns (uint256 agentId, address identity)",
  "function isAgentVerified(uint256 agentId) view returns (bool)",
  "function registerCountry(uint256 agentId, uint16 country) external",
  "function setMetadata(uint256 agentId, string key, bytes value) external",
];

const API_PROOF_CONSUMER_ABI = [
  "function submitProof(tuple(tuple(string provider, string parameters, string context) claimInfo, tuple(tuple(bytes32 identifier, address owner, uint32 timestampS, uint32 epoch) claim, bytes[] signatures) signedClaim) proof) external",
  "function isVerified(bytes32 identifier) view returns (bool)",
];

// Deployed contract addresses on Base mainnet
const CONTRACTS = {
  ssi8004:          "0x...", // your deployed SSI8004
  apiProofConsumer: "0x...", // your deployed ApiProofConsumer
  reclaimVerifier:  ReclaimAddresses.BASE,
};

// ISO 3166 country codes for DYNAMIC_GEO
const GEO_TO_COUNTRY: Record<string, number> = {
  GH: 233,  // Ghana
  NG: 234,  // Nigeria
  KE: 254,  // Kenya
  ZA: 27,   // South Africa
  US: 1,
  GB: 44,
  // ... add more
};

export async function registerAgentOnChain(opts: {
  wallet:   ethers.Signer;
  proof:    any;
  email?:   string;
  geo?:     string;
  channel:  string;
  parentId?: number;
}): Promise<{ agentId: number; identityAddress: string }> {
  const { wallet, proof, email, geo, channel, parentId } = opts;

  const ssi8004 = new ethers.Contract(CONTRACTS.ssi8004, SSI8004_ABI, wallet);
  const consumer = new ethers.Contract(CONTRACTS.apiProofConsumer, API_PROOF_CONSUMER_ABI, wallet);

  // 1. Submit proof on-chain (verifies zkTLS)
  const proofTx = await consumer.submitProof(proof);
  await proofTx.wait();

  // 2. Register agent or sub-agent
  let agentId: number;
  let identityAddress: string;

  const salt = `contra_${channel}_${Date.now()}`;

  if (parentId !== undefined) {
    const tx = await ssi8004.registerSubAgent(parentId, await wallet.getAddress(), salt);
    const receipt = await tx.wait();
    agentId = receipt.events[0].args.agentId.toNumber();
    identityAddress = receipt.events[0].args.identityAddress;
  } else {
    const tx = await ssi8004.registerAgent(salt);
    const receipt = await tx.wait();
    agentId = receipt.events[0].args.agentId.toNumber();
    identityAddress = receipt.events[0].args.identityAddress;
  }

  // 3. Register country from DYNAMIC_GEO
  if (geo && GEO_TO_COUNTRY[geo]) {
    const countryTx = await ssi8004.registerCountry(agentId, GEO_TO_COUNTRY[geo]);
    await countryTx.wait();
  }

  // 4. Store proof metadata on agent
  if (email) {
    await ssi8004.setMetadata(agentId, "verifiedEmail", ethers.toUtf8Bytes(email));
  }
  await ssi8004.setMetadata(agentId, "verifiedChannel", ethers.toUtf8Bytes(channel));
  await ssi8004.setMetadata(agentId, "verifiedGeo", ethers.toUtf8Bytes(geo ?? ""));

  return { agentId, identityAddress };
}
```

---

## Step 5 — The Subagent Spawn Hook

This is the most important part. Every time OpenClaw spawns a sub-agent, this hook fires automatically. No developer action required.

```typescript
// src/hooks.ts
import type { SpawnSubagentParams } from "openclaw/plugin-sdk";
import { registerAgentOnChain } from "./identity.js";
import { getWalletForSession } from "./wallet.js";

export async function registerSubagentSpawnHook(
  params: SpawnSubagentParams,
  ctx: any
): Promise<void> {
  try {
    const parentAgentId = ctx.config.get("contra.agentId");
    if (!parentAgentId) {
      ctx.log.warn("contra-kyc: parent has no agentId — skipping sub-agent registration");
      return;
    }

    // Generate a fresh wallet for this sub-agent
    const subAgentWallet = getWalletForSession(params.agentId ?? "default");

    // Register on-chain under parent
    const { agentId } = await registerAgentOnChain({
      wallet:   subAgentWallet,
      proof:    null, // sub-agents inherit parent proof
      channel:  "subagent",
      parentId: parentAgentId,
    });

    // Store sub-agent identity in session config
    ctx.config.set(`contra.subagents.${params.agentId}`, {
      agentId,
      wallet: await subAgentWallet.getAddress(),
      spawnedAt: Date.now(),
      task: params.task,
    });

    ctx.log.info(
      `contra-kyc: sub-agent registered. agentId=${agentId} task="${params.task?.slice(0, 40)}"`
    );
  } catch (err) {
    ctx.log.error(`contra-kyc: sub-agent registration failed: ${err}`);
    // Non-blocking — don't break the spawn
  }
}
```

---

## Step 6 — The HTTP Callback Route

When a user completes the Reclaim proof on their phone, Reclaim POSTs the proof to this route.

```typescript
// src/http.ts
import type { Request, Response } from "express";
import { registerAgentOnChain } from "./identity.js";
import { deployVirtualCard } from "./wallet.js";
import { extractProofFields } from "./kyc-flow.js";
import { computeTrustScore } from "./reputation.js";

// In-flight sessions waiting for proof
const pendingSessions = new Map<string, {
  resolve: (proof: any) => void;
  channel: string;
  agentId?: string;
}>();

export function registerPendingSession(
  sessionId: string,
  channel: string,
  resolve: (proof: any) => void,
  agentId?: string
) {
  pendingSessions.set(sessionId, { resolve, channel, agentId });
}

export async function handleReclaimCallback(
  req: Request,
  res: Response,
  ctx: any
): Promise<void> {
  try {
    const { proof, sessionId } = req.body;

    if (!proof || !sessionId) {
      res.status(400).json({ error: "missing proof or sessionId" });
      return;
    }

    const pending = pendingSessions.get(sessionId);
    if (!pending) {
      res.status(404).json({ error: "session not found" });
      return;
    }

    pendingSessions.delete(sessionId);

    const { email, geo, proofId } = extractProofFields(proof);
    const wallet = ctx.getAgentWallet();

    // Register identity on-chain
    const { agentId, identityAddress } = await registerAgentOnChain({
      wallet,
      proof,
      email,
      geo,
      channel: pending.channel,
    });

    // Deploy virtual card
    const card = await deployVirtualCard({ wallet, agentId });

    // Update trust score
    const trustScore = await computeTrustScore(agentId, pending.channel);

    // Store in config
    ctx.config.set("contra.agentId", agentId);
    ctx.config.set("contra.identityAddress", identityAddress);
    ctx.config.set("contra.virtualCard", card.address);
    ctx.config.set("contra.trustScore", trustScore);
    ctx.config.set(`contra.verifications.${pending.channel}`, {
      proofId,
      email,
      geo,
      verifiedAt: Date.now(),
    });

    // Resolve the waiting promise in the tool
    pending.resolve({ agentId, identityAddress, card, trustScore });

    res.json({ success: true, agentId, trustScore });
  } catch (err) {
    ctx.log.error(`contra-kyc callback error: ${err}`);
    res.status(500).json({ error: "verification failed" });
  }
}
```

---

## Step 7 — The Tools

```typescript
// src/tools.ts
import type { AnyAgentTool } from "openclaw/plugin-sdk";
import { initiateVerification } from "./kyc-flow.js";
import { registerPendingSession } from "./http.js";
import { getReputation } from "./reputation.js";
import { getBalance, sendPayment } from "./wallet.js";
import { CHANNEL_TRUST_WEIGHTS } from "./kyc-flow.js";

// /verify — start zkTLS proof flow
export function buildKYCVerifyTool(): AnyAgentTool {
  return {
    name:        "contra_verify",
    description: "Verify your identity via zkTLS. Prove you own an account without sharing credentials.",
    inputSchema: {
      type: "object",
      properties: {
        channel: {
          type:        "string",
          enum:        ["chatgpt", "whatsapp", "slack", "discord", "stanbic", "binance", "luno"],
          description: "Which account to verify with",
        },
      },
      required: ["channel"],
    },
    async execute({ channel }, ctx) {
      const existingId = ctx.config.get("contra.agentId");
      const alreadyVerified = ctx.config.get(`contra.verifications.${channel}`);

      if (alreadyVerified) {
        return `Already verified on ${channel}. Trust score: ${ctx.config.get("contra.trustScore")}`;
      }

      const { requestUrl, sessionId } = await initiateVerification(channel);

      // Wait for proof to come back via HTTP callback
      const result = await new Promise((resolve) => {
        registerPendingSession(sessionId, channel, resolve);
      });

      const { agentId, trustScore } = result as any;

      return [
        `✓ Identity verified on ${channel}`,
        `agentId: ${agentId}`,
        `Trust score: ${trustScore}/100`,
        `Weight added: +${CHANNEL_TRUST_WEIGHTS[channel as keyof typeof CHANNEL_TRUST_WEIGHTS]}`,
        existingId ? "Identity enriched with new channel." : "New identity created.",
        `\nScan to verify: ${requestUrl}`,
      ].join("\n");
    },
  };
}

// /reputation — check another agent's reputation
export function buildReputationTool(): AnyAgentTool {
  return {
    name:        "contra_reputation",
    description: "Check the reputation and trust score of an agent before interacting.",
    inputSchema: {
      type: "object",
      properties: {
        agentAddress: {
          type:        "string",
          description: "Wallet address or agentId of the agent to check",
        },
      },
      required: ["agentAddress"],
    },
    async execute({ agentAddress }, ctx) {
      // x402 micropayment charged automatically by middleware
      const rep = await getReputation(agentAddress);

      return [
        `Agent: ${agentAddress}`,
        `Trust Score:  ${rep.trustScore}/100`,
        `KYC Verified: ${rep.isVerified ? "✓ Yes" : "✗ No"}`,
        `Country:      ${rep.country ?? "unknown"}`,
        `Channels:     ${rep.verifiedChannels.join(", ")}`,
        `On-chain age: ${rep.ageDays} days`,
        `Risk level:   ${rep.riskLevel}`,
        `Recommendation: ${rep.trustScore >= 60 ? "✓ Safe to interact" : "⚠ Proceed with caution"}`,
      ].join("\n");
    },
  };
}

// /pay — spend from virtual card
export function buildPayTool(): AnyAgentTool {
  return {
    name:        "contra_pay",
    description: "Send a payment from your agent's virtual card.",
    inputSchema: {
      type: "object",
      properties: {
        to:     { type: "string", description: "Recipient address" },
        amount: { type: "string", description: "Amount in USDC" },
        reason: { type: "string", description: "Payment reason" },
      },
      required: ["to", "amount"],
    },
    async execute({ to, amount, reason }, ctx) {
      const cardAddress = ctx.config.get("contra.virtualCard");
      if (!cardAddress) {
        return "No virtual card found. Run /verify first.";
      }
      const tx = await sendPayment({ from: cardAddress, to, amount, reason });
      return `Payment sent. tx: ${tx.hash}\nAmount: ${amount} USDC → ${to}`;
    },
  };
}

// /balance — check virtual card balance
export function buildBalanceTool(): AnyAgentTool {
  return {
    name:        "contra_balance",
    description: "Check your agent's virtual card balance.",
    inputSchema: { type: "object", properties: {} },
    async execute(_, ctx) {
      const cardAddress = ctx.config.get("contra.virtualCard");
      if (!cardAddress) return "No virtual card found.";
      const balance = await getBalance(cardAddress);
      return `Virtual card balance: ${balance} USDC\nCard address: ${cardAddress}`;
    },
  };
}
```

---

## Step 8 — The Virtual Card (Ampersend)

```typescript
// src/wallet.ts
import { ethers } from "ethers";

const AMPERSEND_FACTORY_ABI = [
  "function deploySmartAccount(address owner, uint256 agentId) returns (address account)",
  "function getSmartAccount(address owner) view returns (address account)",
];

const AMPERSEND_ACCOUNT_ABI = [
  "function execute(address to, uint256 value, bytes data) external",
  "function getBalance(address token) view returns (uint256)",
];

const USDC_ADDRESS = "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913"; // Base mainnet USDC

export async function deployVirtualCard(opts: {
  wallet: ethers.Signer;
  agentId: number;
}): Promise<{ address: string }> {
  const { wallet, agentId } = opts;
  const factory = new ethers.Contract(
    process.env.AMPERSEND_FACTORY!,
    AMPERSEND_FACTORY_ABI,
    wallet
  );

  const tx = await factory.deploySmartAccount(await wallet.getAddress(), agentId);
  const receipt = await tx.wait();
  const address = receipt.events[0].args.account;

  return { address };
}

export async function getBalance(cardAddress: string): Promise<string> {
  const provider = new ethers.JsonRpcProvider(process.env.BASE_RPC_URL);
  const account  = new ethers.Contract(cardAddress, AMPERSEND_ACCOUNT_ABI, provider);
  const raw      = await account.getBalance(USDC_ADDRESS);
  return ethers.formatUnits(raw, 6); // USDC has 6 decimals
}

export async function sendPayment(opts: {
  from:    string;
  to:      string;
  amount:  string;
  reason?: string;
}): Promise<{ hash: string }> {
  const provider = new ethers.JsonRpcProvider(process.env.BASE_RPC_URL);
  const wallet   = new ethers.Wallet(process.env.AGENT_PRIVATE_KEY!, provider);
  const account  = new ethers.Contract(opts.from, AMPERSEND_ACCOUNT_ABI, wallet);

  const usdc   = new ethers.Interface(["function transfer(address to, uint256 amount)"]);
  const data   = usdc.encodeFunctionData("transfer", [
    opts.to,
    ethers.parseUnits(opts.amount, 6),
  ]);

  const tx = await account.execute(USDC_ADDRESS, 0, data);
  return { hash: tx.hash };
}

// Generate deterministic wallet per session
export function getWalletForSession(sessionId: string): ethers.Wallet {
  const seed       = ethers.keccak256(ethers.toUtf8Bytes(`contra_${sessionId}`));
  const privateKey = seed.slice(0, 66); // 32 bytes
  return new ethers.Wallet(privateKey);
}
```

---

## Step 9 — Progressive Trust Scoring

The more channels a user verifies on, the higher their trust score. The score unlocks capabilities.

```typescript
// src/reputation.ts
import { ethers } from "ethers";
import { CHANNEL_TRUST_WEIGHTS } from "./kyc-flow.js";

export const TRUST_GATES = {
  BASIC_AGENTS:     20,   // can spawn agents
  VIRTUAL_CARD:     40,   // gets virtual card
  DEFI_ACCESS:      60,   // can interact with DeFi protocols
  RWA_PLATFORMS:    80,   // regulated asset platforms
  INSTITUTIONAL:    100,  // full access
} as const;

export async function computeTrustScore(
  agentId: number,
  newChannel: string
): Promise<number> {
  const provider   = new ethers.JsonRpcProvider(process.env.BASE_RPC_URL);
  const ssi8004    = new ethers.Contract(
    process.env.SSI8004_ADDRESS!,
    ["function getMetadata(uint256 agentId, string key) view returns (bytes)"],
    provider
  );

  // Get existing verifications from on-chain metadata
  let score = 0;
  for (const [channel, weight] of Object.entries(CHANNEL_TRUST_WEIGHTS)) {
    try {
      const meta = await ssi8004.getMetadata(agentId, `verifiedChannel_${channel}`);
      if (meta && meta !== "0x") score += weight;
    } catch { /* not verified on this channel */ }
  }

  // Add new channel
  score += CHANNEL_TRUST_WEIGHTS[newChannel as keyof typeof CHANNEL_TRUST_WEIGHTS] ?? 0;

  return Math.min(score, 100);
}

export async function getReputation(agentAddress: string): Promise<{
  trustScore:       number;
  isVerified:       boolean;
  country:          string | null;
  verifiedChannels: string[];
  ageDays:          number;
  riskLevel:        "low" | "medium" | "high";
}> {
  // Call Contra API (x402 gated — costs micropayment per check)
  const response = await fetch(
    `${process.env.CONTRA_API_URL}/kyc/${agentAddress}/risk`,
    {
      headers: {
        "X-402-Payment": await generateX402Payment(),
        "Content-Type": "application/json",
      },
    }
  );

  const data = await response.json();
  return {
    trustScore:       data.trustScore,
    isVerified:       data.kycVerified,
    country:          data.country,
    verifiedChannels: data.verifiedChannels ?? [],
    ageDays:          data.walletAgeDays,
    riskLevel:        data.riskLevel,
  };
}

async function generateX402Payment(): Promise<string> {
  // Generates a signed x402 micropayment header
  // charged from the agent's virtual card automatically
  const wallet = new ethers.Wallet(process.env.AGENT_PRIVATE_KEY!);
  const sig    = await wallet.signMessage(`contra-check-${Date.now()}`);
  return sig;
}
```

---

## Step 10 — Kubernetes Deployment

Bake the extension into your Docker image so every pod is KYC-ready by default.

```dockerfile
# Dockerfile
FROM node:24-alpine

# Install OpenClaw
RUN npm install -g openclaw@latest

# Install Contra KYC extension
RUN openclaw extension install contra-kyc

# Set extension config
ENV CONTRA_RECLAIM_SECRET=""
ENV BASE_RPC_URL=""
ENV SSI8004_ADDRESS=""
ENV AMPERSEND_FACTORY=""
ENV CONTRA_API_URL="https://api.usecontra.xyz"
ENV CONTRA_BASE_URL=""

# Init script — runs on pod startup
COPY init-contra.sh /init-contra.sh
RUN chmod +x /init-contra.sh

ENTRYPOINT ["/init-contra.sh"]
```

```bash
#!/bin/sh
# init-contra.sh — runs on every pod startup

echo "Checking Contra KYC status..."

AGENT_ID=$(openclaw config get contra.agentId 2>/dev/null)

if [ -z "$AGENT_ID" ]; then
  echo "No identity found. Starting verification..."
  # Trigger verification flow — sends QR code to operator
  openclaw run "Please run /verify with channel=chatgpt to set up your agent identity"
else
  echo "Identity loaded: agentId=$AGENT_ID"
fi

# Start OpenClaw
exec openclaw start --daemon
```

For a company deploying 100 pods (100 employees):

```yaml
# kubernetes/openclaw-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: openclaw-agents
spec:
  replicas: 100
  template:
    spec:
      containers:
      - name: openclaw
        image: yourcompany/openclaw-contra:latest
        env:
        - name: CONTRA_RECLAIM_SECRET
          valueFrom:
            secretKeyRef:
              name: contra-secrets
              key: reclaim-secret
        - name: BASE_RPC_URL
          valueFrom:
            secretKeyRef:
              name: contra-secrets
              key: rpc-url
```

100 pods. 100 verified agents. One Helm install.

---

## Step 11 — DeFi Protocol Integration

Any DeFi protocol can guard their system with one line:

```solidity
// In their smart contract
import { IContraVerifier } from "@contra/contracts/IContraVerifier.sol";

contract MyDeFiProtocol {
    IContraVerifier public immutable contra;

    constructor(address _contra) {
        contra = IContraVerifier(_contra);
    }

    modifier onlyVerifiedAgent() {
        require(
            contra.isAgentVerified(msg.sender),
            "Agent not KYC verified by Contra"
        );
        _;
    }

    modifier requiresTrustScore(uint8 minScore) {
        require(
            contra.getTrustScore(msg.sender) >= minScore,
            "Insufficient trust score"
        );
        _;
    }

    // Only KYC'd agents from Ghana can access
    modifier requiresJurisdiction(uint16 countryCode) {
        require(
            contra.getCountry(msg.sender) == countryCode,
            "Wrong jurisdiction"
        );
        _;
    }

    function deposit(uint256 amount)
        external
        onlyVerifiedAgent
        requiresTrustScore(60)
    {
        // DeFi logic here
        // Contra charged x402 fee automatically for the verification check
    }
}
```

In their backend API:

```typescript
import { contra } from "@contra/sdk";

app.use("/api/agent",
  contra.middleware({
    minScore:     60,
    jurisdiction: "GH",
    charge:       true,  // x402 micropayment per check
  }),
  agentRouter
);
```

One middleware. Full compliance.

---

## Step 12 — The package.json

```json
{
  "name": "@contra/openclaw-extension",
  "version": "1.0.0",
  "description": "Contra KYC extension for OpenClaw — zkTLS identity + virtual cards",
  "type": "module",
  "openclaw": {
    "extensions": ["./index.ts"]
  },
  "dependencies": {
    "@reclaimprotocol/js-sdk": "^4.15.2",
    "contra-kyc":              "latest",
    "ethers":                  "^6.0.0"
  },
  "devDependencies": {
    "typescript":              "^5.0.0",
    "@types/node":             "^20.0.0"
  },
  "scripts": {
    "build": "tsc",
    "test":  "vitest"
  }
}
```

---

## The Full User Journey

```
Day 0:
  openclaw skill install contra-kyc
  /verify channel=chatgpt
  → QR code appears
  → scan on phone → log into ChatGPT
  → proof captured → on-chain in 3 seconds
  → agentId minted → virtual card deployed
  → trust score: 15

Day 1:
  /verify channel=stanbic
  → log into Stanbic bank
  → bank account proven
  → trust score: 55  (+40)
  → virtual card limit increased

Day 3:
  /verify channel=slack
  → work email proven
  → company identity confirmed
  → trust score: 75  (+20)
  → DeFi protocol access unlocked

Day 7:
  Agent spawns 3 sub-agents for research tasks
  → all 3 auto-registered on SSI8004
  → all inherit trust score 75
  → all get child virtual cards

Week 2:
  DeFi protocol checks agent:
  contra.isAgentVerified(agentAddress) → true
  contra.getTrustScore(agentAddress)   → 75
  contra.getCountry(agentAddress)      → 233 (Ghana)
  → access granted
  → x402 fee charged: $0.001
```

---

## Conclusion

The `contra-kyc` OpenClaw extension turns every OpenClaw agent from an anonymous process into a legally attributable, financially capable, on-chain identity.

The key architectural decisions:
- **zkTLS as OAuth** — no passwords, no documents, no database of PII
- **Progressive identity** — each channel verification compounds trust score
- **Subagent hook** — identity propagates automatically down the tree
- **Virtual card per agent** — spending is traceable to a verified human
- **x402 per check** — the network charges for trust, automatically

The extension is also the foundation for abstracting OpenClaw and Claude Dispatch into a single SDK — one that gives any agent framework the same identity layer, the same virtual card, and the same compliance trail.

**You install it once. Every agent you ever spawn is covered.**

---

## Step 13 — Publishing to ClawHub

OpenClaw extensions are distributed through **ClawHub** (`clawhub.ai`) — OpenClaw's official package registry. There are three channels:

| Channel | Who uses it |
|---|---|
| `official` | OpenClaw core team only |
| `community` | Third-party developers — this is where `contra-kyc` lives |
| `private` | Internal enterprise deployments |

ClawHub indexes your `openclaw.plugin.json` manifest — it reads the `id`, `providers`, `capabilities`, and `hooks` to categorise and surface your extension in the registry.

### Publishing Steps

```bash
# 1. Build the extension
pnpm build

# 2. Run tests
pnpm test:extension contra-kyc

# 3. Publish to ClawHub as a community package
openclaw publish --channel community

# 4. Users install with one command
openclaw extension install contra-kyc
```

### What ClawHub Shows Users

Once published, `contra-kyc` appears in ClawHub with:
- **Verification tier** — we submit for `verified` status (source repo + commit provenance)
- **Capability tags** — `identity`, `kyc`, `payments`, `compliance`
- **Channel** — `community`
- **Hooks declared** — `subagent:spawn` so users know it hooks into agent lifecycle

### Kubernetes — Bake into the Image

For platform operators running OpenClaw at scale, the extension is baked directly into the Docker image so every pod is KYC-ready by default:

```dockerfile
FROM openclaw/base:latest

# Install contra-kyc from ClawHub at image build time
RUN openclaw extension install contra-kyc

# Every pod spun from this image has Contra KYC built in
# No per-pod configuration needed
```

One image build. Thousands of compliant pods.

### Enterprise Private Registry

For enterprises that want to run a private fork of the extension with custom providers or internal compliance rules:

```bash
# Publish to private channel
openclaw publish --channel private --registry https://your-internal-clawhub

# Install from private registry
openclaw extension install contra-kyc --registry https://your-internal-clawhub
```

This lets large organisations customise the extension (add internal SSO providers, custom trust score weights, internal compliance rules) while still using the same Contra on-chain identity infrastructure underneath.

---

*Built on Base. Powered by Reclaim Protocol. Verified by Contra.*

*Contra Protocol — KYC + KYA + KYT for the agentic economy.*
