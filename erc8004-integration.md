# ERC-8004 Integration — Contra KYC

## Overview

Contra integrates with the ERC-8004 (Trustless Agents) standard in two ways:

1. **Contra as a registered agent** — Contra itself is registered on the ERC-8004 Identity Registry so other agents can discover our compliance service.
2. **Contra as a reputation provider** — Contra posts compliance scores to the ERC-8004 Reputation Registry for agents it has assessed.

---

## Current State

### Contra's Own Registration

- **Registry:** Official ERC-8004 Identity Registry on Base Sepolia
- **Contract:** `0x8004A818BFB912233c491871b3d84c89A494BD9e`
- **Token ID:** 1736
- **Agent Card (IPFS):** `ipfs://QmXMfnXNT3tABbvDNuQ5w91Rvq6vbA3su4hmg7jjThsYbL`
- **Owner:** `0x20f42012533B17d8Df25Cf25D9797E327E59FCAb`
- **TX:** `0x562d1b3fb1dc9d36031302729cc685195fc13f339e9cf70dc096ffc3cbc3f0a2`

The agent card describes Contra's endpoints (REST API, NPM SDK) and capabilities (get_profile, check_risk, get_verdict). Any agent querying the registry can discover Contra and learn how to interact with it.

### Update Script

`scripts/update-agent-card.sh` automates updating the agent card:
1. Reads `agent-card.json` from the repo root
2. Uploads to Pinata IPFS → gets new CID
3. Calls `setAgentURI(tokenId, newIPFSUri)` on the Identity Registry

---

## ERC-8004 Architecture

### Three Registries

| Registry | Purpose | Contract (Base Sepolia) |
|----------|---------|------------------------|
| **Identity** | Agent discovery — ERC-721 NFTs with metadata URIs | `0x8004A818BFB912233c491871b3d84c89A494BD9e` |
| **Reputation** | Trust signals — feedback scores from third parties | `0x8004B663056A597Dffe9eCcC1965A193B7388713` |
| **Validation** | Third-party verification results | Coming soon (under discussion with TEE community) |

### Multi-Chain Deployments

ERC-8004 is deployed on many chains with deterministic addresses:

- **Mainnet Identity:** `0x8004A169FB4a3325136EB29fA0ceB6D2e539a432`
- **Mainnet Reputation:** `0x8004BAa17C55a88189AE136b182e5fdA19dE9b63`
- **Testnet Identity:** `0x8004A818BFB912233c491871b3d84c89A494BD9e`
- **Testnet Reputation:** `0x8004B663056A597Dffe9eCcC1965A193B7388713`

Supported chains: Ethereum, Base, Arbitrum, Optimism, Polygon, Scroll, Avalanche, BSC, Celo, Linea, Mantle, Monad, MegaETH, Gnosis, GOAT, Metis, Soneium, Taiko, XLayer, SKALE, Hedera, Arc.

---

## Contra's Role in the ERC-8004 Ecosystem

### What Contra Does

Contra is a **reputation provider**, not a registrar. The separation:

- **Agents register themselves** on the Identity Registry (they own their own NFT/identity)
- **Contra scores agents** and posts compliance feedback to the Reputation Registry

This is by design. Whoever calls `register()` owns the ERC-721 token. If Contra registered agents, Contra would own their identities — which is wrong. Agents should have sovereign identity.

### What Contra Does NOT Do

