# Merchant API Endpoints

Every endpoint of Choppaddi's merchant payment infrastructure, in one place. How it works, prices and outcomes are in [Merchant Payments](Merchant%20Payments.md); webhook events, retries and signatures are in [Merchant Webhooks](Merchant%20Webhooks.md).

## Basics

- **Base URL (testnet):** `https://testnet.choppaddi.cloud/api/v1/pay`
- **Merchant endpoints:** `Authorization: Bearer <vendor access token>` — the token from logging in to [vendor-testnet.choppaddi.cloud](https://vendor-testnet.choppaddi.cloud). Only **approved** vendors can use them.
- **Several vendors on one login:** add `?vendor_uuid=<uuid>` to choose one.
- **Bodies:** JSON (`Content-Type: application/json`).
- **Errors:** JSON with a stable code, e.g. `{ "code": "vendor_not_approved", "error": "only approved vendors can receive merchant payments" }`.

## 1. Registration and settings

| Method | Path | Body | Does |
|---|---|---|---|
| POST | `/merchants/me/ensure` | — | Sets up merchant payments for the approved vendor (safe to repeat): creates its settings and enables USDC on its wallet. The webhook signing secret is returned **only the first time**. |
| GET | `/merchants/me` | — | The vendor's settings: `receive_currency` (`USDC` or `LOCAL`), `local_currency`, `wallet_address`, `usdc_trustline_ready`, `webhook_url`, `webhook_secret_last4`. |
| PUT | `/merchants/me/settings` | `{"receive_currency":"USDC"}` | How the vendor is paid: `USDC`, or `LOCAL` (their own currency — NGNC, GHSC — at the live rate). |

## 2. Webhooks

| Method | Path | Body | Does |
|---|---|---|---|
| PUT | `/merchants/me/webhook` | `{"url":"https://…"}` | Sets the webhook URL (https, publicly reachable). `""` turns webhooks off. |
| POST | `/merchants/me/webhook/secret` | — | Issues a new signing secret (`chpwh_…`), shown once. The old one stops working. |
| POST | `/merchants/me/webhook/test` | — | Sends a signed `webhook.test` event. Returns `{delivered, status_code, duration_ms, error}`. |
| GET | `/merchants/me/webhook/deliveries` | — | Every webhook attempt: event, attempt number, status code, error, duration, and latency from the payment's ledger close. |
| POST | `/merchants/me/webhook/events/{id}/resend` | — | Delivers a payment event again. |

## 3. Payment links

| Method | Path | Body | Does |
|---|---|---|---|
| POST | `/merchants/me/links` | `{"amount":"25000","description":"Party tray","expires_in_hours":48}` | Creates a link and returns it with its shareable `url`. The amount is in the vendor's currency (`LOCAL`) or USDC. Links expire after 7 days unless `expires_in_hours` says otherwise. |
| GET | `/merchants/me/links?status=open` | — | The vendor's links, newest first. `status`: `open`, `paid`, `cancelled`, `expired`. |
| GET | `/merchants/me/links/{id}` | — | One link, with its payment attempts. |
| POST | `/merchants/me/links/{id}/cancel` | — | Cancels an open link. |

## 4. Payments received

| Method | Path | Does |
|---|---|---|
| GET | `/merchants/me/payments` | Payments received: outcome (`paid`, `underpaid`, `duplicate`), method (`stellar`, `near`), USDC received, the Stellar transaction hash, and — for `LOCAL` vendors — settlement status, amount credited and payout transaction hash. |

## 5. Public payment page

Used by the payment page (`https://pay-testnet.choppaddi.cloud/p/{slug}`) — no login, rate-limited per IP. Only needed to build your own checkout.

| Method | Path | Body | Does |
|---|---|---|---|
| GET | `/public/links/{slug}` | — | The link as the customer sees it: vendor name, description, amount, currency, status, expiry, and the payment methods offered. |
| POST | `/public/links/{slug}/stellar` | — | Starts a Stellar payment: returns the destination, memo, exact USDC amount (fixed for a few minutes for local-currency links), asset and a `web+stellar:` payment URI. |
| GET | `/public/links/{slug}/near/assets` | — | The networks the link can be paid from (e.g. USDC on Base, Solana, BNB Chain), and whether deposits are simulated (testnet). |
| POST | `/public/links/{slug}/near` | `{"source":"base:USDC","disclosure_accepted":true}` | Starts a cross-chain payment through NEAR Intents: returns the deposit address and amount to send. The NEAR Intents disclosure must be accepted. |
| GET | `/public/links/{slug}/attempts/{id}` | — | A payment attempt's status, for the page to follow until it is paid. |

## 6. Admin export (Choppaddi staff)

| Method | Path | Does |
|---|---|---|
| GET | `/merchants/deliveries.csv?from=2026-11-01&to=2026-12-01` | Every webhook attempt from `from` up to (not including) `to` — dates as `YYYY-MM-DD`, UTC — as a CSV download: vendor, event, attempt, status code, error, duration and latency from the ledger close. Admin accounts only. |

## 7. Testnet only

NEAR Intents runs on mainnet only, so on testnet a cross-chain deposit is simulated. Everything after it — recording the payment, the webhook, crediting the vendor — is the same as a real payment.

| Method | Path | Body | Does |
|---|---|---|---|
| POST | `/public/links/{slug}/attempts/{id}/simulate` | `{"outcome":"success"}` (or `refund`, `expire`) | Stands in for the customer's deposit on a NEAR attempt. `success` pays the link; `refund` and `expire` show the failure paths. |

## Example

```bash
# Create a link
curl -X POST https://testnet.choppaddi.cloud/api/v1/pay/merchants/me/links \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"amount":"25000","description":"Party tray"}'
```

```json
{
  "id": "6b1f…", "slug": "k7Q2mX9rTb", "url": "https://pay-testnet.choppaddi.cloud/p/k7Q2mX9rTb",
  "currency": "NGNC", "amount": "25000", "description": "Party tray",
  "status": "open", "expires_at": "2026-12-04T09:00:00Z"
}
```

When the customer pays, the link turns `paid`, the payment appears under `GET /merchants/me/payments`, and the vendor's webhook receives a signed `payment.succeeded` event (see [Merchant Webhooks](Merchant%20Webhooks.md)).
