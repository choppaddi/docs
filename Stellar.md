# Stellar Horizon Integration

How Choppaddi reads and writes the Stellar network through Horizon. This page covers balance queries, transaction history, real-time updates, and every endpoint for **USDC**, **NGNC**, **balances**, **trustlines** and **sponsorship**.

---

## Contents

- [Architecture](#architecture)
- [Networks and assets](#networks-and-assets)
- [Authentication and conventions](#authentication-and-conventions)
- [Endpoint summary](#endpoint-summary)
- [Balances](#balances)
- [Transaction history](#transaction-history)
- [Trustlines](#trustlines)
- [USDC](#usdc)
- [NGNC](#ngnc)
- [Sponsorship](#sponsorship)
- [Real-time updates](#real-time-updates)
- [Horizon calls reference](#horizon-calls-reference)
- [Error reference](#error-reference)

---

## Architecture

Two services talk to Horizon:

| Service | Language | Role with Horizon |
|---|---|---|
| **pay-api** (`/api/v1/pay/*`) | Go | **Read-only.** Reads balances and payment history, and confirms that submitted transactions landed. It holds no keys and never signs. |
| **Nest API** (`/api/v1/wallet/*`) | NestJS | **Reads and writes.** Activates wallets, creates trustlines and signs payments through the internal signer. It is the only service that holds custody keys. |

```
Client ──► gateway ──► pay-api ──(GET)──────────────► Horizon
                          │
                          └──(internal call)──► Nest ──(sign + submit)──► Horizon
                                                  │
                                                  └── sponsor account pays fees and reserves
```

Each user wallet is a **custodial Stellar account** that holds **no XLM of its own**. A platform **sponsor account** pays the base reserve, the reserve for each trustline, and every network fee. See [Sponsorship](#sponsorship).

---

## Networks and assets

The network is decided by the **Horizon URL**, not by `NODE_ENV`. A URL that contains `horizon-testnet.stellar.org` means testnet. Anything else means public network (mainnet).

| Network | Horizon URL |
|---|---|
| Testnet | `https://horizon-testnet.stellar.org` |
| Mainnet | `https://horizon.stellar.org` |

| Asset | Code | Purpose |
|---|---|---|
| USDC | `USDC` | Dollar balance. Users can enable it, hold it and send it. |
| NGNC | `NGNC` | Naira stablecoin. Wallet balance for Nigerian users; withdrawals to a bank are debited in NGNC. |
| GHSC | `GHSC` | Cedi stablecoin for Ghanaian users (when configured). |
| XLM | native | Always listed. User wallets normally hold 0 because the sponsor pays all fees. |

> **An asset is identified by its code AND its issuer.** Anyone can issue a token called "USDC". pay-api only counts a balance when both the code and the configured issuer (`USDC_ISSUER_ADDRESS`, `NGNC_ISSUER_ADDRESS`) match.

An asset is only shown or trustlined when its issuer is configured for the deployment. If an asset is not configured, the API leaves it out instead of advertising a trustline that would fail.

### Configuration

| Variable | Service | Description |
|---|---|---|
| `HORIZON_URL` | pay-api | Horizon base URL. Defaults to testnet when running locally. |
| `STELLAR_HORIZON` | Nest | Horizon base URL. Also determines testnet or mainnet. |
| `USDC_ASSET_CODE` / `USDC_ISSUER_ADDRESS` | both | USDC asset (code defaults to `USDC`) |
| `NGNC_ASSET_CODE` / `NGNC_ISSUER_ADDRESS` | both | NGNC asset (code defaults to `NGNC`) |
| `GHSC_ASSET_CODE` / `GHSC_ISSUER_ADDRESS` | Nest | GHSC asset |
| `SPONSOR_PUBLIC_KEY` | Nest | Sponsor account, used for monitoring and as the transaction source |
| `SPONSOR_MIN_XLM_WARNING` / `SPONSOR_MIN_XLM_CRITICAL` | Nest | Thresholds for sponsor balance alerts (default 20 and 5 XLM) |

---

## Authentication and conventions

- **Auth:** every endpoint on this page needs `Authorization: Bearer <access_token>` unless it says otherwise.
- **Base path:** `{BASE_URL}/api/v1`
- **Amounts** are **decimal strings** such as `"25.50"`, never JSON numbers. pay-api rejects a numeric amount with `invalid_amount`. Stellar amounts allow up to 7 decimal places.
- **Idempotency:** pay-api endpoints that move money need an `Idempotency-Key` header of 8–128 characters (`A–Z a–z 0–9 _ : . -`). Sending the same key again returns the original result and never sends twice.
- **Live session:** pay-api routes that move or commit money also check with Nest that the session is still active.

### Response envelopes

**pay-api** returns the resource directly. Errors look like this:

```json
{ "error": "human readable message", "code": "machine_code", "details": {} }
```

Clients should match on `code`. The `error` text may change.

**Nest** wraps every response:

```json
{ "status": 200, "success": true, "message": "…", "data": { } }
```

---

## Endpoint summary

### pay-api — `/api/v1/pay`

| Method | Path | Topic | Horizon call |
|---|---|---|---|
| `GET` | `/pay/wallet/balances` | Balances, USDC, NGNC, trustline status | `GET /accounts/{id}` |
| `GET` | `/pay/wallet/transactions` | History | `GET /accounts/{id}/payments` |
| `POST` | `/pay/wallet/usdc/trustline` | USDC trustline (sponsored) | via Nest |
| `POST` | `/pay/payments/usdc` | Send USDC | `GET /accounts/{id}` ×2, then `GET /transactions/{hash}` (worker) |
| `GET` | `/pay/payments` | List payments | — |
| `GET` | `/pay/payments/{id}` | Payment status | — |
| `GET` | `/pay/withdrawals/preview` | NGNC withdrawal quote | — |
| `POST` | `/pay/withdrawals` | Withdraw NGNC to bank | via Nest |

### Nest — `/api/v1/wallet`

| Method | Path | Topic | Horizon call |
|---|---|---|---|
| `POST` | `/wallet/activate-wallet/:uuid` | Create account + NGNC trustline (sponsored) | `GET /accounts/{id}`, `POST /transactions` |
| `GET` | `/wallet/balances` | Balances, trustline status, KYC | `GET /accounts/{id}` |
| `GET` | `/wallet/balance/:user_uuid/:asset_code` | Balance of one asset | `GET /accounts/{id}` |
| `GET` | `/wallet/get-stellar-wallet/:user_uuid` | Raw Horizon balance lines | `GET /accounts/{id}` |
| `POST` | `/wallet/usdc/trustline` | USDC trustline (sponsored) | `GET /accounts/{id}`, `POST /transactions` |
| `POST` | `/wallet/usdc/test-top-up` | Testnet only: mint test USDC | `GET /accounts/{id}`, `POST /transactions` |
| `GET` | `/wallet/all-transaction-history/:user_uuid` | History (all operations) | `GET /accounts/{id}/transactions`, `GET /transactions/{hash}/operations` |
| `GET` | `/wallet/outgoing-transfer-history/:user_uuid` | Outgoing payments | same |
| `GET` | `/wallet/incoming-transfer-history/:user_uuid` | Incoming payments | same |

For routes that take `:user_uuid`, the caller must **be that user or an admin**.

---

## Balances

### `GET /api/v1/pay/wallet/balances` — pay-api (recommended)

Returns the caller's balance for each configured asset plus XLM, whether each asset has a trustline, and the caller's KYC state. The owner comes from the access token.

**Horizon:** `GET /accounts/{public_key}`

**Response `200`**

```json
{
  "public_key": "GDES…KZVN",
  "activated": true,
  "kyc_status": "APPROVED",
  "kyc_approved": true,
  "balances": [
    { "asset_code": "NGNC", "balance": "15000.0000000", "trustline": true },
    { "asset_code": "USDC", "balance": "0",             "trustline": false },
    { "asset_code": "XLM",  "balance": "0.0000000",     "trustline": true }
  ]
}
```

| Field | Meaning |
|---|---|
| `activated` | `false` when the account has **never been funded on-chain** (Horizon returns 404). In that case `balances` is `[]`. This is not an error. |
| `trustline` | `false` means the wallet **cannot receive** this asset. `true` with `"0"` means it is ready to receive. |
| `balance` | Horizon's balance string, or `"0"` when there is no trustline. |
| `kyc_status` / `kyc_approved` | Always filled in, even when the wallet is not activated. |

**Errors**

| Status | Code | When |
|---|---|---|
| 403 | `account_inactive` | Account is disabled |
| 409 | `wallet_missing` | User has no wallet keypair yet |
| 502 | `horizon_unavailable` | Horizon could not be reached |

### `GET /api/v1/wallet/balances` — Nest

Same data as above, in the Nest envelope, plus `test_top_up` (true when testnet top-ups are enabled). When the wallet is not activated it returns `200` with `activated: false`, `balances: []` and the message `"Wallet is not activated yet"`.

```json
{
  "status": 200,
  "success": true,
  "message": "Balances retrieved successfully",
  "data": {
    "public_key": "GDES…KZVN",
    "balances": [
      { "asset_code": "NGNC", "balance": "15000.0000000", "trustline": true },
      { "asset_code": "USDC", "balance": "0", "trustline": false },
      { "asset_code": "XLM",  "balance": "0", "trustline": true }
    ],
    "activated": true,
    "kyc_status": "APPROVED",
    "kyc_approved": true,
    "test_top_up": false
  }
}
```

### `GET /api/v1/wallet/balance/:user_uuid/:asset_code` — Nest

Balance of one asset (`NGNC`, `USDC`, `GHSC` or `XLM`). Returns `"0"` both when the wallet has no trustline and when it has a trustline with nothing in it. Use `/wallet/balances` if you need to tell those apart.

```json
{
  "status": 200,
  "success": true,
  "message": "Balance retrieved successfully",
  "data": { "user_uuid": "…", "asset_code": "USDC", "balance": "42.5000000" }
}
```

### `GET /api/v1/wallet/get-stellar-wallet/:user_uuid` — Nest

Returns the wallet address, network and **raw Horizon balance lines**, including `buying_liabilities`, `selling_liabilities`, `limit` and similar fields. Returns `400` if the account is not active on-chain.

```json
{
  "status": 200,
  "success": true,
  "message": "Wallet details retrieved successfully",
  "data": {
    "wallet": {
      "address": "GDES…KZVN",
      "network": "TESTNET",
      "balances": [
        {
          "balance": "15000.0000000",
          "limit": "10000000.0000000",
          "buying_liabilities": "0.0000000",
          "selling_liabilities": "0.0000000",
          "asset_type": "credit_alphanum4",
          "asset_code": "NGNC",
          "asset_issuer": "G…"
        },
        { "balance": "0.0000000", "asset_type": "native", "buying_liabilities": "0.0000000", "selling_liabilities": "0.0000000" }
      ]
    }
  }
}
```

---

## Transaction history

### `GET /api/v1/pay/wallet/transactions` — pay-api (recommended)

Returns the caller's recent history, newest first. It merges two sources:

1. **On-chain payments** from Horizon: `payment`, `path_payment_*` and `create_account`. A `create_account` is shown as an incoming XLM payment labelled "Wallet funded".
2. **pay-api's own payment records**. These include sends that are still pending, failed before signing, or were refunded, so the user sees every payment even if it never reached the chain.

When an on-chain entry has the same transaction hash as a pay-api payment, it takes that payment's `status` and `description` and gets a `payment_id`.

**Horizon:** `GET /accounts/{public_key}/payments?order=desc&limit={limit}&include_failed=false`

**Query**

| Param | Type | Default | Notes |
|---|---|---|---|
| `limit` | int | 20 | 1–100 |

**Response `200`**

```json
{
  "wallet_address": "GDES…KZVN",
  "transactions": [
    {
      "operationType": "payment",
      "amount": "10.0000000",
      "asset": "USDC",
      "hash": "3b9f…",
      "from": "GDES…KZVN",
      "to": "GA5Z…KZVN",
      "timestamp": "2026-10-14T09:12:44Z",
      "status": "confirmed",
      "description": "USDC sent to GA5Z…KZVN",
      "payment_id": "8c1e…"
    },
    {
      "operationType": "pay_fiat",
      "amount": "5000",
      "asset": "NGNC",
      "hash": "",
      "from": "GDES…KZVN",
      "to": null,
      "timestamp": "2026-10-13T17:02:10Z",
      "status": "pending",
      "description": "Bank transfer to ADA OBI",
      "payment_id": "41aa…"
    },
    {
      "operationType": "create_account",
      "amount": "0.0000000",
      "asset": "XLM",
      "hash": "a1c4…",
      "from": "GSPO…NSOR",
      "to": "GDES…KZVN",
      "timestamp": "2026-09-30T08:00:00Z",
      "status": "completed",
      "description": "Wallet funded"
    }
  ]
}
```

| `status` | Meaning |
|---|---|
| `completed` | On-chain entry with no pay-api payment linked to it |
| `pending` · `confirmed` · `failed` · `refunded` · `needs_review` | Status of the linked pay-api payment (see [USDC](#post-apiv1paypaymentsusdc--send-usdc)) |

`description` is one of: `Wallet funded`, `Sent`, `Received`, `<ASSET> sent to GABC…WXYZ`, `Bank transfer to <name>` or `Bank transfer`.

**Errors:** `400 invalid_limit`, `403 account_inactive`, `409 wallet_missing`, `502 horizon_unavailable`. A wallet that has not been activated returns an empty on-chain list, not an error.

### `GET /api/v1/wallet/all-transaction-history/:user_uuid` — Nest

Reads the **last 10 transactions** for the account and then fetches each transaction's operations. It filters out operations that are not value movements, such as sponsorship wrappers, `change_trust`, `create_account`, `manage_data` and `bump_sequence`. When the transaction is in Choppaddi's ledger, it adds the naira amount.

**Horizon:** `GET /accounts/{id}/transactions?limit=10&order=desc`, then `GET /transactions/{hash}/operations` for each transaction.

```json
{
  "status": 200,
  "success": true,
  "message": "All transactions fetched successfully",
  "data": {
    "walletAddress": "GDES…KZVN",
    "totalTransactions": 1,
    "transactions": [
      {
        "operationType": "payment",
        "amount": "2500.0000000",
        "ngn_amount": 2500,
        "amount_ngn": 2500,
        "asset": "NGNC",
        "hash": "9e0d…",
        "from": "GDES…KZVN",
        "to": "GVEN…DOR1",
        "timestamp": "2026-10-12T12:30:00Z",
        "status": "success",
        "description": "…"
      }
    ]
  }
}
```

### `GET /api/v1/wallet/outgoing-transfer-history/:user_uuid` — Nest

Covers the last 10 transactions. Returns `payment` operations **sent from** the wallet. The response is **grouped per transaction** (an array of arrays), and `asset` is Horizon's `asset_type` (such as `credit_alphanum4`), not the asset code.

```json
{
  "status": 200, "success": true, "message": "All transactions fetched successfully",
  "data": {
    "walletAddress": "GDES…KZVN",
    "totalTransactions": 1,
    "transactions": [[
      { "amount": "100.0000000", "asset": "credit_alphanum4", "timestamp": "…", "description": "Withdrawal", "status": "success" }
    ]]
  }
}
```

### `GET /api/v1/wallet/incoming-transfer-history/:user_uuid` — Nest

Covers the last **200** transactions. Returns `payment` operations **received by** the wallet, grouped per transaction. Here `asset` is the asset code.

```json
{
  "status": 200, "success": true, "message": "Incoming transactions fetched successfully",
  "data": {
    "paymentDetails": [[
      { "amount": "5000.0000000", "asset": "NGNC", "timestamp": "…", "description": "Deposited" }
    ]]
  }
}
```

> **Which one should I use?** For a wallet history screen, use `GET /pay/wallet/transactions`. It is paged by `limit`, makes one Horizon call, includes pending sends and returns flat results. The Nest history routes make one Horizon request per transaction and have fixed window sizes.

---

## Trustlines

On Stellar, a trustline lets an account **hold a non-native asset**. A wallet without a USDC trustline cannot receive USDC.

How trustlines are created in Choppaddi:

- **The sponsor pays.** Each trustline adds 0.5 XLM to the account's reserve. User wallets hold no XLM, so every `changeTrust` is wrapped in `beginSponsoringFutureReserves` / `endSponsoringFutureReserves` and the sponsor covers the reserve. See [Sponsorship](#sponsorship).
- **Horizon is checked first.** If the wallet already trusts the asset, the API returns `already_trustlined: true` without submitting anything.
- **Idempotent.** Every trustline uses the correlation id `nest:trustline:{ASSET}:{user_uuid}`. Retries replay the recorded result and never submit a second `changeTrust`.
- **Trust limit** defaults to `10000000`.
- **KYC is not required** to add a trustline or hold the asset. Sending USDC does require KYC.

### Which trustlines a wallet gets

| When | Asset | How |
|---|---|---|
| Wallet activation | The user's **market asset**: `NGNC` for Nigeria, `GHSC` for Ghana | Automatic, through `POST /wallet/activate-wallet/:uuid` |
| User chooses to enable USDC | `USDC` | `POST /pay/wallet/usdc/trustline` or `POST /wallet/usdc/trustline` |

To check whether a wallet has a trustline, read the `trustline` flag from [`GET /pay/wallet/balances`](#get-apiv1paywalletbalances--pay-api-recommended).

### `POST /api/v1/pay/wallet/usdc/trustline` — pay-api

Enables USDC on the caller's wallet. pay-api has no keys, so it forwards the request to Nest, which signs.

- **Auth:** Bearer token + live session
- **Body:** none

**Response `200`**

```json
{
  "asset_code": "USDC",
  "public_key": "GDES…KZVN",
  "already_trustlined": false,
  "transaction_hash": "c7f2…",
  "funded_amount": "5000",
  "funded_hash": "e41b…"
}
```

| Field | Notes |
|---|---|
| `already_trustlined` | `true` means nothing was submitted. `transaction_hash` is omitted. |
| `transaction_hash` | Hash of the sponsored `changeTrust` transaction |
| `funded_amount` / `funded_hash` | **Testnet only.** When a new USDC trustline is created on testnet, it is credited with 5,000 test USDC. These fields are left out entirely on mainnet. |

### `POST /api/v1/wallet/usdc/trustline` — Nest

Same operation, wrapped in the Nest envelope.

```json
{
  "status": 200,
  "success": true,
  "message": "USDC trustline established",
  "data": { "asset_code": "USDC", "public_key": "GDES…KZVN", "already_trustlined": false, "transaction_hash": "c7f2…" }
}
```

If the trustline already exists, the message is `"Wallet already has a USDC trustline"`.

**Errors (both routes)**

| Status | When |
|---|---|
| 404 | Asset not configured on this deployment, or wallet not initialised |
| 409 | Wallet not activated on-chain. `data.action_required: "ACTIVATE_WALLET"` |
| 409 | An earlier attempt with this correlation id has an unresolved outcome |

---

## USDC

| Action | Endpoint |
|---|---|
| Check balance and trustline | `GET /api/v1/pay/wallet/balances` |
| Enable USDC | `POST /api/v1/pay/wallet/usdc/trustline` |
| Send USDC | `POST /api/v1/pay/payments/usdc` |
| Payment status | `GET /api/v1/pay/payments/{id}` |
| List payments | `GET /api/v1/pay/payments?limit=` |
| History | `GET /api/v1/pay/wallet/transactions` |
| Testnet top-up | `POST /api/v1/wallet/usdc/test-top-up` |

### `POST /api/v1/pay/payments/usdc` — Send USDC

Sends USDC from the caller's wallet to any Stellar account.

- **Auth:** Bearer token + live session + **KYC approved**
- **Headers:** `Idempotency-Key` (required)
- **Fee to the user:** `0`. The sponsor pays the network fee through a fee-bump transaction.

**Request**

```json
{
  "destination_address": "GA5ZSEJYB37JRC5AVCIA5MOP4RHTM335X2KGX3IHOJAPP5RE34K4KZVN",
  "amount": "25.50",
  "memo": "104729",
  "transaction_pin": "123456"
}
```

| Field | Rules |
|---|---|
| `destination_address` | Stellar account `G…` (56 characters). It cannot be your own wallet. |
| `amount` | Positive decimal **string**, at most 7 decimal places |
| `memo` | Optional. Text memo of at most 28 **bytes**. Exchanges usually require one. |
| `transaction_pin` | 6 digits. Nest verifies it. It is never stored or logged. |

Unknown fields are rejected.

**Horizon checks before anything is recorded**

These checks catch failures that would otherwise show up as an unclear signing error:

1. `GET /accounts/{sender}`: the wallet is activated, has a USDC trustline (correct code **and** issuer) and holds at least `amount`.
2. `GET /accounts/{destination}`: the destination exists and has a USDC trustline.

**Flow**

```
validate → KYC → verify PIN → Horizon checks → record payment (pending)
        → Nest signs + submits (fee-bumped by sponsor) → store tx_hash
        → enqueue payment:confirm → worker reads GET /transactions/{hash} → confirmed | failed
```

**Response `201`**

```json
{
  "id": "8c1e2f4a-…",
  "kind": "send",
  "rail": "usdc",
  "status": "pending",
  "asset": "USDC",
  "amount": "25.5",
  "fee": "0",
  "destination": "GA5Z…KZVN",
  "memo": "104729",
  "tx_hash": "3b9f…",
  "created_at": "2026-10-15T10:00:00Z",
  "updated_at": "2026-10-15T10:00:01Z",
  "currency": "USDC",
  "stellar_tx_hash": "3b9f…",
  "message": "Sent — confirming on the network"
}
```

| Status code | Meaning |
|---|---|
| `201` | Signed and submitted. Status is `pending` until the worker confirms it. |
| `200` | Same `Idempotency-Key` as an earlier request. Returns the original payment. |
| `202` | Signing result unknown (Nest timed out or returned a 5xx). Status is `needs_review`. **Do not retry with a new key.** |

**Payment statuses**

| Status | `message` |
|---|---|
| `pending` (no hash) | Sending… |
| `pending` (with hash) | Sent — confirming on the network |
| `confirmed` | Payment completed |
| `failed` | Payment failed |
| `refunded` | The transfer failed and your funds were returned |
| `needs_review` | We couldn't confirm this payment; our team is checking it |

**Errors**

| Status | Code | When |
|---|---|---|
| 400 | `invalid_destination` · `invalid_amount` · `invalid_memo` · `invalid_pin` · `invalid_body` | Validation |
| 400 | `self_transfer` | Destination is your own wallet |
| 400 | `wallet_not_activated` | Sender account is not on-chain |
| 400 | `usdc_not_enabled` | Sender has no USDC trustline |
| 400 | `insufficient_balance` | USDC balance is lower than `amount` |
| 400 | `destination_not_found` | Destination account does not exist |
| 400 | `destination_no_usdc` | Destination has no USDC trustline |
| 400 | `Idempotency-Key` error | Header missing or malformed |
| 403 | `kyc_required` | `details.action_required: "COMPLETE_KYC"` |
| 4xx | `pin_invalid` · `pin_frozen` · `pin_locked` · `pin_not_set` | Returned from Nest |
| 409 | `send_in_progress` | Another send from this wallet is still being processed |
| 502 | `horizon_unavailable` | Horizon could not be reached |
| 503 | `store_unavailable` | Payments database unavailable |

### `GET /api/v1/pay/payments/{id}` and `GET /api/v1/pay/payments`

Returns one payment, or a list newest first (`?limit=1..100`, default 20) wrapped as `{ "payments": [ … ] }`. Results are limited to the caller's own payments.

### `POST /api/v1/wallet/usdc/test-top-up` — Nest (testnet only)

Mints test USDC into the caller's own wallet. Only available when Horizon is testnet **and** `ALLOW_SIMULATED_DEPOSITS=true`. Otherwise it returns `404`.

```json
// Request
{ "amount": "100" }

// Response 200
{
  "status": 200, "success": true, "message": "100 USDC added",
  "data": { "asset_code": "USDC", "amount": "100", "transaction_hash": "…" }
}
```

| Status | When |
|---|---|
| 400 | Amount is not between 0.01 and 10,000, or has more than 7 decimal places |
| 404 | Not testnet, or top-ups are disabled |
| 409 | `Turn on USDC before topping up`: no USDC trustline |
| 502 | Mint transaction failed |

---

## NGNC

NGNC is the naira balance. Nigerian users get the NGNC trustline automatically when their wallet is activated.

| Action | Endpoint |
|---|---|
| Activate wallet (create account + NGNC trustline) | `POST /api/v1/wallet/activate-wallet/:uuid` |
| Balance | `GET /api/v1/pay/wallet/balances` or `GET /api/v1/wallet/balance/:user_uuid/NGNC` |
| History | `GET /api/v1/pay/wallet/transactions` |
| Withdrawal quote | `GET /api/v1/pay/withdrawals/preview?amount=` |
| Withdraw to bank | `POST /api/v1/pay/withdrawals` |

### `POST /api/v1/wallet/activate-wallet/:uuid` — Nest

Creates the user's Stellar account on-chain and adds their market asset trustline (NGNC or GHSC). Both steps are sponsored. `:uuid` is a user, vendor or rider UUID.

- **Auth:** build API keys, not a Bearer token. Send `x-api-public` and `x-api-secret`. The key pair decides the entity type (USER, VENDOR or RIDER).
- **Horizon:** `GET /accounts/{id}` to check whether the account is already active, then two sponsored transactions (`createAccount`, then `changeTrust`).
- The asset comes from the user's **jurisdiction**, not their phone prefix.

```json
{
  "status": 200, "success": true, "message": "Wallet successfully activated",
  "data": { "entity_type": "USER", "entity_uuid": "…", "user_uuid": "…" }
}
```

| Status | When |
|---|---|
| 400 | `Wallet already activated`. `data` includes `wallet_address` and `network` |
| 403 | Caller is not allowed to activate this entity type |
| 404 | Entity not found |
| 409 | Jurisdiction could not be resolved. The client should ask the user for their country. |
| 501 | Wallets are not available in that jurisdiction yet |

### `GET /api/v1/pay/withdrawals/preview?amount=5000`

Returns the fee and the amount that will be paid out. Nothing moves.

```json
{ "amount": "5000", "fee": "50", "fee_rate": 0.01, "payout_amount": "4950", "currency": "NGN", "asset": "NGNC" }
```

Limits: **₦100 – ₦1,000,000**, at most 2 decimal places. Errors: `invalid_amount`, `amount_out_of_range`, `amount_too_low`, `fee_not_configured` (503).

### `POST /api/v1/pay/withdrawals`

Pays NGN to the caller's **saved** bank account by debiting NGNC.

- **Auth:** Bearer token + live session + **KYC approved**
- **Headers:** `Idempotency-Key` (required)

```json
{ "amount": "5000", "transaction_pin": "123456" }
```

Returns `201` with a payment object (`kind: "withdrawal"`, `rail: "fiat"`, `asset: "NGNC"`, `payout_amount`, `account_name`). Returns `202` if Nest's result is unknown. In that case the worker keeps checking Nest until it knows the outcome. Check progress with `GET /pay/payments/{id}`, which refreshes from Nest while the withdrawal is still in flight.

---

## Sponsorship

Choppaddi uses two Stellar sponsorship features so that users never need to hold XLM.

### 1. Sponsored reserves (account + trustlines)

Every Stellar account needs a minimum XLM balance (the **base reserve**), and each trustline adds to it. The **sponsor account** pays these reserves for the user using [CAP-33 sponsored reserves](https://developers.stellar.org/docs/learn/encyclopedia/transactions-specialized/sponsored-reserves).

**Account creation** (wallet activation). The transaction source is the sponsor account.

```
beginSponsoringFutureReserves(sponsoredId = user)
createAccount(destination = user, startingBalance = "0")
endSponsoringFutureReserves(source = user)
```

**Trustline**

```
beginSponsoringFutureReserves(sponsoredId = user)
changeTrust(source = user, asset, limit = "10000000")
endSponsoringFutureReserves(source = user)
```

Both transactions are signed by **the sponsor and the user**. The user signs because `endSponsoringFutureReserves` is sourced from the user's account. Accounts start with a balance of **0 XLM**, which is why `create_account` appears in history with amount `0`.

### 2. Fee sponsorship (fee bumps)

Payments such as USDC sends and NGNC transfers are built with the **user's account as the source** and then wrapped in a **fee-bump transaction** paid by the sponsor. The user pays no fee. pay-api records `fee: "0"` for USDC sends.

### Which endpoints use sponsorship

| Endpoint | Sponsored reserve | Fee bump |
|---|---|---|
| `POST /wallet/activate-wallet/:uuid` | ✅ account + market trustline | — (sponsor is the source) |
| `POST /pay/wallet/usdc/trustline` | ✅ USDC trustline | — (sponsor is the source) |
| `POST /wallet/usdc/trustline` | ✅ USDC trustline | — (sponsor is the source) |
| `POST /pay/payments/usdc` | — | ✅ |
| `POST /pay/withdrawals` | — | ✅ (NGNC debit) |

There is **no public endpoint for managing sponsorship**. It happens inside the internal signing service, which is not exposed to clients. Every sponsored operation is written to an audit log under a correlation id, so retries replay instead of resubmitting.

> **Note:** The `/api/v1/sponsor` admin routes manage **marketing sponsors and partners** (name, logo, website). They are not related to Stellar sponsorship.

### Sponsor balance monitoring

An empty sponsor account means **nothing can be submitted**: no payments, trustlines or activations. Nest checks the sponsor's XLM balance on Horizon every **30 minutes** (`GET /accounts/{SPONSOR_PUBLIC_KEY}`):

| Balance | Action |
|---|---|
| `< SPONSOR_MIN_XLM_CRITICAL` (default 5) | Sentry **error** ("transactions will start failing") |
| `< SPONSOR_MIN_XLM_WARNING` (default 20) | Sentry **warning** |
| Horizon unreachable | Logged only, no alert |

Set `SPONSOR_BALANCE_MONITOR=disabled` to turn the check off.

---

## Real-time updates

Choppaddi does **not** keep a Horizon streaming (SSE) connection open. Updates reach clients in three ways:

### 1. Background confirmation (pay-api worker)

After a USDC send is submitted, the worker job `payment:confirm` calls `GET /transactions/{hash}` on Horizon:

| Horizon result | Payment becomes |
|---|---|
| `successful: true` | `confirmed` |
| `successful: false` | `failed` |
| 404 (not in a ledger yet) or Horizon down | Retried with backoff, **up to 10 times** |
| Retries exhausted | `needs_review` |

A **reconcile sweep** also catches anything the worker missed:

| Rail | Rule |
|---|---|
| `usdc` | Pending with **no hash** after 5 min → flagged as stuck. Pending **with a hash** after 10 min → `payment:confirm` queued again. |
| `fiat` | Pending with no hash after 30 min → flagged for a person to check. |

### 2. WebSocket events

The socket service pushes these user events:

| Event | When | `data` |
|---|---|---|
| `user.deposit.{user_uuid}` | A deposit to the wallet completes or fails on-chain | `{ status: "completed" \| "failed", amount, asset_currency, transaction_hash \| error }` |
| `user.payment.{order_uuid}` | An order payment changes state | Order payment details |

When a client receives a `user.deposit.*` event, it should refresh `GET /pay/wallet/balances`.

### 3. Client polling

For USDC sends and withdrawals, poll the payment until it reaches a final state:

```
GET /api/v1/pay/payments/{id}
  → until status ∈ { confirmed, failed, refunded, needs_review }
```

Suggested pattern: poll every 2–3 s for the first 30 s, then every 10 s. After a final state, refresh balances and history.

---

## Horizon calls reference

| Horizon endpoint | Used by | Purpose |
|---|---|---|
| `GET /accounts/{id}` | Balances, USDC send pre-checks, trustline check, activation check, sponsor monitor | Balances and trustlines. **404 = account never funded** (not activated). |
| `GET /accounts/{id}/payments?order=desc&limit=N&include_failed=false` | pay-api history | Payments and `create_account` operations |
| `GET /accounts/{id}/transactions?order=desc&limit=N` | Nest history | Transactions for the account |
| `GET /transactions/{hash}/operations` | Nest history | Operations in each transaction |
| `GET /transactions/{hash}` | pay-api worker | Confirm a submitted payment. **404 = not in a ledger yet** |
| `POST /transactions` | Nest signer | Submit sponsored create-account, trustline and fee-bumped payments |

pay-api's Horizon client uses a **15 s timeout** and treats any non-404 status of 300 or above as an error, which it maps to `502 horizon_unavailable`.

---

## Error reference

### Common pay-api codes

| Status | Code | Meaning |
|---|---|---|
| 400 | `invalid_limit` | `limit` is not between 1 and 100 |
| 400 | `invalid_amount` | Bad amount, or an amount sent as a JSON number |
| 403 | `account_inactive` | Account is disabled |
| 403 | `kyc_required` | KYC is needed before moving money |
| 404 | `not_found` | Unknown route or payment |
| 409 | `wallet_missing` | User has no wallet yet |
| 409 | `send_in_progress` | Another send is still being processed |
| 502 | `horizon_unavailable` | Stellar network unreachable. Retry shortly. |
| 503 | `store_unavailable` | Database unavailable |

### Wallet not activated

| Service | How it shows up |
|---|---|
| pay-api balances | `200` with `activated: false` |
| pay-api history | `200` with no on-chain entries |
| pay-api USDC send | `400 wallet_not_activated` |
| Nest balances | `200` with `activated: false` |
| Nest trustline / top-up | `409` with `data.action_required: "ACTIVATE_WALLET"` |

To fix it, call `POST /api/v1/wallet/activate-wallet/:uuid`.
