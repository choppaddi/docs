# Choppaddi FKA Fastbuka Withdrawal System — API Integration Guide

This document describes how the withdrawal system is integrated, covering the **Transaction PIN** setup, **Bank Details** configuration, and the **Withdrawal** flow. The withdrawal system is already implemented in **vendor.fastbuka.com** and can be integrated into the **rider mobile app** (React Native) or other platforms.

---

## Live Reference: See It in Action

**You can log into the vendor site to see the full UI and flow:**

- **URL:** https://vendor.choppaddi.com  
- **Email:** `preswinwater@fastbuka.com`  
- **Password:** `Fastbuka@007`

After logging in:

1. Go to **Settings** (gear icon or profile menu)
2. **Transaction PIN** — `/settings/transaction-pin` — Set or update your 6-digit PIN
3. **Bank Details** — `/settings/bank-details` — Add your withdrawal bank account
4. **Earnings** — Withdraw funds using the "Withdraw" button

---

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Part 1: Transaction PIN](#part-1-transaction-pin)
4. [Part 2: Bank Details](#part-2-bank-details)
5. [Part 3: Withdrawal Flow](#part-3-withdrawal-flow)
6. [Complete Flow Summary](#complete-flow-summary)
7. [Rider App Integration Notes](#rider-app-integration-notes)
8. [Error Handling](#error-handling)

---

## Overview

The withdrawal system requires three setup steps before a user can withdraw:

| Step | Requirement | Purpose |
|------|-------------|---------|
| 1 | **Transaction PIN** | 6-digit PIN to authorize withdrawals and sensitive actions |
| 2 | **Bank Details** | Saved NGN bank account for receiving withdrawals |
| 3 | **Withdrawal** | Amount + PIN → funds sent via Flutterwave to saved bank account |

**Important:** Bank details and transaction PIN are stored per **User** (linked to `user_uuid`). Vendors and riders both use their underlying user's profile. The backend resolves the correct actor based on `vendor_uuid` or `rider_uuid` in the request.

---

## Prerequisites

- User must be **logged in** (JWT in `Authorization: Bearer <token>`)
- User must have an **activated wallet** (see [WALLET_API_INTEGRATION_GUIDE.md](./WALLET_API_INTEGRATION_GUIDE.md))
- User must have **sufficient balance** in their Stellar wallet (NGNC/NGN)

---

## Part 1: Transaction PIN

The Transaction PIN is a 6-digit code used to authorize withdrawals and other sensitive operations. It uses a **2-step flow** with email OTP.

### 1.1 Check PIN Status

**Endpoint:** `GET /api/v1/users/transaction-pin/status`  
**Auth:** JWT Bearer

**Response:**
```json
{
  "status": 200,
  "success": true,
  "data": {
    "has_pin": true
  }
}
```

- `has_pin: false` → User must set up a PIN before withdrawing
- `has_pin: true` → User can proceed with withdrawals

---

### 1.2 Create or Update PIN (2-Step Flow)

**Endpoint:** `PATCH /api/v1/users/transaction-pin/update`  
**Auth:** JWT Bearer

The same endpoint handles both **creating** (when no PIN exists) and **updating** (when changing an existing PIN).

#### Step 1: Request OTP

Send an **empty body** to receive a 6-digit OTP via email.

**Request:**
```http
PATCH /api/v1/users/transaction-pin/update
Authorization: Bearer <token>
Content-Type: application/json

{}
```

**Response:**
```json
{
  "status": 200,
  "success": true,
  "message": "Verification code sent to your email"
}
```

#### Step 2: Submit OTP + New PIN

After the user receives the OTP (check email), submit OTP, new PIN, and confirmation.

**Request:**
```http
PATCH /api/v1/users/transaction-pin/update
Authorization: Bearer <token>
Content-Type: application/json

{
  "verification_code": "123456",
  "new_pin": "234567",
  "confirm_new_pin": "234567"
}
```

**Response:**
```json
{
  "status": 200,
  "success": true,
  "message": "Transaction PIN updated successfully"
}
```

**Validation Rules:**
- `verification_code`: Exactly 6 digits
- `new_pin` / `confirm_new_pin`: Exactly 6 digits, must match
- Weak PINs are rejected (e.g. `123456`, `111111`, sequential, repeated digits)

---

### 1.3 Verify PIN (Optional)

**Endpoint:** `POST /api/v1/users/transaction-pin/verify`  
**Auth:** JWT Bearer

Use this to verify the user knows their PIN before initiating a withdrawal (optional; the withdraw endpoint also validates the PIN).

**Request:**
```json
{ "pin": "234567" }
```

**Response:**
```json
{
  "status": 200,
  "success": true,
  "message": "Transaction PIN verified successfully"
}
```

---

## Part 2: Bank Details

Bank details are used for **withdrawal destination only**. They are stored securely and validated with Flutterwave before saving. The flow is **3 steps**: validate account → request OTP → save with OTP.

### 2.1 Fetch Banks List (Optional)

If you need a dropdown of Nigerian banks:

**Endpoint:** `POST /api/v1/payment/fw/fetch/banks?country=NG`  
**Auth:** JWT Bearer  
**Body:** Empty or `{}`

**Response:**
```json
{
  "status": 200,
  "success": true,
  "data": [
    { "id": 1, "name": "Access Bank", "code": "044" },
    ...
  ]
}
```

---

### 2.2 Validate Bank Account

Before saving, validate the account with Flutterwave to get the account name.

**Endpoint:** `POST /api/v1/payment/fw/validate/bank`  
**Auth:** JWT Bearer

**Request:**
```json
{
  "account_bank": "Access Bank",
  "account_number": "0123456789"
}
```

- `account_bank`: Bank name (e.g. "Access Bank", "GTBank") **or** bank code (e.g. "044")
- `account_number`: 10-digit NGN account number

**Response:**
```json
{
  "status": 200,
  "success": true,
  "data": {
    "account_name": "John Doe",
    "account_number": "0123456789",
    "bank_code": "044"
  }
}
```

Store `account_name` from the response; you will need it when saving bank details.

---

### 2.3 Get Current Bank Profile

**Endpoint:** `GET /api/v1/users/bank-profile`  
**Auth:** JWT Bearer

**Response (has bank details):**
```json
{
  "status": 200,
  "success": true,
  "data": {
    "has_bank_profile": true,
    "profile": {
      "bank_name": "Access Bank",
      "bank_code": "044",
      "account_number": "0123456789",
      "account_name": "John Doe"
    }
  }
}
```

**Response (no bank details):**
```json
{
  "status": 200,
  "success": true,
  "data": {
    "has_bank_profile": false,
    "profile": null
  }
}
```

---

### 2.4 Add or Update Bank Details (2-Step Flow)

**Endpoint:** `PATCH /api/v1/users/bank-profile`  
**Auth:** JWT Bearer

#### Step 1: Request OTP

Send **empty body** `{}` to receive a 6-digit OTP via email.

**Request:**
```http
PATCH /api/v1/users/bank-profile
Authorization: Bearer <token>
Content-Type: application/json

{}
```

**Response:**
```json
{
  "status": 200,
  "success": true,
  "message": "Verification code sent to your email"
}
```

#### Step 2: Submit OTP + Bank Details

After validating the account (2.2) and receiving the OTP, submit everything together.

**Request:**
```json
{
  "verification_code": "123456",
  "bank_name": "Access Bank",
  "account_number": "0123456789",
  "account_name": "John Doe"
}
```

- `bank_code` is optional if `bank_name` is provided (backend resolves it)
- `account_name` should come from the Flutterwave validation response

**Response:**
```json
{
  "status": 200,
  "success": true,
  "message": "Bank profile updated successfully"
}
```

---

### 2.5 Delete Bank Profile (Requires PIN)

**Endpoint:** `DELETE /api/v1/users/bank-profile`  
**Auth:** JWT Bearer

**Request:**
```json
{
  "transaction_pin": "234567"
}
```

---

## Part 3: Withdrawal Flow

The withdrawal flow has **3 steps** in the UI:

1. **Enter amount** → Fetch bank details, validate balance
2. **Preview** → Call `preview-withdrawal` to get fee breakdown
3. **Confirm** → User enters PIN → Call `fw/withdraw/bank` to process

### 3.1 Preview Withdrawal (Fee Calculation)

**Endpoint:** `POST /api/v1/payment/preview-withdrawal`  
**Auth:** JWT Bearer

**Request (Vendor):**
```json
{
  "amount": 10000,
  "currency": "NGN",
  "vendor_uuid": "vendor-uuid-here"
}
```

**Request (Rider):**
```json
{
  "amount": 10000,
  "currency": "NGN",
  "rider_uuid": "rider-uuid-here"
}
```

**Response:**
```json
{
  "status": 200,
  "success": true,
  "data": {
    "amount": 10000,
    "currency": "NGN",
    "fee_rate": 0.05,
    "fee_percentage": "5%",
    "fee_amount": 500,
    "net_amount": 9500,
    "bank_details": {
      "bank_name": "Access Bank",
      "bank_code": "044",
      "account_number": "0123456789",
      "account_name": "John Doe"
    }
  }
}
```

**Notes:**
- Fee calculation differs for vendors vs riders (vendor fees may be based on a different formula)
- User must have saved bank details; otherwise the request fails
- Use `fee_info.gross_amount` (or `amount`) when calling the actual withdraw endpoint

---

### 3.2 Process Withdrawal

**Endpoint:** `POST /api/v1/payment/fw/withdraw/bank`  
**Auth:** JWT Bearer

**Request:**
```json
{
  "amount": 10000,
  "currency": "NGN",
  "vendor_uuid": "vendor-uuid-here",
  "transaction_pin": "234567"
}
```

For riders:
```json
{
  "amount": 10000,
  "currency": "NGN",
  "rider_uuid": "rider-uuid-here",
  "transaction_pin": "234567"
}
```

**Important:**
- Provide **either** `vendor_uuid` **or** `rider_uuid`, not both
- `amount` should be the **gross amount** (before fees) — same as `amount` from the preview
- Bank details are **not** sent in the request; the backend uses the saved bank profile
- `transaction_pin` is **required**

**Response:**
```json
{
  "status": 200,
  "success": true,
  "message": "Withdrawal initiated successfully",
  "data": {
    "reference": "unique-withdrawal-reference",
    "status": "PENDING",
    ...
  }
}
```

**What happens:**
1. Backend verifies transaction PIN
2. Backend checks balance (Stellar wallet)
3. Backend debits wallet (NGNC → NGN conversion)
4. Backend initiates Flutterwave transfer to saved bank account
5. User receives funds (typically within 24 hours)

---

## Complete Flow Summary

### Setup (One-time)

```
1. Check transaction-pin/status
   → If has_pin: false
     a. PATCH transaction-pin/update {}  (request OTP)
     b. PATCH transaction-pin/update { verification_code, new_pin, confirm_new_pin }

2. Check bank-profile
   → If has_bank_profile: false
     a. POST fw/validate/bank { account_bank, account_number }  (get account_name)
     b. PATCH bank-profile {}  (request OTP)
     c. PATCH bank-profile { verification_code, bank_name, account_number, account_name }
```

### Withdrawal (Each Time)

```
1. GET bank-profile  (ensure user has bank details)
2. POST preview-withdrawal { amount, currency, vendor_uuid | rider_uuid }
   → Show fee breakdown to user
3. User confirms and enters PIN
4. POST fw/withdraw/bank { amount, currency, vendor_uuid | rider_uuid, transaction_pin }
5. On success: refresh wallet balance
```

---

## Rider App Integration Notes

For the **rider mobile app**:

1. **Entity:** Use `rider_uuid` (not `vendor_uuid`) in preview and withdraw requests
2. **Rider UUID:** Available from the rider profile after login (rider record linked to user)
3. **User UUID:** Still needed for bank-profile and transaction-pin (they are per user; rider’s user is the same)
4. **Settings screens:** Implement:
   - Transaction PIN: create/update flow (2-step)
   - Bank Details: add/update flow (3-step: validate → OTP → save)
5. **Withdrawal screen:** Same 3-step flow as vendor: amount → preview → confirm with PIN
6. **Balance:** Use `GET /api/v1/wallet/get-stellar-wallet/{user_uuid}` — rider uses `user_uuid` from their user record

### Rider Withdrawal Payload Example

```json
{
  "amount": 5000,
  "currency": "NGN",
  "rider_uuid": "rider-uuid-from-rider-profile",
  "transaction_pin": "234567"
}
```

---

## Error Handling

| Scenario | HTTP | Message | Action |
|----------|------|---------|--------|
| No PIN set | 400 | "Transaction PIN not set" | Redirect to set up PIN |
| Invalid PIN | 400 | "Invalid transaction PIN" | Ask user to re-enter |
| No bank details | 400 | "No bank profile" / "Bank details not found" | Redirect to add bank details |
| Insufficient balance | 400 | "Insufficient balance" | Show balance, reduce amount |
| Invalid OTP | 400 | "Invalid or expired verification code" | Request new OTP |
| Weak PIN | 400 | "PIN is too weak" | Suggest stronger PIN |
| Bank validation failed | 400 | (Flutterwave error) | Check account number and bank |
| Unauthorized | 401 | — | Refresh token or re-login |

---

## Vendor UI Reference (vendor.fastbuka.com)

| Screen | Path | Purpose |
|--------|------|---------|
| Settings | `/settings` | General settings |
| Transaction PIN | `/settings/transaction-pin` | Create/update 6-digit PIN |
| Bank Details | `/settings/bank-details` | Add/update withdrawal bank account |
| Earnings | (earnings/dashboard) | View balance, "Withdraw" opens withdrawal modal |

**Withdrawal Modal Flow:**
1. **WithdrawFundsNew** — Enter amount, see bank details, "Preview Withdrawal"
2. **ConfirmWithdrawalNew** — See fee breakdown, enter PIN, "Process Withdrawal"

---

## API Endpoints Quick Reference

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/v1/users/transaction-pin/status` | GET | Check if PIN is set |
| `/api/v1/users/transaction-pin/update` | PATCH | Create/update PIN (2-step) |
| `/api/v1/users/transaction-pin/verify` | POST | Verify PIN |
| `/api/v1/users/bank-profile` | GET | Get saved bank details |
| `/api/v1/users/bank-profile` | PATCH | Add/update bank (2-step) |
| `/api/v1/users/bank-profile` | DELETE | Remove bank (requires PIN) |
| `/api/v1/payment/fw/fetch/banks` | POST | List Nigerian banks |
| `/api/v1/payment/fw/validate/bank` | POST | Validate account, get account name |
| `/api/v1/payment/preview-withdrawal` | POST | Get fee breakdown |
| `/api/v1/payment/fw/withdraw/bank` | POST | Process withdrawal |

---

**Last Updated:** February 2025  
**Reference Implementation:** vendor.fastbuka.com  
**Demo Login:** preswinwater@fastbuka.com / Fastbuka@007
