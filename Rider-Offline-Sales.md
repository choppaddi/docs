# Rider Offline Sales — Mobile Integration Guide

Guide for integrating **rider offline-sales deposits** into the Choppaddi rider mobile app.

> **Scope:** Rider endpoints only. Admin/CMS pool balance, bank config, and withdrawals are out of scope for the mobile app.

### Reference implementation (rider web app)

| Item | URL |
|------|-----|
| Rider web app | https://rider.choppaddi.com |
| Offline Sales page | https://rider.choppaddi.com/offline-sales |

Use the live web flow as the UX/API reference while building the mobile screens.

---

## 1. What this feature does

Riders deposit cash collected offline into a **company offline-sales pool** via Flutterwave bank transfer.

| Fact | Detail |
|------|--------|
| Where money goes | Company offline-sales pool (not the rider’s personal wallet) |
| Payment method | Flutterwave virtual bank transfer |
| Verify payment? | **No dedicated verify API** — poll deposit history |
| Reference implementation | [https://rider.choppaddi.com/offline-sales](https://rider.choppaddi.com/offline-sales) |

---

## 2. Authentication

| Item | Value |
|------|--------|
| Header | `Authorization: Bearer <access_token>` |
| Required role | `RIDER` |
| Profile | Rider profile must exist for the authenticated user |

Use the same login / refresh-token flow as the rest of the rider app.

### Common auth errors

| Status | Meaning |
|--------|---------|
| `401` | Missing or invalid JWT |
| `403` | User is not a rider |
| `404` | Rider profile or user not found |

Example:

```json
{
  "status": 403,
  "success": false,
  "message": "Access denied: Rider role required"
}
```

---

## 3. Base URL

```
{API_BASE}/api/v1/rider-offline-sales
```

### Rider endpoints (mobile)

| Method | Path | Purpose |
|--------|------|---------|
| `POST` | `/deposit/bank` | Start bank-transfer deposit |
| `GET` | `/deposits` | Deposit history + payment verification poll |

---

## 4. Start deposit

### Request

```http
POST /api/v1/rider-offline-sales/deposit/bank
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "amount": 5000,
  "currency": "NGN"
}
```

| Field | Type | Rules |
|-------|------|--------|
| `amount` | number | Required. Min **100**, max **1,000,000** |
| `currency` | string | `"NGN"` or `"USD"`. Mobile should use **`"NGN"`** |

### Success response

```json
{
  "status": 200,
  "success": true,
  "message": "Offline-sales deposit charge initiated",
  "data": {
    "tx_ref": "FB-ROS-XXXXXXXXXXXXXXXXXXXX",
    "query": {
      "authorization": {
        "transfer_account": "1234567890",
        "transfer_bank": "Wema Bank",
        "account_name": "Choppaddi ...",
        "account_expiration": "2026-07-18 8:35:19 PM",
        "transfer_amount": "5000"
      }
    }
  }
}
```

### Transfer screen fields

Read from `data.query.authorization`:

| Field | UI use |
|-------|--------|
| `account_name` | Account name to display / copy |
| `transfer_account` | Account number |
| `transfer_bank` | Bank name |
| `transfer_amount` | Amount to transfer (or use entered amount) |
| `account_expiration` | Countdown (“Valid until”) |

Also persist:

| Field | UI use |
|-------|--------|
| `data.tx_ref` | Payment reference — required for verification |

### Important

- Initiating a deposit does **not** create a history row yet.
- History appears only after Flutterwave webhook settlement.
- Do **not** call Flutterwave from the mobile app.

### Error examples

```json
{
  "status": 400,
  "success": false,
  "message": "Charge initiation failed"
}
```

Validation failures (amount/currency) return Nest/class-validator `400` responses.

---

## 5. Deposit history (and payment verification)

### Request

```http
GET /api/v1/rider-offline-sales/deposits?page=1&limit=20
Authorization: Bearer <token>
```

| Query | Default | Notes |
|-------|---------|--------|
| `page` | `1` | Minimum 1 |
| `limit` | `20` | Clamped to 1–100 |

### Success response

```json
{
  "status": 200,
  "success": true,
  "message": "Rider offline-sales deposits retrieved",
  "data": {
    "items": [
      {
        "uuid": "...",
        "amount": 5000,
        "currency": "NGN",
        "status": "COMPLETED",
        "type": "DEPOSIT",
        "reference": "FB-ROS-XXXXXXXXXXXXXXXXXXXX",
        "description": "Rider offline-sales pool deposit via Flutterwave",
        "created_at": "2026-07-18T19:40:00.000Z",
        "metadata": {
          "purpose": "rider_offline_sales",
          "rider_uuid": "...",
          "pool": true
        }
      }
    ],
    "meta": {
      "total": 1,
      "page": 1,
      "limit": 20,
      "totalPages": 1
    }
  }
}
```

### Useful item fields for UI

| Field | Use |
|-------|-----|
| `amount` | Display amount |
| `status` | Badge / status text |
| `reference` | Match against `tx_ref` |
| `description` | Optional subtitle |
| `created_at` | Timestamp |

### Statuses

| Status | Meaning | UI suggestion |
|--------|---------|---------------|
| `PROCESSING` | Webhook received; pool credit in progress | Pending / in progress |
| `COMPLETED` | Settled successfully | Success |
| `FAILED` | Payment failed | Error |
| `PENDING` | Rare for this flow | Pending |

> The web app also treats `SUCCESSFUL` as success defensively. The database normally uses `COMPLETED`.

---

## 6. Recommended mobile UX flow

```
1. User enters amount (₦100 – ₦1,000,000)
2. Call POST /deposit/bank
3. Show transfer details + countdown from account_expiration
4. User pays the exact amount in their bank app
5. User taps "Payment made"
6. Poll GET /deposits until match OR timeout
7. On match → success + refresh history
8. On miss → "Payment not detected yet. Complete the transfer and try again."
```

### Verification rule

A deposit is confirmed when **both** are true:

1. `item.reference === tx_ref`
2. `item.status` is `COMPLETED` or `SUCCESSFUL`

### Suggested polling (matches rider web)

- **4** attempts
- **5 seconds** apart (~20 seconds total)
- Keep the user on the transfer screen until confirmed  
  (do **not** dismiss the screen on button tap alone)

### Pseudo-code

```ts
async function verifyPayment(txRef: string): Promise<boolean> {
  for (let i = 0; i < 4; i++) {
    const res = await api.get('/api/v1/rider-offline-sales/deposits', {
      params: { page: 1, limit: 20 },
    });

    const items = res.data?.data?.items ?? [];
    const found = items.find((tx) => {
      const status = String(tx.status || '').toUpperCase();
      return (
        (status === 'COMPLETED' || status === 'SUCCESSFUL') &&
        tx.reference === txRef
      );
    });

    if (found) return true;
    await sleep(5000);
  }
  return false;
}
```

---

## 7. How settlement works (backend — no mobile work)

1. Rider pays the Flutterwave virtual account.
2. Flutterwave sends webhook (`charge.completed`, status `successful`).
3. API credits the **offline-sales pool** (not the rider wallet).
4. A `DEPOSIT` transaction is created/updated with `reference = tx_ref`.
5. Status becomes `COMPLETED`.
6. Mobile poll finds the matching row.

| Concept | Value |
|---------|--------|
| Reference prefix | `FB-ROS-...` |
| Purpose tag | `rider_offline_sales` |

---

## 8. Do / Don’t

### Do

- Authenticate with a rider JWT
- Persist `tx_ref` while on the transfer screen
- Show an expiry countdown from `account_expiration`
- Poll history to confirm payment
- Show a deposit history list with status badges

### Don’t

- Call Flutterwave directly from the app
- Expect the rider wallet balance to increase
- Assume a history row exists immediately after `POST /deposit/bank`
- Integrate admin endpoints (`/admin/*`) into the rider app

---

## 9. Mobile implementation checklist

- [ ] `POST /deposit/bank` with `{ amount, currency: "NGN" }`
- [ ] Render account name / number / bank / amount / expiry
- [ ] Persist `tx_ref`
- [ ] “Payment made” → poll `GET /deposits`
- [ ] Match `reference` + `COMPLETED` (or `SUCCESSFUL`)
- [ ] History screen with status badges
- [ ] Handle `401` / `403` / `400` validation errors
- [ ] Copy-to-clipboard for account number / name / bank (recommended)

---

## 10. Reference: rider web client

Already live at:

- App: https://rider.choppaddi.com
- Offline Sales: https://rider.choppaddi.com/offline-sales

Client helpers:

```ts
// POST /api/v1/rider-offline-sales/deposit/bank
offlineSalesAPI.depositBank(amount, 'NGN');

// GET /api/v1/rider-offline-sales/deposits?page=&limit=
offlineSalesAPI.getDeposits(page, limit);
```

Source files:

- `rider.choppaddi.com/src/services/api.ts` → `offlineSalesAPI`
- `rider.choppaddi.com/src/pages/OfflineSales.tsx` → full UX flow

---
