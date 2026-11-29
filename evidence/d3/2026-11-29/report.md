# Dual-rail validation report (testnet)

Run 2026-11-29T19-30-48-107Z. NGNC marketplace rail (wallet-paid orders, cancelled and refunded) and USDC Pay rail
(Pay sends) driven through Choppaddi's real APIs by 2 KYC-verified test customers,
every movement checked against the Stellar testnet ledger.

## Summary

| Check | Result |
|---|---|
| Successful USDC testnet transactions | **60** |
| NGNC and USDC at the same time | **90/90** transactions succeeded under combined load |
| Cross-rail interference | **none observed** |
| Reconciliation (internal records vs Stellar) | **140/140** Stellar movements match |
| Balances (start + recorded movement = Stellar end) | **all match** |
| Failure scenarios | **6/6** behaved as expected |

## 1. Simultaneous load

NGNC alone first (baseline), then NGNC orders and USDC sends from the same customers' wallets at the same time.

| | Transactions | Median | p95 | Worst |
|---|---|---|---|---|
| NGNC order payment, alone | 10 | 5.2 s | 6.5 s | 6.5 s |
| NGNC order payment, under combined load | 30 | 5.9 s | 10.8 s | 11.0 s |
| USDC Pay send, under combined load | 60 | 9.0 s | 12.8 s | 13.6 s |

Each NGNC order is two Stellar movements (payment, then the refund on cancel).

No transaction on either rail failed under load.

## 2. Reconciliation

Every hash the platform recorded (Pay payment records; order payment and refund) was looked up on Horizon:
it exists, succeeded, and moved the same asset and amount from or to the customer's wallet.

- Movements checked: 140; matching: 140

| Customer | Asset | Start | Recorded movement | Expected end | Stellar end | Match |
|---|---|---|---|---|---|---|
| Customer 1 | NGNC | 112660.0000000 | 0.0000000 | 112660.0000000 | 112660.0000000 | ✓ |
| Customer 1 | USDC | 5433.1700000 | -77.0000000 | 5356.1700000 | 5356.1700000 | ✓ |
| Customer 2 | NGNC | 101000.0000000 | 0.0000000 | 101000.0000000 | 101000.0000000 | ✓ |
| Customer 2 | USDC | 3994.0000000 | -75.0000000 | 3919.0000000 | 3919.0000000 | ✓ |

## 3. Failure scenarios

| Scenario | Expected | What happened | Result |
|---|---|---|---|
| Insufficient balance (USDC) | refused up front; balance unchanged | 400 insufficient_balance: your USDC balance is too low for this amount | ✓ |
| Insufficient balance (NGNC) | payment refused; order unpaid; balance unchanged | payment refused: 400: TRS_FAILED; order payment PENDING | ✓ |
| Failed transaction: destination does not exist | refused; no money moved | 400 destination_not_found: that Stellar account does not exist | ✓ |
| Failed transaction: destination has no USDC trustline | refused; no money moved | 400 destination_no_usdc: that account has not been activated to receive USDC | ✓ |
| Network timeout, then retry with the same key | exactly one payment and one Stellar transaction | client cut off after 50 ms; retry 201; 1 on-chain payment(s) with this send's memo | ✓ |
| Duplicate request (same key, at the same time) | one payment; the other answers with it or 'in progress' | 201 / 200; 1 payment id(s); 1 on-chain payment(s) | ✓ |

## Files

load.csv (every transaction, both rails) · reconciliation.csv (per Stellar movement) · balances.csv ·
failures.csv · run.json (everything).
