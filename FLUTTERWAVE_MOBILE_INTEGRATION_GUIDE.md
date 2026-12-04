# Flutterwave Mobile Payments: Frontend Integration

This guide covers the frontend calls for Flutterwave mobile payment methods supported by the Choppaddi API. Flutterwave credentials and provider calls stay on the backend; the frontend must never call Flutterwave's charge API directly or include a Flutterwave secret key.

## Supported methods

| Country | Currency | Method | Required payment details |
| --- | --- | --- | --- |
| Ghana (`GH`) | GHS | Flutterwave Mobile Money | Network and mobile number |
| Nigeria (`NG`) | NGN | USSD (default) | Bank code |
| Nigeria (`NG`) | NGN | OPay | The user's phone number is taken from their Choppaddi account |

Nigeria is **not** wired to a Nigerian mobile-money-network charge. Flutterwave's NGN methods supported by this integration are USSD and OPay. Available methods also depend on Flutterwave merchant-account activation.

## API setup

Set the API base URL to the deployed Choppaddi API origin, for example:

```text
https://api.example.com
```

The endpoints below use the API's `/api/v1` prefix. Requests require the signed-in user's JWT:

```http
Authorization: Bearer <choppaddi_access_token>
Content-Type: application/json
```

All payment endpoints return JSON. Amounts are in major currency units (for example `100` GHS means GH₵100.00); do not send minor-unit/pesewa/kobo values.

## 1. Start a wallet top-up

### Ghana Mobile Money

Call:

```http
POST /api/v1/payment/fw/deposit/mobile-money
```

Example request:

```json
{
  "country": "GH",
  "amount": 100,
  "network": "MTN",
  "phone_number": "+233201234567"
}
```

Supported `network` values accepted by this API are `MTN`, `VODAFONE`, and `AIRTELTIGO`. Use the number format expected by Flutterwave for the selected network.

### Nigeria USSD

Call the same endpoint:

```http
POST /api/v1/payment/fw/deposit/mobile-money
```

Example request:

```json
{
  "country": "NG",
  "amount": 5000,
  "payment_method": "USSD",
  "account_bank": "058"
}
```

`payment_method` can be omitted for Nigeria; it defaults to `USSD`. `account_bank` must be a supported Flutterwave USSD bank code. The backend validates the code and returns Flutterwave's authorization details, which may include the USSD note or payment code.

### Nigeria OPay

Call the same endpoint:

```http
POST /api/v1/payment/fw/deposit/mobile-money
```

Example request:

```json
{
  "country": "NG",
  "amount": 5000,
  "payment_method": "OPAY"
}
```

The backend uses the phone number on the authenticated Choppaddi user profile. The frontend does not send an OPay phone number. On success, redirect the user to the returned authorization URL.

### Wallet top-up response

The response contains the amount/currency/reference and Flutterwave authorization information needed to continue. Depending on the method, authorization may be a redirect URL, a USSD note, or another provider-specific response:

```json
{
  "status": 200,
  "success": true,
  "message": "Payment initiated",
  "data": {
    "reference": "FB-DP-example-reference",
    "amount": 100,
    "currency": "GHS",
    "payment_type": "mobilemoneymtn",
    "payment_code": null,
    "authorization": {
      "mode": "callback"
    },
    "processor_response": "Transaction in progress",
    "status": "pending"
  }
}
```

Fields such as `payment_code`, `processor_response`, and authorization properties vary by provider. Read the actual response; do not assume every method returns the same authorization shape.

## 2. Pay for an order

Use the order-specific endpoint. The backend checks that the signed-in user owns the order and calculates the amount from the order; **do not send an amount**.

```http
POST /api/v1/payment/fw/order/{order_uuid}/mobile-money
```

Ghana example:

```json
{
  "country": "GH",
  "network": "MTN",
  "phone_number": "+233201234567"
}
```

Nigeria USSD example:

```json
{
  "country": "NG",
  "payment_method": "USSD",
  "account_bank": "058"
}
```

Nigeria OPay example:

