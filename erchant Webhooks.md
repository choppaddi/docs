# Merchant Webhooks

When a customer pays one of your payment links, Choppaddi sends your server a signed HTTPS `POST` within seconds of the payment confirming on Stellar. This guide covers setup, the events, retries and verifying signatures. Setup and payment links are in [Merchant Payments](Merchant%20Payments.md).

## Setup

1. In vendor.choppaddi.com → Payments → Settings, enter your **webhook URL** (https only; it must be publicly reachable).
2. Copy your **signing secret** (`chpwh_…`). It is shown once — when merchant payments are first set up, or when you rotate it. Store it like a password.
3. Press **Send test event** and check your server received a valid `webhook.test`.

## Delivery

- `POST` to your URL with `Content-Type: application/json`.
- Headers:
  - `Choppaddi-Event-Id` — the event's id (use it to ignore duplicates)
  - `Choppaddi-Event-Type` — e.g. `payment.succeeded`
  - `Choppaddi-Signature` — see [Verifying signatures](#verifying-signatures)
- **Answer with any 2xx within a few seconds.** Anything else, a timeout, or a connection error counts as a failure. Do your own processing after answering.
- Redirects are not followed.

### Retries

A failed delivery is retried after **10 s, 30 s, 2 min, 10 min, 30 min, 2 h and 6 h** (8 tries over about 9 hours). After the last one the event is marked *failed*; you can resend it from Payments → Settings → Recent deliveries, or with `POST /merchants/me/webhook/events/{id}/resend`.

Because of retries and resends, **the same event can arrive more than once** — deduplicate on `Choppaddi-Event-Id`.

## Events

### `payment.succeeded`

Sent once a link is **paid** (at least the amount asked arrived). Underpaid and duplicate payments don't send this event; they're listed under Payments → Received.

```json
{
  "id": "evt_8f0c2a1e-…",
  "type": "payment.succeeded",
  "created_at": "2026-11-27T09:00:02Z",
  "data": {
    "payment_id": "8f0c2a1e-…",
    "link_id": "6b1f…",
    "link_slug": "k7Q2mX9rTb",
    "description": "Party tray",
    "amount": "25000",
    "currency": "NGNC",
    "usdc_amount": "16.84",
    "usdc_received": "16.84",
    "local_amount": "25000",
    "method": "stellar",
    "stellar_tx_hash": "3a7e…",
    "ledger_closed_at": "2026-11-27T09:00:01Z",
    "simulated": false
  }
}
```

| Field | Meaning |
|---|---|
| `amount`, `currency` | The link's price: your currency's asset (`NGNC`, `GHSC`) or `USDC`. |
| `usdc_amount` | The USDC the customer was asked for. |
| `usdc_received` | The USDC that arrived (can be more than asked). |
| `local_amount` | Naira/cedi links: what you're credited. |
| `method` | `stellar`, or `near` for a payment from another chain. |
| `stellar_tx_hash` | The Stellar transaction that delivered the USDC — check it on [stellar.expert](https://stellar.expert). |
| `simulated` | `true` only for testnet's simulated cross-chain payments. |

### `webhook.test`

Sent by **Send test event**. `data` has `vendor_uuid` and a message.

## Verifying signatures

Every request carries:

```
Choppaddi-Signature: t=1795683602,v1=5b0e…c21f
```

`t` is the Unix time it was signed; `v1` is the hex HMAC-SHA256 of **`t` + `.` + the raw request body**, keyed with your signing secret. To verify:

1. Read the **raw body bytes** (before any JSON parsing).
2. Compute `HMAC-SHA256(secret, t + "." + body)` and hex-encode it.
3. Compare it to `v1` with a constant-time comparison.
4. Reject the request if `t` is more than 5 minutes from your clock (stops replays).

### Node.js (Express)

```js
const crypto = require("crypto");
const express = require("express");
const app = express();

app.post("/choppaddi/webhook", express.raw({ type: "application/json" }), (req, res) => {
  const header = req.get("Choppaddi-Signature") || "";
  const parts = Object.fromEntries(header.split(",").map((p) => p.trim().split("=")));
  const expected = crypto
    .createHmac("sha256", process.env.CHOPPADDI_WEBHOOK_SECRET)
    .update(`${parts.t}.${req.body}`)
    .digest("hex");
  const fresh = Math.abs(Date.now() / 1000 - Number(parts.t)) <= 300;
  const valid =
    parts.v1 && parts.v1.length === expected.length &&
    crypto.timingSafeEqual(Buffer.from(parts.v1), Buffer.from(expected));
  if (!fresh || !valid) return res.status(400).send("bad signature");

  res.sendStatus(200); // answer first, then process
  const event = JSON.parse(req.body);
  if (event.type === "payment.succeeded") {
    // mark the order paid, deduplicating on event.id
  }
});
```

### Python (Flask)

```python
import hashlib, hmac, os, time
from flask import Flask, request, abort

app = Flask(__name__)
SECRET = os.environ["CHOPPADDI_WEBHOOK_SECRET"].encode()

@app.post("/choppaddi/webhook")
def webhook():
    parts = dict(p.strip().split("=", 1) for p in request.headers.get("Choppaddi-Signature", "").split(","))
    body = request.get_data()  # raw bytes
    expected = hmac.new(SECRET, parts.get("t", "").encode() + b"." + body, hashlib.sha256).hexdigest()
    if abs(time.time() - int(parts.get("t", "0"))) > 300 or not hmac.compare_digest(parts.get("v1", ""), expected):
        abort(400)
    event = request.get_json()
    # handle event["type"], deduplicating on event["id"]
    return "", 200
```

### Go

```go
func verify(secret, header string, body []byte, now time.Time) bool {
	var ts, sig string
	for _, p := range strings.Split(header, ",") {
		k, v, _ := strings.Cut(strings.TrimSpace(p), "=")
		switch k {
		case "t":
			ts = v
		case "v1":
			sig = v
		}
	}
	unix, err := strconv.ParseInt(ts, 10, 64)
	if err != nil || math.Abs(now.Sub(time.Unix(unix, 0)).Seconds()) > 300 {
		return false
	}
	mac := hmac.New(sha256.New, []byte(secret))
	mac.Write([]byte(ts + "."))
	mac.Write(body)
	return hmac.Equal([]byte(sig), []byte(hex.EncodeToString(mac.Sum(nil))))
}
```

### Test vector

With secret `chpwh_test`, `t=1700000000` and body `{"a":1}`, `v1` is
`ae272d72058ca7d335d1f80273dd4df3284c71642eac63e8268211262c1800d3`
(`printf '1700000000.{"a":1}' | openssl dgst -sha256 -hmac chpwh_test`).

## Good practice

- Answer 2xx fast; process asynchronously.
- Deduplicate on `Choppaddi-Event-Id`.
- Don't trust the body without a valid signature; for large amounts, you can also confirm `stellar_tx_hash` on Stellar.
- Rotate the secret if it leaks (Payments → Settings → Rotate secret), then update your server.
