# Contract Architecture — With vs Without ContraComplianceGateHook

Comparison of the two deploy paths for Contra's smart contract layer:

- **WITH hook** — deploy `ContraComplianceGateHook` against UFX's (or our own) `AgenticCommerceHooked`. Two on-chain enforcement surfaces (ERC-8183 commerce + cards).
- **WITHOUT hook** — defer the hook deploy until ACP infrastructure matures. One on-chain enforcement surface (cards only). Hook contract sits in repo, ready to ship later.

---

## Path A — WITH the hook (full enforcement)

```
═══════════════════════════════════════════════════════════════════════════════════════════════════
                                       OFF-CHAIN (Contra-operated)
═══════════════════════════════════════════════════════════════════════════════════════════════════

   ┌─────────────────────────┐         ┌─────────────────────────────┐         ┌──────────────────┐
   │   USER  /  AGENT        │         │   CONTRA SERVICES (api/)    │         │   SOLANA WORKER  │
   │                         │         │                             │         │   (solana/)      │
   │  Wallet                 │         │  - Substreams indexer       │         │                  │
   │  Reclaim SDK            │         │  - MongoDB enrichment       │         │  - 4payments     │
   │                         │         │  - AI swarm (GPT-4o)        │         │    cards issuer  │
   │                         │         │  - Reclaim orchestrator     │         │  - Authorize     │
   │                         │         │  - Attestor (Blockradar)    │         │    webhook       │
   │                         │         │  - JWT issuer + JWKS        │         │                  │
   └─────┬───────────────────┘         └────┬────────────────────────┘         └────────┬─────────┘
         │ register                          │ postKYC/A/T-Verdict                       │ reads SSIAgent
         │ submit Reclaim proof              │ (signed by attestor key)                  │ on each card auth
         │                                   │                                           │
         │                                   │                                           │
═════════▼═══════════════════════════════════▼═══════════════════════════════════════════▼══════════
                                       ON-CHAIN  (Base mainnet)
═══════════════════════════════════════════════════════════════════════════════════════════════════

         │                                   │                                           │
   ┌─────▼──────────────────┐          ┌─────▼──────────────────┐                        │
   │ Canonical IdentityReg  │          │ ZkValidator8004        │                        │
   │ 0x8004A169FB4a3325...  │◄─────────┤ (Reclaim → ValReg)     │                        │
   │ ERC-721 + URIStorage   │  ownerOf  │                       │                        │
   └────────────┬───────────┘          └────────────┬───────────┘                        │
                │                                    │ validationResponse                 │
                │                                    ▼                                    │
                │                          ┌─────────────────────────────┐                │
                │                          │ ValidationRegistryUpgradeable│                │
                │                          │ (UUPS, Contra-deployed)     │                │
                │                          └─────────────────────────────┘                │
                │                                                                          │
                │                ┌──────────────────────────────────────┐                  │
                │                │      SSIAgent (Contra)               │                  │
                │                │  ─ posts to canonical reputation     │                  │
                │  setAgentWallet│  ─ contract address = canonical      │                  │
                │  metadata reads│    "client" for all Contra feedback  │                  │
                │                │  ─ exposes getCompositeRisk          │◄─────────────────┘
                │                └──────────────┬───────────────────────┘    free RPC read
                │                               │ giveFeedback                (every card auth)
                │                               │ (3× per pillar)
                │                               ▼
                │                ┌──────────────────────────────────────┐
                │                │ Canonical ReputationRegistry         │
                │                │ 0x8004BAa17C55a88189AE136b182e5...   │
                │                │ tag1 = "contra-kyc" / "kya" / "kyt"  │
                │                │ append-only feedback log             │
                │                └────────────▲─────────────────────────┘
                │                             │
                │                             │ getSummary
                │                             │
                │            ┌────────────────┴──────────────────────┐
                │            │  ContraComplianceGateHook   ◄── DEPLOYED IN PATH A
                │            │  ─ implements IACPHook                │
                │            │  ─ beforeAction(fund) reads SSIAgent  │
                │            │  ─ reverts if either party fails      │
                │            └────────────▲──────────────────────────┘
                │                         │ _hookBefore(fund.selector, ...)
                │                         │
                │            ┌────────────┴──────────────────────────┐
                │            │  AgenticCommerceHooked  ◄── REQUIRED IN PATH A
                │            │  (UFX-deployed, or our own)           │
                │            │  ERC-8183 escrow + lifecycle          │
                │            │  Open → Funded → Submitted → Done     │
                │            └────────▲──────────────────────────────┘
                │                     │ createJob / fund / submit
                │                     │
                └─────────────────────┴── two agents transacting via ERC-8183 commerce


  ON-CHAIN ENFORCEMENT SURFACES IN PATH A:
    1. ContraComplianceGateHook.beforeAction(fund) reverts ERC-8183 funding
    2. solana/ webhook reads SSIAgent → declines 4payments card auth
```