```json
{
  "country": "NG",
  "payment_method": "OPAY"
}
```

The order currency must match the selected country: GHS for Ghana or NGN for Nigeria. If an order is already paid or has another pending payment, the API rejects the attempt.

## 3. Continue authorization and check payment status

After initiation:

1. Keep the returned `data.reference`.
2. If the response includes `data.authorization.redirect` (or another provider redirect field), open that URL using the platform's normal browser/deep-link flow.
3. If authorization includes a USSD note or payment code, display the returned instructions so the customer can complete payment.
4. Treat an initiation response with `data.status: "pending"` as **not paid**. Do not mark the wallet top-up or order successful in the frontend.
5. Poll the Choppaddi status endpoint while the user is waiting:

```http
GET /api/v1/payment/fw/mobile-payment/{reference}
```

This endpoint requires the same JWT and only returns a payment belonging to the authenticated user. Example response:

```json
{
  "status": 200,
  "success": true,
  "message": "Mobile payment status retrieved",
  "data": {
    "reference": "FB-DP-example-reference",
    "status": "PENDING",
    "amount": 100,
    "currency": "GHS",
    "payment_type": "mobilemoneymtn",
    "order_uuid": null,
    "processed_at": null
  }
}
```

Possible transaction states include `PENDING`, `PROCESSING`, `COMPLETED`, and `FAILED`. Continue waiting on `PENDING`/`PROCESSING`; show success only on `COMPLETED`; provide a retry/support path on `FAILED`.

For orders, the existing authenticated user-order endpoint can also be used to refresh the order's `payment_status`:

```http
GET /api/v1/order/user
```

The Flutterwave webhook is processed server-side. The frontend must not call the webhook endpoint, send a “payment successful” notification to the backend, or treat a Flutterwave redirect/callback as proof of payment. The backend verifies the transaction with Flutterwave before crediting a wallet or marking the order paid.

### Suggested polling behavior

Poll every 3–5 seconds while the payment screen is open, stop after a short bounded period (for example 2 minutes), and let the user refresh or return later if the provider is still processing. Do not initiate another order payment just because the first one is still pending; the API prevents a second concurrent order payment.

Example:

```ts
async function getMobilePaymentStatus(
  apiBaseUrl: string,
  token: string,
  reference: string,
) {
  const response = await fetch(
    `${apiBaseUrl}/api/v1/payment/fw/mobile-payment/${encodeURIComponent(reference)}`,
    {
      headers: {
        Authorization: `Bearer ${token}`,
        Accept: 'application/json',
      },
    },
  );

  const body = await response.json();
  if (!response.ok || !body.success) {
    throw new Error(body.message || 'Unable to retrieve payment status');
  }

  return body.data;
}
```

## Validation and error handling

- `400`: invalid country/method/network/bank code, mismatched order currency, or provider rejected initiation.
- `404`: order or payment reference is not available to the authenticated user.
- `409`: an order already has a payment in progress.
- `502`/`503`: provider response or connectivity issue. If the response includes a `reference`, check that reference's status before retrying; the charge may have reached Flutterwave even if the initiating request did not receive a usable response.
- A payment can remain pending while the customer authorizes it. Do not report it as failed just because the user closes the redirect or leaves the payment screen.

## Frontend checklist

- Use the Choppaddi JWT; never expose or store Flutterwave secret credentials in the client.
- Show only the methods applicable to the selected country and currency.
- For Ghana, collect network and mobile number. For Nigeria USSD, collect the bank selection/code. For Nigeria OPay, use the phone number already on the Choppaddi profile.
- Submit `amount` only for wallet top-ups; order checkout amount is derived by the backend.
- Preserve `reference` and use the Choppaddi status endpoint to poll.
- Mark the payment successful only after the backend reports `COMPLETED` (and, for order checkout, refresh the order state).
- Handle provider redirects and USSD authorization details from the response without hardcoding provider-specific URLs or instructions.
- Confirm with the Flutterwave account owner that Ghana Mobile Money, Nigeria OPay, and Nigeria USSD are enabled for the relevant merchant environment before production rollout.
