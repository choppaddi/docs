# Choppaddi Referral System — Requirements Document

**Version:** 1.4  
**Status:** Draft for implementation  
**Context:** Replace existing referral system; new flow tied to Vendors, Customers, and Riders with role-specific redemption rules.

**Terminology:** **Paddi Points** — the referral reward currency (replacing legacy BUKA Points); 1 Paddi Point = 2 NGN.

---

## 1. Executive Summary

The new referral system rewards referrers in **Paddi Points**. A referral is **valid** (and the referrer is credited Paddi Points) only when the **referred candidate completes their first order**; until then the referral remains **pending**. Redemption options differ by actor: **Riders** may only convert Paddi Points to cash and withdraw; **Vendors** may use Paddi Points for custom order delivery or cash out once Paddi Points are “ripe”; **Customers** may use Paddi Points for delivery-fee discount or to pay for other future platform services.

**Design decision (from product):** 1 referral (qualified) = **500 NGN** value = **250 Paddi Points** → **2 NGN per Paddi Point**. Cash conversion: configurable (e.g. 1000 Paddi Points = 1000 NGN or 10,000 Paddi Points = 1000 NGN to be confirmed; this doc uses **2 NGN per Paddi Point** as baseline).

---

## 2. Scope: What We Are Replacing

The **current** system (to be disregarded for this rework) includes:

- **ReferralSettings:** referrer/referee amounts in Naira, enabled flag.
- **Referral** model: referrer, referee, referral code, status (e.g. PENDING).
- **User.referral:** integer field (legacy).
- **RewardService:** Legacy **BUKA Points** integration for referral rewards (replaced by **Paddi Points** in the new system).
- **ReferralService:** code generation, linking, reward calculation.

The **new** system will:

- **Reuse existing referral code generation** — no change to how referral codes are created or assigned.
- Introduce a **unified Paddi Points balance** (and optionally ledger) per actor (customer, vendor, rider).
- Use **Paddi Points** as the single reward currency with a fixed **NGN-per-Paddi Point** rate (2 NGN per Paddi Point as agreed).
- Apply **role-specific redemption rules** (see below).
- **Ripening** for vendor Paddi Points: Paddi Points become redeemable when the referred **customer** completes their **first order** (same event that credits them). Referrals are **customers only** (referee must place an order to validate).

---

## 3. Actors and Eligibility

**Referrals are customers only.** The referee (the person who was referred) must be a **customer**, because the referral is validated and Paddi Points are credited only when the referee **places their first order**. Vendors and riders do not “place orders” in this sense, so they cannot be referees. Only “refer a **customer**” is in scope.

| Actor     | Can refer? | Who they can refer | Earns Paddi Points when |
|----------|------------|--------------------|-------------------|
| Customer | Yes        | New **customers** only | Referee (customer) completes **first order** → referral valid, Paddi Points credited |
| Vendor   | Yes        | New **customers** only | Same as above     |
| Rider    | Yes        | New **customers** only | Same as above     |

- **Referrer:** The user (customer, vendor, or rider) who shares the referral code.
- **Referee:** The new **customer** who signs up using the referral code. **Referees are always customers** — not vendors, not riders — since only customers place orders and the referral is validated on first order.
- **Referral status:** When a referee (customer) signs up with a referral code, the referral is created in **PENDING** status. The referral becomes **VALID** (and the referrer is credited 250 Paddi Points; for vendors, Paddi Points are also **ripe** at that moment) only when the **referred customer completes their first order**. If the referee never places a first order, the referral remains **PENDING** and no Paddi Points are awarded.

---

## 4. Paddi Points Economics

### 4.1 Earning

- **One qualified referral (customer):** Referrer receives **250 Paddi Points** (equivalent to **500 NGN**).
- **Conversion rate:** **1 Paddi Point = 2 NGN** (configurable in settings).
- **Who gets the Paddi Points:** Only the **referrer** (customer, vendor, or rider). The referee may have a separate “welcome” benefit (e.g. discount on first order) — out of scope for this document unless we add referee Paddi Points.

### 4.2 Naira equivalence (for cash-out and display)