---

## Path B — WITHOUT the hook (cards-only enforcement)

```
═══════════════════════════════════════════════════════════════════════════════════════════════════
                                       OFF-CHAIN (Contra-operated)
═══════════════════════════════════════════════════════════════════════════════════════════════════

   (identical to Path A — same api/, solana/, Substreams, AI swarm, Reclaim, Blockradar attestor)

═══════════════════════════════════════════════════════════════════════════════════════════════════
                                       ON-CHAIN  (Base mainnet)
═══════════════════════════════════════════════════════════════════════════════════════════════════

   ┌─────────────────────────┐                ┌────────────────────────────────┐
   │ Canonical IdentityReg   │                │ ZkValidator8004                │
   │ (canonical 8004)        │                │ (Reclaim → ValidationReg)      │
   └─────────────────────────┘                └─────────────┬──────────────────┘
                                                            │
                                              ┌─────────────▼──────────────────┐
                                              │ ValidationRegistryUpgradeable  │
                                              │ (UUPS Contra)                  │
                                              └────────────────────────────────┘

                          ┌──────────────────────────────────────────┐
                          │      SSIAgent (Contra)                   │
                          │  ─ posts to canonical reputation         │
                          │  ─ exposes getCompositeRisk (free read)  │
                          └──────────────┬───────────────────────────┘
                                         │
                                         ▼
                          ┌──────────────────────────────────────────┐
                          │ Canonical ReputationRegistry             │
                          │ tag1 = "contra-kyc" / "kya" / "kyt"      │
                          └──────────────────────────────────────────┘


   ┌────────────────────────────────────────────────────────────────────────┐
   │   CONTRACTS THAT EXIST IN REPO BUT ARE NOT DEPLOYED IN PATH B          │
   │                                                                        │
   │   ┌──────────────────────────────────┐                                 │
   │   │ ContraComplianceGateHook         │  ✓ written, tested (10 tests)   │
   │   │ ─ ready in src/compliance/       │  ✓ deployable in 1 forge cmd    │
   │   │ ─ deploy when ACP exists         │  ✓ no work wasted               │
   │   └──────────────────────────────────┘                                 │
   │                                                                        │
   │   ┌──────────────────────────────────┐                                 │
   │   │ AgenticCommerceHooked dep        │  ✗ blocked: UFX deployment      │
   │   │ ─ either find UFX's              │    not yet shipped on Base      │
   │   │ ─ or vendor + deploy our own     │    mainnet, or vendor in        │
   │   └──────────────────────────────────┘    ourselves (~1 day work)      │
   └────────────────────────────────────────────────────────────────────────┘


  ON-CHAIN ENFORCEMENT SURFACES IN PATH B:
    1. ❌ no ERC-8183 hook deployed
    2. ✓ solana/ webhook reads SSIAgent → declines 4payments card auth
```

---

## Side-by-side comparison

