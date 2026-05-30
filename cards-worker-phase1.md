# Cards Worker — Phase 1 Routes

Scope for the **first** Cloudflare Worker we'll port from `asgcard-public/api`.
Hard exclusions: anything Stellar-specific (sponsorship, Horizon, USDC trustlines),
anything Telegram-specific (bot/admin/miniapp/portal). Those land in later phases.

Phase 1 is just: **agent calls Worker → x402 payment on Solana → Worker calls 4payments.io → returns card**.

---

## Routes we implement now

Format: `METHOD path` — middleware → what the controller does → which 4payments call (if any) → notes.

### Public (no auth)

| # | Route | Controller |
|---|---|---|
| 1 | `GET /health` | Returns `{status, timestamp, version, x402Version, payment:{network, asset, payTo}}`. No DB, no external calls. |
| 2 | `GET /pricing` | Returns `{cardFee, topUpPercent, minAmount, maxAmount, description, endpoints}`. Constants come from `wrangler.toml` `[vars]`. |
| 3 | `GET /cards/tiers` | Alias of `/pricing` — kept so the SDK clients in `asgcard-public/sdk` don't need to change. |
| 4 | `GET /supported` | Returns the x402 accept block(s). Phase 1 only advertises **Solana** (mainnet + devnet). Schema: `{x402Version:2, scheme:"exact", network:"solana"\|"solana-devnet", asset:USDC_MINT, payTo:TREASURY_PUBKEY, maxTimeoutSeconds:300, extra:{feePayer}}`. |

### x402-gated (payment required, no wallet auth)