- **2 NGN per Paddi Point** (e.g. 250 Paddi Points = 500 NGN, 1000 Paddi Points = 2000 NGN).
- Optional alternative (to be confirmed): 1000 Paddi Points = 1000 NGN (1 NGN/Paddi Point) or 10,000 Paddi Points = 1000 NGN — must be configured in **ReferralSettings** (or new **SystemConfig**) so backend and clients stay in sync.

---

## 5. Role-Based Redemption Rules

### 5.1 Riders

- **Constraint:** Riders do not place orders and do not “shoulder” platform expenses in the same way as vendors.
- **Redemption:** Paddi Points may **only** be **converted to cash** and **withdrawn**.
- **Flow:** Rider sees “Referral balance” in Paddi Points (and NGN equivalent). Option: “Convert to wallet” or “Withdraw referral earnings” that credits wallet or triggers existing withdrawal flow for the converted amount.

### 5.2 Vendors

- **Constraint:** Vendors do not pay for food orders; they have limited platform expenses.
- **Redemption (when Paddi Points are “ripe”):**
  1. **Custom order delivery:** Use Paddi Points to fund or subsidise **custom order delivery** (e.g. cover or reduce delivery cost for custom/ created orders from their dashboard).
  2. **Cash out:** Auto Convert Paddi Points to cash and withdraw (same as rider, but only after ripening).
- **Ripening:** Paddi Points become **ripe** when the referred **customer** makes their **first order** — the same event that makes the referral valid and credits the Paddi Points. So vendor Paddi Points are ripe as soon as they are earned (no separate time-based delay).
- **No:** Using Paddi Points to pay for food orders (vendors don’t pay for orders).

### 5.3 Customers

- **Redemption:**
  1. **Delivery-fee discount:** Use Paddi Points to reduce delivery fee at checkout.
  2. **Pay for other things on the platform:** Use Paddi Points (or NGN equivalent) for other in-platform payments (e.g. part-pay for order, tips, etc. — exact list TBD).


---

## 6. “Ripe” Points (Vendors)

- **Definition:** Paddi Points that have met the ripening condition and can be used for custom order delivery or cash-out.
- **Ripening rule:** Paddi Points are **ripe when the referred customer makes their first order**. That is the same event that validates the referral and credits the Paddi Points. So Paddi Points are **ripe as soon as they are earned** — no extra time-based or other condition. (Referrals are customers only, so “referee’s first order” is well-defined.)


---

## 7. Functional Requirements

### 7.1 Referral lifecycle

- **FR-1** Referrer (customer/vendor/rider) has a **unique referral code**. **Keep existing referral code generation as-is** — no change to how codes are generated.
- **FR-2** Referee (new customer) can **sign up with a referral code**; system links referee to referrer and creates the referral in **PENDING** status also send a mail to the referral that their code was used.
- **FR-3** The referral remains **PENDING** until the referee completes their **first order**. When the referee’s first order is completed, the referral is marked **VALID**, and the referrer is credited **250 Paddi Points** (or configured amount). If the referee never places a first order, the referral stays PENDING and no Paddi Points are awarded.
- **FR-4** Points are stored per **owner** (user_uuid) and **actor type** (customer/vendor/rider). Optionally per **source** (e.g. referral vs future campaigns).

### 7.2 Balances and display

- **FR-5** API exposes **Paddi Points balance** (and optional NGN equivalent) for the authenticated user (customer, vendor, rider).
- **FR-6** For vendors, API exposes **pending (unripe)** and **ripe (available)** balances if ripening is implemented.
- **FR-7** History of Paddi Points earnings (and optionally debits) is available (list/ledger).

### 7.3 Redemption — Riders

- **FR-8** Rider can request to **convert Paddi Points to cash** (at 2 NGN/Paddi Point) and withdraw using the existing withdrawal flow (no new withdrawal pipeline; conversion credits wallet or a dedicated “referral cash-out” path that reuses existing withdrawal).

### 7.4 Redemption — Vendors

- **FR-9** Vendor can use **ripe** Paddi Points for **custom order delivery** (e.g. fund or subsidise delivery cost for custom or created orders from their store). Exact mechanics (e.g. per-order cap, duration, scope) TBD in design.
- **FR-10** Vendor can **cash out** only **ripe** Paddi Points (same conversion rate); cash-out uses existing withdrawal mechanism where applicable.

