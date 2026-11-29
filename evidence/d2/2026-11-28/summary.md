# Merchant payments evidence run (testnet)

- Run: 2026-11-28T23-31-55-945Z (started 2026-11-28T23:31:55.947Z)
- Merchants: **11**; paid with a verified webhook: **11/11**
- Test webhooks delivered: 11/11
- Payment methods: stellar 8, near 3; cross-chain sources: bsc:USDC 1, sol:USDC 1, base:USDC 1
- Merchants paid in: USDC 3, LOCAL 8
- Settlements: not_needed 3, settled 8

## Webhook latency (ledger close → webhook)

| | Median | p95 | Worst |
|---|---|---|---|
| Measured by our receiver | 2614 ms | 4976 ms | 4976 ms |
| Recorded by pay-api | 2613 ms | 4959 ms | 4959 ms |

Every webhook was checked against the merchant's signing secret (HMAC-SHA256); the receiver answered 401 to any that didn't match.

## Failures

None.

Files: merchants.csv (one row per merchant, with Stellar transaction links), deliveries.csv (every webhook attempt from pay-api), run.json (everything).