| # | Route | Controller |
|---|---|---|
| 5 | `POST /cards/create/tier/:amount` | `requireX402Payment("create")` middleware verifies the SVM payment via the facilitator. On success, validates body `{nameOnCard, email, phone}` and calls **4payments `POST /external/api/prepaid-cards/issue`** (typeId from env, externalId we generate, firstName/lastName split from `nameOnCard`, `initialBalance = amount`). If `cardBalance < amount` after issue, follow-up call to **`POST /prepaid-cards/{id}/topup`**. If the issue response is missing sensitive fields, fall back to **`GET /prepaid-cards/{id}/sensetive`** (yes, that's the misspelling in their API). Persist card row to D1. Returns `{success, card:{cardId, nameOnCard, balance, status, createdAt}, payment:{amountCharged, reference, rail:"x402_solana", txHash, network:"solana"}, detailsEnvelope:{cardNumber, cvv, expiryMonth, expiryYear, billingAddress, oneTimeAccess:true, expiresInSeconds:300}}`. |
| 6 | `POST /cards/fund/tier/:amount` | `requireX402Payment("fund")`. Body `{cardId}`. Look up card in D1, verify it has a `fourPaymentsId`, call **`POST /prepaid-cards/{id}/topup`**. Update local balance row. Returns `{success, cardId, fundedAmount, newBalance, payment:{...}}`. |

### Wallet-auth-gated (no payment — read/manage existing cards)

For phase 1 we strip Stellar's ed25519 auth and use **Solana ed25519 sign-message** instead:
- Headers: `X-WALLET-ADDRESS` (base58 pubkey), `X-WALLET-SIGNATURE` (base64), `X-WALLET-TIMESTAMP` (unix seconds).
- Message: `"contra-auth:" + timestamp` (renamed from `asgcard-auth:` so we don't collide).
- Verify with `@noble/curves/ed25519` + `bs58.decode` — both Worker-safe, zero Node deps.
- Drift window: 300s.

| # | Route | Controller |
|---|---|---|
| 7 | `GET /cards` | List cards for `walletContext.address`. Pure D1 query: `SELECT cardId, nameOnCard, lastFour, balance, status, createdAt FROM cards WHERE walletAddress = ?`. |
| 8 | `GET /cards/:cardId` | Fetch single card row. 404 if not owned by `walletContext.address`. |
| 9 | `GET /cards/:cardId/details` | + `requireAgentNonce` (UUID v4 in `X-AGENT-NONCE`, anti-replay + per-hour rate limit). Calls **`GET /prepaid-cards/{id}/sensetive`** for fresh PAN/CVV/expiry. Nonce store: Durable Object keyed by `(walletAddress, cardId)`. |
| 10 | `POST /cards/:cardId/freeze` | Calls **`POST /prepaid-cards/{id}/freeze`**, updates local `status='frozen'`. |
| 11 | `POST /cards/:cardId/unfreeze` | Calls **`POST /prepaid-cards/{id}/unfreeze`**, updates local `status='active'`. |
| 12 | `GET /cards/:cardId/transactions?page&limit` | Proxies **`GET /prepaid-cards/{id}/transactions?page&limit`**, max 100 per page. |
| 13 | `GET /cards/:cardId/balance` | Proxies **`GET /prepaid-cards/{id}`** (returns `balance.value` + `currency`). |

### Webhooks (no auth — HMAC verification)

| # | Route | Controller |
|---|---|---|
| 14 | `POST /webhooks/4payments` | Worker reads `await request.arrayBuffer()` for raw body, compares `webhook-sign` header against `HMAC-SHA256(rawBody, WEBHOOK_SECRET)` in constant time. Atomic D1 insert `INSERT INTO webhook_events (idempotency_key, event_type, payload) VALUES (?, ?, ?) ON CONFLICT(idempotency_key) DO NOTHING RETURNING 1`. If `RETURNING` yielded a row → new event, log to Analytics Engine; if not → duplicate, return 200 with `{status:"already_processed"}`. |

---

## What we deliberately skip in Phase 1

These exist in `asgcard-public/api` but are out of scope right now. They map to specific later phases.

| Route(s) | Why skipped | Brings back when |
|---|---|---|
| `/onboard/register`, `/onboard/submit-sponsor`, `/onboard/activate` | Stellar account sponsorship / trustline creation. On Solana the equivalent is "agent already owns a wallet + has an ATA" — usually a no-op. | Phase 2 if we want to auto-create ATAs (cheap, ~0.002 SOL, can be sponsored by treasury). |
| `/wallet/status`, `/wallet/balance`, `/wallet/fund-link` | Reads Horizon, generates Stellar `fund.asgcard.dev` deep links. | Phase 2 with Solana RPC `getTokenAccountBalance` if we want a built-in balance read. |
| `/ops/sponsorship` | Stellar treasury monitoring. | Drop entirely. Replace with Solana treasury balance read in `/ops/metrics`. |
| `/stripe-beta/*` (whole router — 15+ routes) | Stripe MPP rail and session-key auth. Hackathon is x402-first; we don't need a fiat-card-as-funding path. | Phase 3 when partners want fiat-funded agents. |
| `/portal/telegram/*`, `/bot/*`, `/admin/*`, `/miniapp/*` | Telegram surface. Hackathon judging is browser + agent-first. | Phase 4 only if we want Telegram as a distribution channel for end users. |
| `/telemetry/install`, `/telemetry/visit`, `/analytics/*`, `/ops/daa`, `/ops/metrics`, `/ops/rollout`, `/ops/nonce-cleanup` | Internal observability. | Phase 2 — replace with Cloudflare Analytics Engine writes + a single `/ops/metrics` GET that reads from AE. Nonce cleanup becomes a DO alarm (no cron needed). |
| `/portal/cards/:cardId/revoke-details`, `/restore-details` | Owner override for details access. | Phase 2 once we re-introduce wallet-owner ↔ agent role separation. |

---

## Worker layout (Phase 1)

```
cards-worker/
  wrangler.toml
  src/
    index.ts                  // Hono app, mounts routes
    routes/
      public.ts               // 1-4
      paid.ts                 // 5, 6 (x402-gated)
      wallet.ts               // 7-13 (wallet-auth)
      webhook.ts              // 14 (raw body HMAC)
    middleware/
      x402.ts                 // Solana-only for now (multi-chain later)
      walletAuth.ts           // ed25519 verify via @noble/curves
      agentNonce.ts           // calls NonceDO
    services/
      fourPayments.ts         // lift-and-shift of fourPaymentsClient.ts (fetch-only)
      cardService.ts          // ported, D1-backed
      facilitator.ts          // x402 facilitator HTTP client (verify/settle)
    durable/
      NonceDO.ts              // {walletAddress,cardId} → seen nonces + counter
    db/
      schema.sql
  migrations/0001_init.sql
```

D1 tables we need on day 1:

- `cards` — `card_id PK, wallet_address, four_payments_id, name_on_card, email, phone, last_four, balance, status, initial_amount_usd, tier_amount, payment_rail, payment_reference, tx_hash, issuer_provider, created_at, updated_at`
- `payments` — `id PK, card_id FK, payer, amount_usd, charged_usd, tx_hash, network, status, created_at`
- `webhook_events` — `idempotency_key PK, event_type, payload_json, received_at, processed_at`
- `nonce_audit` — `nonce PK, wallet_address, card_id, used_at` (DO is authoritative; this is just an audit trail)

Secrets to put in via `wrangler secret put`:

- `FOURPAYMENTS_API_TOKEN`, `FOURPAYMENTS_CARD_TYPE_ID`, `FOURPAYMENTS_CARDHOLDER_ID?`
- `WEBHOOK_SECRET`, `WEBHOOK_SECRET_PREVIOUS?` (rotation)
- `SOLANA_TREASURY_PUBKEY` (the `payTo`)
- `SOLANA_FACILITATOR_URL` (defaults to `https://x402.org/facilitator` for devnet)
- `SOLANA_FACILITATOR_API_KEY?`

`[vars]` (non-secret):

- `API_VERSION`, `CARD_FEE`, `TOPUP_RATE`, `MIN_AMOUNT`, `MAX_AMOUNT`
- `SOLANA_NETWORK = "solana-devnet"` (flip to `"solana"` for mainnet)
- `SOLANA_USDC_MINT` — `4zMMC9srt5Ri5X14GAgXhaHii3GnPAEERYPJgZJDncDU` (devnet) / `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v` (mainnet)