### 7.5 Redemption — Customers

- **FR-11** At checkout, customer can apply **Paddi Points** to **reduce delivery fee** (e.g. 1 Paddi Point = 2 NGN off delivery; minimum order or min Paddi Points may apply).
- **FR-12** Customer can use Paddi Points to **pay for other platform services** (list to be defined; e.g. partial order payment, tips).

### 7.6 Configuration and safety

- **FR-13** Paddi Points per referral (e.g. 250), NGN-per-Paddi Point (e.g. 2), and ripening rules are **configurable** (e.g. ReferralSettings or SystemConfig) and not hardcoded.
- **FR-14** Idempotency and safeguards: no double-crediting for the same referral; no redeeming more than available/ripe balance; use of existing patterns (e.g. Redis lock, DB constraints) where applicable.

---

## 8. Non-Functional Requirements

- **NFR-1** Referral credit and redemption are **consistent** (transactions/ledger) and auditable.
- **NFR-2** Balance reads can be cached (e.g. short TTL) where acceptable; writes must be durable.
- **NFR-3** Backward compatibility: existing Referral/ReferralSettings data can be migrated or deprecated without breaking live flows; no breaking changes to existing APIs without a versioned path or feature flag.

---

## 9. Out of Scope (for this document)

- Referee (new customer) welcome bonus in Paddi Points or Naira — can be added later.
- Referral rewards for “refer a vendor” or “refer a rider.”
- Changing existing wallet or withdrawal service contracts; referral cash-out should **integrate** with them.
- CMS2 UI for referral config; only backend and API contract are in scope here (CMS2 can be a follow-up).

---

## 10. Configuration Parameters (suggested)

To be stored in **ReferralSettings** or a dedicated config table:

| Parameter               | Example value | Description |
|-------------------------|---------------|-------------|
| `pointsPerReferral`     | 250           | Paddi Points credited to referrer per qualified referral. |
| `ngnPerPoint`           | 2             | NGN equivalent of 1 Paddi Point (for display and cash conversion). |
| `referralEnabled`       | true          | Master switch for referral program. |
| `qualifyingAction`      | `FIRST_ORDER`              | When to credit Paddi Points. **Fixed:** referral is valid only when referee completes first order; otherwise stays PENDING. |
| `vendorRipeningEvent`   | `REFEREE_FIRST_ORDER` | **Fixed:** Paddi Points are ripe when referred customer completes first order (same as qualifying action). No separate days. |
| `minPointsToRedeemDelivery` | 10        | Minimum Paddi Points a customer can use for delivery discount (optional). |
| `maxPointsPerOrderDelivery` | 500        | Max Paddi Points applicable to delivery per order (optional). |


---

## 12. Summary Table: Who Can Do What

| Action                     | Customer | Vendor | Rider |
|---------------------------|----------|--------|-------|
| Refer a customer          | Yes      | Yes    | Yes   |
| Earn Paddi Points (250/referral) | Yes      | Yes    | Yes   |
| Delivery-fee discount     | Yes      | No     | No    |
| Pay for other platform use | Yes      | No     | No    |
| Use for custom order delivery | No   | Yes (ripe only) | No   |
| Cash out (withdraw)       | No | Yes (ripe only) | Yes   |

---

## 13. Document History

| Version | Date       | Author/Notes |
|---------|------------|--------------|
| 1.1     | 2025-02-21 | Qualifying action fixed: referral valid only when referee completes first order; otherwise remains PENDING. |
| 1.2     | 2025-02-21 | Vendor redemption: cash out or use for **custom order delivery** (replaced "delivery promo"). |
| 1.3     | 2025-02-21 | Referrals are **customers only** (referee must place first order). Ripening = when referred customer makes first order (Paddi Points ripe as soon as earned). |
| 1.4     | 2025-02-21 | Renamed reward currency from BUKA points to **Paddi Points** (points, not coins); added terminology note. |

---

*This document is the single source of truth for the reworked Choppaddi referral flow. Implementation should follow these requirements and use safe, backward-compatible changes per project rules.*