- Contra does not register agents on the Identity Registry (agents do this themselves)
- Contra does not manage agent metadata or agent cards for third parties
- Contra does not provide discoverability as a service (this is the Identity Registry's job)

---

## Planned Integration: Reputation Feedback

### How It Works

The Reputation Registry uses a signed fixed-point number system:

- `value`: `int128` (signed)
- `valueDecimals`: `uint8` (0–18)
- Example: `value=8500`, `valueDecimals=2` → `85.00`

Contra would call `giveFeedback(...)` to publish compliance scores:

```
giveFeedback(
  agentId: 1234,                    // agent's ERC-8004 token ID
  value: 8500,                       // compliance score (85.00)
  valueDecimals: 2,
  tag1: "kyc",                       // category
  tag2: "aml",                       // subcategory
  endpointURI: "https://api.usecontra.xyz",
  feedbackURI: "ipfs://...",         // optional detailed report
  feedbackHash: bytes32              // integrity hash
)
```

Anyone querying the Reputation Registry can then see:
> "Contra scored agent #1234 at 85.00 for KYC/AML compliance"

### Self-Feedback Prevention

The Reputation Registry prevents self-feedback — an agent's owner cannot post feedback for their own agent. This is built into the contract, ensuring Contra (as a third party) is the appropriate entity to post compliance scores.

---

## Flow by Protocol

### API Flow

The API accepts a flag indicating whether the caller is an agent:

```json
POST /api/profile
{
  "address": "0xABC...",
  "isAgent": true,
  "agentTokenId": 1234    // optional: their ERC-8004 token ID
}
```

- If `isAgent: false` → standard compliance check, no ERC-8004 interaction
- If `isAgent: true` → compliance check + post reputation feedback to ERC-8004

### MCP / x402 Flow

Always treated as an agent (these are agent-to-agent protocols):

1. Agent provides their wallet address (and optionally their `agentTokenId`)
2. Contra runs compliance check
3. Contra posts reputation feedback to the Reputation Registry
4. Returns compliance result to the agent

### How Agents Provide Their Token ID

Options discussed:

1. **Agent provides it directly** — simplest, agent passes `agentTokenId` in the request
2. **Lookup by balance** — `balanceOf(address)` on the Identity Registry checks if they have any registration, but doesn't tell which token is theirs (they could own multiple)
3. **Store in SSI8004 contract** — add `mapping(address => uint256) erc8004TokenId` to our contract for agents that have been processed before

For MVP: agent provides their token ID. If they don't have one, they register themselves first.

---

## Ownership and Sovereignty Considerations

### Who Owns What

| Entity | What They Own | How |
|--------|--------------|-----|
| Agent | Their ERC-8004 NFT (identity) | They call `register()` themselves |
| Agent | Their agent card on IPFS | They upload it themselves |
| Contra | Contra's own ERC-8004 NFT (#1736) | We registered ourselves |
| Contra | Reputation feedback records | We call `giveFeedback()` |

### Why Contra Shouldn't Register Agents

- `register()` mints the ERC-721 to `msg.sender`
- If Contra calls it, Contra owns the agent's identity NFT
- Contra could update metadata, transfer the token, etc.
- This breaks agent sovereignty

### Potential Future: Meta-Transactions (EIP-2771)

If the Identity Registry supports EIP-2771 (trusted forwarder), Contra could submit registration transactions on behalf of agents while the agent remains the owner:

1. Agent signs a meta-transaction: "register me with this URI"
2. Contra submits via a Forwarder contract
3. Registry sees the agent as `msg.sender` (via EIP-2771)
4. Token minted to the agent, not Contra
5. Contra pays gas, agent owns the NFT

We already have a Forwarder deployed (`0xF8344CFd5c43616a4366C34E3EEE75af79a74482`), but the official ERC-8004 registry would need to support it. This needs verification.

---

## CRE Integration (Future)

The Chainlink Runtime Environment could orchestrate the full agent compliance flow:

### Current CRE Workflow
1. Receive wallet address
2. Fetch on-chain data (Chainlink Functions)
3. AI risk assessment
4. Write verdict to SSI8004 contract

### Extended CRE Workflow (with ERC-8004)
1. Receive wallet address + `agentTokenId`
2. Fetch on-chain data (Chainlink Functions)
3. AI risk assessment → compliance score
4. Write verdict to SSI8004 contract (existing)
5. Call `giveFeedback()` on Reputation Registry with the compliance score (new)

CRE's `evm_write` capability can handle step 5 natively.

---

## Relationship: SSI8004 vs Official ERC-8004

| | SSI8004 (Contra's Contract) | Official ERC-8004 |
|---|---|---|
| **Purpose** | Store KYC/AML compliance verdicts | Agent discovery + trust signals |
| **Scope** | Contra-specific | Ecosystem-wide standard |
| **Data** | pass/fail, risk scores, risk flags | Agent metadata, reputation scores |
| **Ownership** | Contra deploys and manages | Community-governed |
| **Contracts** | `0xce6e4d0383E3264a2F4305C92aF7E9DAC006ee5f` | `0x8004A818...` / `0x8004B663...` |

They are complementary:
- SSI8004 is the detailed compliance engine (internal)
- ERC-8004 Reputation Registry is the public trust signal (external)

Both get written to as part of the compliance flow.

---

## Files and Configuration

### Environment Variables (`.env`)

```
ERC8004_REGISTRY=0x8004A818BFB912233c491871b3d84c89A494BD9e
ERC8004_REPUTATION_REGISTRY=0x8004B663056A597Dffe9eCcC1965A193B7388713
ERC8004_TOKEN_ID=1736
PINATA_JWT=<jwt token>
```

### Key Files

- `agent-card.json` — Contra's agent card (uploaded to IPFS)
- `scripts/update-agent-card.sh` — Script to update agent card on IPFS and on-chain
- `Contra-Compliant-Agents-/.env` — Contains all credentials and contract addresses

### IPFS (Pinata)

- Provider: Pinata (pinata.cloud)
- Agent card CID: `QmXMfnXNT3tABbvDNuQ5w91Rvq6vbA3su4hmg7jjThsYbL`
- Gateway: `https://gateway.pinata.cloud/ipfs/<CID>`
- IPFS is immutable — updates require uploading a new file (new CID) and updating the on-chain URI

---

## Open Questions

1. **Does the official ERC-8004 Identity Registry support EIP-2771?** If yes, Contra could relay registrations for agents via meta-transactions.
2. **giveFeedback ABI** — Need to verify the exact function signature and parameters on the deployed Reputation Registry.
3. **Multi-chain strategy** — Should Contra post reputation on every chain the agent operates on, or just one canonical chain?
4. **Reputation update frequency** — Should Contra re-post feedback every time an agent is re-scored, or only when the score changes significantly?
5. **Agent card template** — If we ever offer registration-as-a-service, what should the default agent card look like?
