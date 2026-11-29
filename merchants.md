# Merchant Payments

Choppaddi vendors can accept **USDC from anyone** — customers outside Choppaddi, on Stellar or on another chain — and get notified within seconds. This guide covers registration, payment settings, payment links and the API. Webhooks are in [Merchant Webhooks](Merchant%20Webhooks.md).

## How it works

1. **Register as a vendor** on [vendor-testnet.choppaddi.cloud](https://vendor-testnet.choppaddi.cloud). Once your vendor account is **approved**, it is a merchant — there is no separate sign-up.
2. **Choose how you're paid** (Payments → Settings):
   - **Naira / cedis (default):** the customer pays in USDC; you receive your own currency (NGNC, GHSC) in your Choppaddi wallet, converted at the live rate.
   - **USDC:** the customer's USDC goes straight into your Choppaddi wallet.
3. **Create a payment link** (Payments → Payment links), e.g. "Party tray — ₦25,000", and share it (WhatsApp, SMS, email…): `https://pay-testnet.choppaddi.cloud/p/k7Q2mX9rTb`.
4. **The customer pays** on that page, with no Choppaddi account:
   - **Stellar USDC** — scan the QR code (or copy the address and memo) in any Stellar wallet, or
   - **Another chain** — USDC on Base, Solana or BNB Chain, routed to Stellar by NEAR Intents.
5. **You're notified**: the link shows *Paid*, the payment appears under Payments → Received, and your server gets a signed `payment.succeeded` webhook (see [Merchant Webhooks](Merchant%20Webhooks.md)).

## Prices and amounts

- **Naira/cedi links** are priced in your currency. When the customer chooses to pay, the USDC amount is fixed at the live rate plus a small margin and held for a few minutes; you receive exactly the link's amount.
- **USDC links** are priced in USDC; you receive exactly that.
- Each link can be paid **once**. Links expire (7 days unless you choose otherwise).

## Payment outcomes

| Outcome | What it means |
|---|---|
| **Paid** | At least the amount asked arrived. The link closes; you're notified and (naira/cedi links) credited. |
| **Underpaid** | Less than the amount asked arrived. It is recorded but the link stays open; contact support for a refund or the customer can pay the rest. |
| **Duplicate** | A payment arrived for a link that was already paid or cancelled. Recorded for refund. |

Stellar payments are matched by the **memo** shown on the payment page — it must be included exactly. NEAR payments are matched by their deposit address. If a cross-chain payment fails, NEAR Intents returns the funds to Choppaddi and support returns them to the customer.

## API

All merchant endpoints are under the Choppaddi API gateway, with your vendor login's access token.

- **Base URL:** `https://testnet.choppaddi.cloud/api/v1/pay` (testnet)
- **Auth:** `Authorization: Bearer <your vendor access token>`
- If your login manages several vendors, add `?vendor_uuid=<uuid>` to pick one.
- Errors are JSON: `{ "code": "vendor_not_approved", "error": "only approved vendors can receive merchant payments" }`.

### Registration and settings

| Method | Path | Body | Does |
|---|---|---|---|
| POST | `/merchants/me/ensure` | — | Sets up merchant payments for your approved vendor (idempotent): creates your settings and enables USDC on your wallet. Returns your settings; **the webhook signing secret is returned only the first time**. |
| GET | `/merchants/me` | — | Your settings: `receive_currency` (`USDC` \| `LOCAL`), `local_currency`, `wallet_address`, `usdc_trustline_ready`, `webhook_url`, `webhook_secret_last4`. |
| PUT | `/merchants/me/settings` | `{"receive_currency":"USDC"}` | How you're paid: `USDC` or `LOCAL`. |
| PUT | `/merchants/me/webhook` | `{"url":"https://…"}` | Your webhook URL (https; `""` turns webhooks off). |
| POST | `/merchants/me/webhook/secret` | — | A new signing secret, shown once. |
| POST | `/merchants/me/webhook/test` | — | Sends a signed `webhook.test` event; returns `{delivered, status_code, duration_ms, error}`. |

### Payment links

| Method | Path | Body | Does |
|---|---|---|---|
| POST | `/merchants/me/links` | `{"amount":"25000","description":"Party tray","expires_in_hours":48}` | Creates a link; returns it with its `url`. The amount is in your currency (LOCAL) or USDC. |
| GET | `/merchants/me/links?status=open` | — | Your links, newest first (`open`, `paid`, `cancelled`, `expired`). |
| GET | `/merchants/me/links/{id}` | — | One link with its payment attempts. |
| POST | `/merchants/me/links/{id}/cancel` | — | Cancels an open link. |

Example:

```bash
curl -X POST https://testnet.choppaddi.cloud/api/v1/pay/merchants/me/links \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"amount":"25000","description":"Party tray"}'
```

```json
{
  "id": "6b1f…", "slug": "k7Q2mX9rTb", "url": "https://pay.choppaddi.com/p/k7Q2mX9rTb",
  "currency": "NGNC", "amount": "25000", "description": "Party tray",
  "status": "open", "expires_at": "2026-12-04T09:00:00Z"
}
```

### Payments and webhook history

| Method | Path | Does |
|---|---|---|
| GET | `/merchants/me/payments` | Payments received: outcome, USDC received, Stellar transaction hash, and (LOCAL) settlement status and payout hash. |
| GET | `/merchants/me/webhook/deliveries` | Every webhook attempt: status code, error, duration, and latency from the payment's ledger close. |
| POST | `/merchants/me/webhook/events/{id}/resend` | Delivers a payment event again. |

### Public payment page API

The payment page (`/p/{slug}`) uses these unauthenticated, rate-limited endpoints; you don't need them unless you build your own checkout:

`GET /public/links/{slug}` · `POST /public/links/{slug}/stellar` · `GET /public/links/{slug}/near/assets` · `POST /public/links/{slug}/near` · `GET /public/links/{slug}/attempts/{id}`

## Testnet

On testnet, payments are real Stellar testnet transactions. Cross-chain (NEAR Intents) payments are **simulated** — NEAR Intents runs on mainnet only — with a *Simulate deposit* button in place of a real deposit; everything after it (recording, webhooks, crediting) is the same as on mainnet.
