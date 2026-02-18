# Choppaddi FKA Fastbuka Wallet System — API Integration Guide

This document describes how the Stellar-based wallet system is integrated across Choppaddi platforms, including flows for new users, admin-approved entities (riders/vendors), and instructions for integrating the wallet into the **rider mobile app** (React Native).

---

## Table of Contents

1. [Overview](#overview)
2. [Entity Types & Wallet Lifecycle](#entity-types--wallet-lifecycle)
3. [API Endpoints](#api-endpoints)
4. [Authentication & Headers](#authentication--headers)
5. [Scenario 1: New User (Not Activated / Not Approved)](#scenario-1-new-user-not-activated--not-approved)
6. [Scenario 2: Activated / Approved User — Fetching Wallet](#scenario-2-activated--approved-user--fetching-wallet)
7. [Role-Based Activation Matrix](#role-based-activation-matrix)
8. [React Native (Rider App) Integration](#react-native-rider-app-integration)
9. [Error Handling](#error-handling)
10. [Reference: www & vendor Implementation](#reference-www--vendor-implementation)

---

## Overview

The wallet system uses **Stellar** for on-chain balances and transactions. Each user/vendor/rider has a Stellar wallet that must be **activated** on the Stellar network before it can be used. Activation differs by role:

| Role   | Wallet Creation        | Who Can Activate      |
|--------|------------------------|------------------------|
| USER   | At registration        | User (self)            |
| RIDER  | At registration        | Admin only             |
| VENDOR | When vendor is created | Admin only             |
| ADMIN  | —                      | Admin (for any entity) |

---

## Entity Types & Wallet Lifecycle

### USER (Customer)
- **Registration**: Stellar record created with keypair (wallet **not** yet activated on network).
- **Activation**: User can self-activate via the app using USER build keys.

### RIDER
- **Registration**: Stellar record created with keypair (wallet **not** yet activated).
- **Activation**: Only an **admin** can activate (typically when approving the rider in the CMS).
- Rider uses `user_uuid` for all wallet calls (from their linked User record).

### VENDOR
- **Registration**: No Stellar wallet at registration.
- **Wallet creation**: When the vendor record is created (admin approval flow).
- **Activation**: Only an **admin** can activate.

---

## API Endpoints

### Base URL
```
https://mainnet.fastbuka.com  (production)
http://localhost:3000     (development)
```

All endpoints are prefixed with `/api/v1`.

---

### 1. Get User Profile (obtain `user_uuid`)

**Endpoint:** `GET /api/v1/users/profile`  
**Auth:** JWT Bearer  
**Role:** USER, VENDOR, RIDER (each uses their own build keys)

**Response:**
```json
{
  "status": 200,
  "success": true,
  "message": "Profile retrieved successfully",
  "data": {
    "user": {
      "uuid": "user-uuid-here",
      "email": "user@example.com",
      "contact": "+234...",
      "username": "username",
      "first_name": "John",
      "other_names": "Doe",
      "last_name": "Doe",
      "avatar": null
    }
  }
}
```

**Note:** For riders, use this `uuid` as `user_uuid` for all wallet calls. The rider is linked to this user via `rider.user_uuid`.

---

### 2. Fetch Wallet (Get Balances)

**Endpoint:** `GET /api/v1/wallet/get-stellar-wallet/:user_uuid`  
**Auth:** JWT Bearer  
**Params:** `user_uuid` — the User UUID from profile/login

**Success (200):**
```json
{
  "status": 200,
  "success": true,
  "message": "Wallet details retrieved successfully",
  "data": {
    "wallet": {
      "address": "G...",
      "network": "testnet",
      "balances": [
        {
          "asset_type": "native",
          "balance": "100.0000000",
          "buying_liabilities": "0.0000000",
          "selling_liabilities": "0.0000000"
        },
        {
          "asset_type": "credit_alphanum4",
          "asset_code": "NGNC",
          "asset_issuer": "...",
          "balance": "500.0000000",
          "buying_liabilities": "0.0000000",
          "selling_liabilities": "0.0000000"
        }
      ]
    }
  }
}
```

**Errors:**
- `404` — `"Stellar wallet not initialized. Please activate your wallet first."`
- `404` — `"Wallet not activated"` (keys exist but not activated on Stellar)
- `404` — `"User not found"`

---

### 3. Activate Wallet (Only admin).

**Endpoint:** `POST /api/v1/wallet/activate-wallet/:uuid`  
**Auth:** Build keys (`x-api-public`, `x-api-secret`) — **no JWT required**  
**Params:** `uuid` — User UUID, Vendor UUID, or Rider UUID (admin resolves internally)

**Headers (required):**
```
x-api-public: <build-key-for-role>
x-api-secret: <build-key-for-role>
```

**Success (200):**
```json
{
  "status": 200,
  "success": true,
  "message": "Wallet successfully activated",
  "data": {
    "entity_type": "USER",
    "entity_uuid": "uuid-of-entity",
    "user_uuid": "uuid-of-user"
  }
}
```

**Errors:**
- `400` — `"Wallet already activated"`
- `403` — `"Vendors cannot activate wallets. Only admins can activate vendor wallets."`
- `403` — `"Riders cannot activate wallets. Only admins can activate rider wallets."`
- `404` — `"Entity not found"` or `"User not found"`
- `419` — Missing or invalid build keys

---

### 4. Additional Wallet Endpoints

| Endpoint | Method | Auth | Description |
|----------|--------|------|-------------|
| `/api/v1/wallet/balance/:user_uuid/:asset_code` | GET | JWT | Balance for specific asset (e.g. NGNC) |
| `/api/v1/wallet/all-transaction-history/:user_uuid` | GET | JWT | Full transaction history |
| `/api/v1/wallet/outgoing-transfer-history/:user_uuid` | GET | JWT | Outgoing transfers |
| `/api/v1/wallet/incoming-transfer-history/:user_uuid` | GET | JWT | Incoming transfers |

---

## Authentication & Headers

### JWT (Fetch Wallet, Profile, etc.)
```
Authorization: Bearer <access_token>
```

### Build Keys (Activate Wallet)
The `BuildGuard` uses build keys to determine the role. Each app has its own keys:

| App | Role | Build Key (example) |
|-----|------|---------------------|
| www.fastbuka.com | USER | `ec356f83-6384-41e5-bcb9-4021c81e9d8c` |
| vendor.fastbuka.com | VENDOR | `a4bb19ab-d886-482e-9f6d-abc91334efbe` |
| rider.fastbuka.com | RIDER | `c75f8310-d320-4233-9c94-d4f47cdaad32` |

For activate-wallet:
```
x-api-public: <rider-build-key>
x-api-secret: <rider-build-key>
```

**Important:** Riders cannot self-activate. The rider app must NOT call activate-wallet with rider keys — it will receive `403`. Only the admin (CMS) activates rider wallets.

---

## Scenario 1: New User (Not Activated / Not Approved)

### USER (Customer — www.fastbuka.com)

1. User registers → Stellar record created (keys in DB, not activated).
2. User logs in → receives JWT with `user.uuid`.
3. App calls `GET /api/v1/users/profile` → gets `user.uuid`.
4. App calls `GET /api/v1/wallet/get-stellar-wallet/{user_uuid}`.
5. API returns `404` with `"Stellar wallet not initialized"` or `"Wallet not activated"`.
6. App shows “Activate Wallet” modal.
7. User taps “Activate Wallet” → `POST /api/v1/wallet/activate-wallet/{user_uuid}` with USER build keys.
8. Success → App calls `GET /api/v1/wallet/get-stellar-wallet/{user_uuid}` again and displays balances.

### RIDER (Rider App)

1. Rider registers → Stellar record created (keys in DB, not activated).
2. Rider logs in → receives JWT with `user.uuid`.
3. App calls `GET /api/v1/users/profile` → gets `user.uuid`.
4. App calls `GET /api/v1/wallet/get-stellar-wallet/{user_uuid}`.
5. API returns `404` with `"Wallet not activated"`.
6. App shows “Pending Approval” or “Your wallet will be activated after admin approval” (do **not** show Activate button — riders cannot self-activate).
7. Admin approves rider in CMS → CMS calls:
   - `POST /api/v1/wallet/activate-wallet/{rider_uuid}` with ADMIN keys
   - `PATCH /api/v1/rider/admin/approve/{rider_uuid}`
8. Rider refreshes / reopens app → `GET /api/v1/wallet/get-stellar-wallet/{user_uuid}` succeeds and displays balances.

### VENDOR (Vendor App)

1. Vendor registers → no Stellar wallet yet.
2. Admin creates vendor → Stellar wallet created.
3. Admin activates wallet → `POST /api/v1/wallet/activate-wallet/{vendor_uuid}` with ADMIN keys.
4. Vendor logs in, fetches profile (user from vendor), then fetches wallet using the user’s `uuid`.

---

## Scenario 2: Activated / Approved User — Fetching Wallet

Once the wallet is activated:

1. **After login:** fetch profile to get `user.uuid`.
2. **Call:** `GET /api/v1/wallet/get-stellar-wallet/{user_uuid}` with JWT.
3. **On success:** store `data.wallet` (address, network, balances).
4. **UI:** display balances; `asset_type: "native"` = XLM, `asset_code: "NGNC"` = NGNC, etc.

### Balance Structure

```typescript
type Asset = {
  asset_type: string;      // "native" | "credit_alphanum4" | ...
  asset_code?: string;     // "NGNC", "NGN", etc.
  asset_issuer?: string;
  balance: string;
  buying_liabilities: string;
  selling_liabilities: string;
};
```

---

## Role-Based Activation Matrix

| Role   | Wallet Created At | Self-Activate? | Admin Activates? |
|--------|-------------------|----------------|------------------|
| USER   | Registration      | ✅ Yes         | ✅ Yes           |
| RIDER  | Registration      | ❌ No          | ✅ Yes           |
| VENDOR | Vendor creation   | ❌ No          | ✅ Yes           |
| ADMIN  | —                 | —              | ✅ (for any)     |

---

## React Native (Rider App) Integration

### 1. Environment

```env
API_BASE_URL=https://mainnet.fastbuka.com 
RIDER_API_KEY=cddd1453-4f24-498e-8172-422cd08492c2
```

### 2. API Client Setup

```typescript
// api/client.ts
import axios from 'axios';
import AsyncStorage from '@react-native-async-storage/async-storage';

const api = axios.create({
  baseURL: process.env.API_BASE_URL + '/api/v1',
  headers: {
    'Content-Type': 'application/json',
    'x-api-public': process.env.RIDER_API_KEY,
    'x-api-secret': process.env.RIDER_API_KEY,
  },
});

api.interceptors.request.use(async (config) => {
  const token = await AsyncStorage.getItem('ACCESS_TOKEN');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

export default api;
```

### 3. Wallet Hook

```typescript
// hooks/useWallet.ts
import { useState, useCallback } from 'react';
import api from '../api/client';

export type Asset = {
  asset_type: string;
  asset_code?: string;
  balance: string;
  buying_liabilities: string;
  selling_liabilities: string;
};

export type Wallet = {
  address: string;
  network: string;
  balances: Asset[];
};

type WalletState = {
  wallet: Wallet | null;
  loading: boolean;
  error: string | null;
  needsActivation: boolean;  // true when admin hasn't approved yet
};

export const useWallet = (userUuid: string | null) => {
  const [state, setState] = useState<WalletState>({
    wallet: null,
    loading: false,
    error: null,
    needsActivation: false,
  });

  const fetchWallet = useCallback(async () => {
    if (!userUuid) return;
    
    setState((s) => ({ ...s, loading: true, error: null, needsActivation: false }));
    
    try {
      const { data } = await api.get(`/wallet/get-stellar-wallet/${userUuid}`);
      
      if (data?.success && data?.data?.wallet) {
        setState({
          wallet: data.data.wallet,
          loading: false,
          error: null,
          needsActivation: false,
        });
        return { success: true, wallet: data.data.wallet };
      }
      
      setState((s) => ({ ...s, loading: false }));
      return { success: false };
    } catch (err: any) {
      const msg = err?.response?.data?.message || err?.message || 'Failed to fetch wallet';
      const isNotActivated = 
        msg?.toLowerCase().includes('wallet not activated') ||
        msg?.toLowerCase().includes('stellar wallet not initialized');
      
      setState({
        wallet: null,
        loading: false,
        error: msg,
        needsActivation: isNotActivated,
      });
      return { success: false, needsActivation: isNotActivated };
    }
  }, [userUuid]);

  return {
    ...state,
    fetchWallet,
  };
};
```

### 4. Usage in Rider Screens

```typescript
// screens/EarningsScreen.tsx
const EarningsScreen = () => {
  const { user } = useAuth();  // from login, contains user.uuid
  const { wallet, loading, error, needsActivation, fetchWallet } = useWallet(user?.uuid);

  useEffect(() => {
    if (user?.uuid) {
      fetchWallet();
    }
  }, [user?.uuid, fetchWallet]);

  if (loading) return <Loading />;
  
  if (needsActivation) {
    return (
      <View>
        <Text>Wallet Pending Activation</Text>
        <Text>
          Your wallet will be activated after admin approval. Please contact support if this persists.
        </Text>
      </View>
    );
  }

  if (error && !needsActivation) {
    return <ErrorView message={error} onRetry={fetchWallet} />;
  }

  const ngncBalance = wallet?.balances?.find(b => b.asset_code === 'NGNC' || b.asset_code === 'NGN')?.balance ?? '0';
  
  return (
    <View>
      <Text>Available Balance: NGN {ngncBalance}</Text>
      {/* Rest of earnings UI */}
    </View>
  );
};
```

### 5. Flow Summary for Rider App

| Step | Action |
|------|--------|
| 1 | Rider logs in → store JWT, get `user.uuid` from login response |
| 2 | Fetch profile: `GET /api/v1/users/profile` (optional, if needed) |
| 3 | Fetch wallet: `GET /api/v1/wallet/get-stellar-wallet/{user.uuid}` |
| 4 | If 404 + “wallet not activated” → show “Pending admin approval” |
| 5 | If 200 → show balances |
| 6 | Do not call activate-wallet from rider app (403) |

---

## Error Handling

| HTTP | Message | Action |
|------|---------|--------|
| 404 | `Stellar wallet not initialized` | Show activate UI (USER) or pending approval (RIDER/VENDOR) |
| 404 | `Wallet not activated` | Same as above |
| 404 | `User not found` | Re-auth / check user_uuid |
| 403 | Vendors/Riders cannot activate | Do not show Activate button |
| 401 | Unauthorized | Refresh token or redirect to login |
| 419 | Missing build keys | Add `x-api-public`, `x-api-secret` |

---

## Reference: www & vendor Implementation

### www.fastbuka.com (USER)
- `useManageUser` → `fetchUser`, `fetchWallet`, `activateWallet`
- On `fetchWallet` error with “Wallet not activated” → `openModal(ModalTypeEnum.WalletActivation)`
- `ActivateWallet` modal → `activateWallet(user.uuid)` → then `fetchWallet` again

### vendor.fastbuka.com (VENDOR)
- Same `fetchWallet` / `fetchUser` pattern
- On “wallet not activated” → `openModal(ModalTypeEnum.WalletNotActivated)` (admin must activate)

### cms2.fastbuka.com (ADMIN)
- `useApproveRider` → `POST /wallet/activate-wallet/{rider_uuid}` then `PATCH /rider/admin/approve/{rider_uuid}`
- Admin uses ADMIN build keys for activate-wallet

---

## Quick Reference: Rider App Checklist

- [ ] Use RIDER build keys for `x-api-public` and `x-api-secret` on all requests
- [ ] Use `user.uuid` from JWT/profile for wallet endpoints (not rider uuid)
- [ ] Do not call `activate-wallet` from rider app
- [ ] Handle 404 “wallet not activated” with “Pending approval” message
- [ ] Refresh wallet after app comes to foreground or when rider returns to earnings screen
- [ ] Store and refresh JWT; add it as `Authorization: Bearer <token>` for wallet endpoints

---
**API Version:** v1