| Dimension | Path A — WITH hook | Path B — WITHOUT hook |
|---|---|---|
| **Contracts deployed** | 4 (VR, SSIAgent, ZkValidator, GateHook) | 3 (VR, SSIAgent, ZkValidator) |
| **External dep at deploy** | Requires UFX `AgenticCommerceHooked` (or own deploy) | None |
| **Time to deploy** | +half-to-one day | Today |
| **On-chain enforcement surfaces** | 2 (ERC-8183 + cards) | 1 (cards) |
| **Off-chain enforcement surfaces** | JWT validation (Sprint 2) | JWT validation (Sprint 2) |
| **Demoable today** | "fund() reverts on bad compliance" + cards | cards only |
| **Pitch language** | "Skyfire can't gate ERC-8183 OR cards on-chain" | "Skyfire can't gate cards on-chain" |
| **Coupling to UFX** | Yes (their ACP or fork of it) | No |
| **Code in repo** | Same — hook is built either way | Same — hook is built either way |
| **Effort to add later** | n/a | 1 forge script, 1 minute |
| **Risk of UFX deprecation/upgrade** | Hook may need redeploy | None |

---

## What you can demo with each path

### Path A (with hook)
1. Agent A registers on canonical IdentityRegistry
2. Reclaim KYC proof submitted via ZkValidator8004 → ValidationRegistry
3. Contra AI scores Agent A → posts on-chain via SSIAgent
4. Agent B tries to fund a job with Agent A → `fund()` reverts atomically
5. Card issuance + spend gating via solana/ + 4payments
6. **Two distinct on-chain enforcement events in a single demo run.**

### Path B (without hook)
1–3. (same as above)
4. Card issuance + spend gating via solana/ + 4payments
5. **Single on-chain enforcement event** — the card decline.

The difference is one live demo step. The underlying technical claim ("compliance enforced on-chain via canonical ERC-8004 reads") is identical.

---

## Cost analysis — what deferring the hook actually costs

| Cost type | Magnitude | Notes |
|---|---|---|
| **Engineering time saved/lost** | None | Hook is already built and tested in repo. Zero code wasted. |
| **Demo richness** | -10% | Lose one demo step. Cards demo is more visceral anyway (people understand "card declined" instantly; ERC-8183 needs a 5-min explainer). |
| **Pitch differentiation** | -5% | "Skyfire can't gate ERC-8183" specific claim is gone, but "Skyfire can't gate cards on-chain" remains and is broader. |
| **Long-term flexibility** | +10% | No coupling to UFX, no need to track their upgrades, no risk of deprecation breaking us. |
| **Time to first deploy** | -1 day | Ship Steps 1+2 today vs wait for ACP resolution. |
| **Risk of bad first impression** | -5% | Less surface area = fewer things that can go wrong on day one. |

**Net:** deferring the hook is approximately neutral on most axes, and positive on time-to-ship and external-dependency-risk.

---

## Recommendation

**Deploy Path B today; upgrade to Path A when ACP infrastructure is ready.**

Specifically:

1. **Today:** Deploy `ValidationRegistry` + `SSIAgent` + `ZkValidator8004` to Base Sepolia. Configure attestor. Post a few test verdicts. Verify reads work.
2. **Next sprint:** Build the off-chain compliance integration (Sprint 1 of off-chain plan) — wire `attestor.ts` in `api/`, add `requireCompliance` middleware in `solana/`. Get the cards live-auth demo working.
3. **When ACP exists:** Run `forge script DeployContraComplianceGateHook.s.sol --broadcast`. One transaction. Now you have Path A.

**Total cost of deferring: ~zero in engineering, ~one demo step in marketing impact.**
**Total benefit of deferring: ship today, no UFX coupling, proven cards-side enforcement before adding the second surface.**

---

## Decision checkpoints

Before deploying Path A in the future, verify:

- [ ] An `AgenticCommerceHooked` deployment exists on the target chain (UFX-deployed or our own)
- [ ] We've tested the hook integration against that ACP on a forked chain
- [ ] At least one external party is interested in using the hook (otherwise Path B is enough)

If all three are true, run the third deploy script. Until then, Path B is the right shape.
