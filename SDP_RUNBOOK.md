# SDP operational runbook

**Milestone:** SCF Tranche 3 · D2 Step 11 · **Owner:** Progress Eyaadah · **Last reviewed:** 2026-12-18

This runbook covers what to do when a payout through the Stellar Disbursement Platform (SDP) goes wrong
on mainnet. For each failure it says how you notice it, how to check it, how to fix it, and how to
confirm the fix.

It covers the three SDP use cases:

| Use case (`use_case`) | Pays | From SDP wallet |
|---|---|---|
| `rider_payout` | Rider delivery bonus, per cycle (NGNC) | `rider` |
| `vendor_disbursement` | Vendor branch payouts (USDC) | `merchant` |
| `pay_bulk` | A Pay user's bulk payment (USDC or NGNC) | `pay-bulk` |
| `pay_bulk_refund`, `surplus_return` | Refunds of failed Pay bulk payouts; fee surplus back to the vault | `pay-bulk` |

---

## Contents

- [Ground rules](#ground-rules)
- [Mainnet SDP](#mainnet-sdp)
- [Where to look](#where-to-look)
- [Alert index](#alert-index)
- [1. Pause a use case](#1-pause-a-use-case)
- [2. A distribution wallet is underfunded](#2-a-distribution-wallet-is-underfunded)
- [3. SDP is down, or its transaction service is stuck](#3-sdp-is-down-or-its-transaction-service-is-stuck)
- [4. Recipient trustline missing, or account doesn't exist](#4-recipient-trustline-missing-or-account-doesnt-exist)
- [5. Reconciliation mismatch](#5-reconciliation-mismatch)
- [6. Suspected double payment](#6-suspected-double-payment)
- [7. Pay bulk refund waiting or blocked](#7-pay-bulk-refund-waiting-or-blocked)
- [8. The escalated queue keeps growing](#8-the-escalated-queue-keeps-growing)
- [9. SDP refuses the API key, or it is about to expire](#9-sdp-refuses-the-api-key-or-it-is-about-to-expire)
- [10. Redeploy or restore SDP](#10-redeploy-or-restore-sdp)
- [11. Configuration mistakes](#11-configuration-mistakes)
- [Appendix A: settings](#appendix-a-settings)
- [Appendix B: queries](#appendix-b-queries)

---

## Ground rules

1. **Check the chain before you move money.** Horizon is the truth about what was paid. SDP's status
   and our records are checked against it. Never retry, refund or pay by hand until you have looked
   up the destination's payments on Horizon.
2. **Use the CMS actions, not SQL, to change a payout.** The CMS **SDP recovery** page (and the admin
   API behind it) runs the double-pay guard and records who did what. Direct SQL updates skip both.
3. **Every payout you settle by hand gets its own record.** If you pay or refund outside the system,
   mark *each* payout resolved with a note that holds the transaction hash. A note on the batch is not
   enough: recovery treats any escalated Pay bulk payout without its own `item_refunded` or
   `item_resolved` event as still owed and refunds it again.
4. **Pause first when unsure.** Pausing a use case stops new payouts but keeps polling, reconciling
   and refunding. It costs nothing to undo. See [§1](#1-pause-a-use-case).
5. **An env change does nothing until a restart.** Coolify injects env when the container starts.
   After changing a setting, restart the app and check it with `echo "[$NAME]"` in its terminal.

## Mainnet SDP

Live since 2026-12-16 as the Coolify compose resource `sdp-mainnet` (production project), built from
`deploy/sdp-mainnet/docker-compose.yml` in pay-api.

| | |
|---|---|
| API | https://sdp-api-mainnet.choppaddi.com (internal alias `sdp-api-mainnet:8000`) |
| Dashboard | https://sdp-mainnet.choppaddi.com |
| Admin API | Port 8003 inside the stack; 127.0.0.1:8013 on the server. Never public. |
| Owner login | support@choppaddi.com (password in the team password manager) |
| Email | `DRY_RUN`: password reset links and MFA codes are printed to the `sdp-api` logs, not emailed |
| Backup | Daily `pg_dump` of `sdp_mainnet` to the S3 "Choppaddi Backup System"; an alert fires if no backup lands for 26h |

Tenant `choppaddi`, id `84d2cfb4-79e8-4bd5-adf8-af60f15a0548`, type `DB_VAULT`, the default tenant.

**Distribution wallets:**

| Wallet | SDP wallet id | Stellar address |
|---|---|---|
| `rider` | `e9994e79-0097-468a-829a-81d07f754d16` | `GDTZTCRBTDHOK6JUCUOXH4DFKDD45QQSVIHNHRU3WVRINTGPOWYXZNDB` |
| `merchant` (vendor) | `aede9ed1-9097-49f9-8a41-efa25f65da66` | `GA5GXS7I7CW2VBWA2ZNBSNCN2TA6M7L2WHUDRB4Q2OGBJGQXJBMQOW3Y` |
| `pay-bulk` | `166f956b-616f-4ece-8fdb-4184d7f932df` | `GBR77F67YJFFTYSIUO5PWFOILO35YAZK75BVOFLMN36SCNP72ISCQS5J` |
| default | `090dd41e-d569-40a4-a303-d15009df4480` | `GB7WUXCH3YJUHVPOX6L5UKXKC7QAC7ZD5D46UPHIZ47UHJRVIOT2YBTZ` (**never use**) |

- Each wallet trusts NGNC (`GASBV6W7GGED66MXEVC7YZHTWWYMSVYEY35USF2HJZBLABLYIFQGXZY6`) and Circle USDC
  (`GA5ZSEJYB37JRC5AVCIA5MOP4RHTM335X2KGX3IHOJAPP5RE34K4KZVN`). SDP also added Circle EURC to each
  wallet on its own; it is unused and only holds a 0.5 XLM reserve.
- The `merchant` wallet is the vendor wallet: its id and address go into the settings named `VENDOR`.
- The host account `GD2ZPQ…WCP7` pays for SDP's channel accounts. It was funded with 50 XLM; about
  25 XLM was left after setup. Top it up before it runs low ([§3](#3-sdp-is-down-or-its-transaction-service-is-stuck)).

**API key:** `pay-api-mainnet`, id `e05657f6-3fc6-4573-a979-91204952663d`, scoped to the `rider`,
`merchant` and `pay-bulk` wallets. It **expires 2027-06-16**: rotate it in early June
([§9](#9-sdp-refuses-the-api-key-or-it-is-about-to-expire)).

**Where each value goes:**

| App | Setting | Value |
|---|---|---|
| pay-api and pay-worker | `SDP_BASE_URL` | `http://sdp-api-mainnet:8000` |
| | `SDP_API_KEY` | from the team password manager |
| | `SDP_WALLET_ID_RIDER_NGNC` / `_VENDOR_USDC` / `_PAY_BULK` | the SDP wallet ids above |
| pay-worker | `SDP_ACCOUNT_RIDER_NGNC` / `_VENDOR_USDC` / `_PAY_BULK` | the Stellar addresses above |
| Nest | `SDP_RIDER_NGNC_ADDRESS` / `SDP_VENDOR_USDC_ADDRESS` / `SDP_PAY_BULK_ADDRESS` | the Stellar addresses above |

Keep every secret in the team password manager as well as in Coolify, so losing the server can't
lose the wallets.

## Where to look

| What | Where |
|---|---|
| Alerts | Email to `PAY_ALERT_EMAILS`, sent by Nest's `/internal/alerts`. Each alert repeats every `SDP_ALERT_REMIND_EVERY` until the cause is gone. |
| Batches, success rates, reconciliation, wallet balances | CMS → Growth metrics → **SDP payouts** (`/sdp`) |
| Escalated payouts, stuck batches, Pay bulk surplus, actions | CMS → Growth metrics → **SDP recovery** (`/sdp-recovery`) |
| A batch's per-payout report (evidence CSV) | `GET /api/v1/pay/sdp/batches/{id}/export` |
| SDP itself | Dashboard https://sdp-mainnet.choppaddi.com · API https://sdp-api-mainnet.choppaddi.com |
| Worker logs | Coolify → `pay-worker` (production). Reconciliation, recovery and the rider cycle run here, never in `pay-api`. |
| The chain | `https://horizon.stellar.org/accounts/<address>/payments?order=desc` or stellar.expert |
| Database | pay-api's Postgres, schema `pay`. It is **not** Nest's database: `relation "pay.…" does not exist` means you are in the wrong one. |

Healthy pay-worker boot lines:

```
sdp reconcile  on=true  recheck_every=…  remind_every=…
sdp recovery   on=true  retry_max=…  backoff=…
sdp worker scheduled  every=…
```

`sdp reconcile config problem=…` or `sdp recovery config problem=…` means a setting is missing or
invalid. That part is then **off**, while payouts keep running. Fix the setting and restart.

## Alert index

| Alert title | Severity | Go to |
|---|---|---|
| SDP `<use case>` wallet underfunded | critical | [§2](#2-a-distribution-wallet-is-underfunded) |
| SDP batch stuck: `<batch>` | high | [§3](#3-sdp-is-down-or-its-transaction-service-is-stuck) |
| Paid-for SDP batch not sent: `<batch>` | high | [§3](#3-sdp-is-down-or-its-transaction-service-is-stuck) |
| SDP payout escalated: `<payout>` | critical | [§4](#4-recipient-trustline-missing-or-account-doesnt-exist), [§8](#8-the-escalated-queue-keeps-growing) |
| SDP rider bonus escalated: rider `<ref>` | critical | [§4](#4-recipient-trustline-missing-or-account-doesnt-exist) |
| SDP rider bonus retry not sent: rider `<ref>` | critical | [§3](#3-sdp-is-down-or-its-transaction-service-is-stuck) |
| SDP reconciliation mismatch: `<batch>` | critical | [§5](#5-reconciliation-mismatch) |
| Pay bulk refund blocked: `<payout>` | critical | [§6](#6-suspected-double-payment) |
| Pay bulk refund waiting: `<payout>` | critical | [§7](#7-pay-bulk-refund-waiting-or-blocked) |
| SDP refused pay-api's API key | critical | [§9](#9-sdp-refuses-the-api-key-or-it-is-about-to-expire) |
| SDP API key expires soon | critical from 7 days | [§9](#9-sdp-refuses-the-api-key-or-it-is-about-to-expire) |

---

## 1. Pause a use case

Use this when a use case is paying wrongly, while SDP is being repaired, or whenever you need time to
investigate.

**Switch:** `SDP_RIDER_ENABLED`, `SDP_VENDOR_ENABLED`, `SDP_PAY_BULK_ENABLED`. They default to `true`.
Only `true` or `false` is accepted; anything else stops boot, so a typo can't silently pause or
unpause payouts.

**To pause:**
1. In Coolify, set the switch to `false` on **both** `pay-api` and `pay-worker`.
2. Restart both.
3. Check in each terminal: `echo "[$SDP_PAY_BULK_ENABLED]"` (or the one you changed).

**While paused:**
- New payouts of that use case don't start. Pay bulk preview and confirm, and vendor disbursements,
  answer `409 paused`. Due vendor schedules wait, and each runs once on resume.
- The rider cycle starts no new payouts. It only closes batches SDP never started.
- Automatic and admin retries wait.
- Batches already with SDP are still polled, settled and reconciled. Escalations and Pay bulk refunds
  still happen, because they return money rather than send it. Returning the Pay bulk surplus is never
  paused.

**Confirm:** a Pay bulk preview from pay.choppaddi.com shows the maintenance message (for Pay bulk),
and no new batch of that use case appears on the SDP payouts page.

**To resume:** set it back to `true` on both apps and restart both.

---

## 2. A distribution wallet is underfunded

**You notice:** "SDP `<use case>` wallet underfunded". The message says how much is needed and what the
wallet holds. The SDP payouts page shows the wallet below its minimum. Retries of failed payouts wait.

**Why it happens:** each batch is funded from the platform vault through Nest just before it is sent
(`SDP_FUND_RIDER`, `SDP_FUND_VENDOR`, `SDP_FUND_PAY_BULK`). A *retry* is paid from what is already in
the wallet. If the wallet was drawn down (an earlier retry, a manual payment, a refund), the retry
can't be paid. A wallet can also run out of **XLM**: SDP pays network fees from it.

**Check:**
1. The wallet's balances on Horizon: `https://horizon.stellar.org/accounts/<wallet address>`
   (addresses are in [Mainnet SDP](#mainnet-sdp)). Look at the asset in the alert and
   at XLM.
2. That nothing is in flight that will refill it. On the SDP recovery page, check for batches in
   `funded`, `submitted` or `processing`.
3. That the vault itself has the asset. Mainnet NGNC is capped by what the vault holds, and the vault
   holds no USDC of its own.

**Fix:**
- Send the missing amount to the wallet's address from the treasury. Keep the transaction hash.
- If XLM is low, send XLM to the wallet. Each trustline holds 0.5 XLM in reserve; keep a few XLM above
  that for fees.

**Confirm:** on the next sweep (`SDP_POLL_INTERVAL`) the waiting retry runs and the alert stops. The
payout moves `failed → retried`, and its retry batch reaches `completed`.

---

## 3. SDP is down, or its transaction service is stuck

**You notice:**
- "SDP batch stuck": a batch is `submitted` or `processing` with no change for `SDP_STUCK_AFTER`.
- "Paid-for SDP batch not sent": a batch was funded but never reached SDP. Recovery keeps trying to
  send it, and the pay-worker log line `sdp recovery: submit <batch>: …` says why it fails.
- Pay bulk confirm errors for users; `sdp recovery` / `sdp reconcile` warnings with connection
  errors in pay-worker.

**Check:**
1. `curl -s https://sdp-api-mainnet.choppaddi.com/health`. No answer or not `pass` means SDP is down.
2. Coolify → `sdp-mainnet` (production project). Look at each container: `sdp-api`, the transaction
   submission service (`tss`), `db`. A crash-looping or stopped container is the cause.
3. If SDP is up but payments don't move, read the `tss` logs. Common causes:
   - channel accounts or the host account are out of XLM (`tx_insufficient_balance` / `op_underfunded`
     on fee payments);
   - Horizon errors or rate limits (they clear on their own; retry with backoff).
4. In the SDP dashboard, open the disbursement (its id is in the alert) and look at each payment's
   status and Stellar transaction.

**Fix:**
- **SDP down:** restart the `sdp-mainnet` resource in Coolify. If the database is the problem, see
  [§10](#10-redeploy-or-restore-sdp).
- **TSS stuck:** fund the host or channel accounts with XLM if needed, then restart the `tss`
  container.
- **Batch stuck in `submitted`/`processing`:** do **not** resubmit or refund it. Its payouts may still
  be paid. Once SDP moves again, polling picks the result up and failed payouts follow the normal
  retry path.
- **Batch funded but not sent** (Pay bulk and vendor): fix the cause from the log line, then on the
  SDP recovery page use **Send now** (`POST /pay/sdp/admin/batches/{id}/submit`). If it can't be sent
  (for example the user has waited too long), use **Refund all** on a Pay bulk batch
  (`POST /pay/sdp/admin/batches/{id}/refund`, a note is required). That only works while the batch is
  `funded`, or `failed` with payouts SDP never got, so it can't refund a batch SDP is paying.
- **Rider batches** are owned by the rider cycle. The next cycle closes a batch SDP never started and
  pays the riders' deliveries again.

If SDP will be down for long, pause the affected use cases ([§1](#1-pause-a-use-case)) so users get a
clear message instead of errors.

**Confirm:** the health check passes, the batch reaches `completed` or `partially_failed`, its
reconciliation is `matched`, and the stuck alert stops.

---

## 4. Recipient trustline missing, or account doesn't exist

**You notice:** "SDP payout escalated" (or "SDP rider bonus escalated") with reason `ERR_NO_TRUSTLINE`,
`ERR_ACCOUNT_NOT_FOUND` or `ERR_INVALID_ADDRESS`. These are not retried: someone has to act first, so
the payout is escalated at once.

**Check:**
1. Look the destination up: `https://horizon.stellar.org/accounts/<address>`.
   - 404: the account isn't created (activated) yet.
   - Exists, but no balance line for the asset and issuer in the alert: the trustline is missing.
2. Find whose wallet it is. Riders, vendor branches and most Pay bulk recipients are Choppaddi custodial
   wallets (Nest's `"Stellar"` table, by `public_key`). A Pay bulk recipient can also be an outside
   address.

**What happens on its own:**
- **Pay bulk:** the payout is refunded to the payer automatically (amount plus its share of the fee).
  Nothing to do unless the refund is waiting or blocked ([§7](#7-pay-bulk-refund-waiting-or-blocked)).
- **Rider bonus:** the rider's deliveries stay held, so they aren't lost or paid twice.
- **Vendor branch:** the money stays in the `merchant` SDP wallet.

**Fix (Choppaddi wallet):**
1. Activate the wallet or add the trustline through Nest. The sponsor account pays the reserve. The
   user can also do it by enabling the asset in the app.
2. Check Horizon again: the account exists and has the trustline.
3. On the SDP recovery page, **Retry** the payout (`POST /pay/sdp/admin/items/{id}/retry`).

**Fix (outside address):** there is nothing to fix on our side. Pay bulk refunds the payer. For any
other use case, **Mark resolved** with a note saying why it is not owed.

**Confirm:** the retry batch reaches `completed`, the payout shows `retried` with a successful retry,
and the batch's next reconciliation is `matched`.

---

## 5. Reconciliation mismatch

**You notice:** "SDP reconciliation mismatch: `<batch>`". The message lists each discrepancy kind and
payout. Reconciliation matches every payout three ways (our record, SDP's payment, the Horizon
transaction) and checks the batch as a whole.

**Check:** open the batch on the SDP payouts page or download its CSV. The `reconciliation`,
`discrepancies`, `chain*` and `sdp_*` columns show what disagreed. [Appendix B](#appendix-b-queries)
lists the open discrepancies.

`incomplete` is not a mismatch: Horizon or SDP couldn't be read, and the run is tried again.

| Kind | Means | What to do |
|---|---|---|
| `paid_but_failed` | We say not paid, but SDP says `SUCCESS` or the chain shows the payment. | **Double-pay risk.** Go to [§6](#6-suspected-double-payment). |
| `missing_on_chain` | We say paid, Horizon has no such payment. | Look the hash up on Horizon. If it doesn't exist or failed, the recipient wasn't paid: pause the use case, check SDP's payment, then **Retry** once Horizon confirms nothing was paid. |
| `status_mismatch`, `hash_mismatch` | Our record and SDP disagree. | Usually a poll caught SDP mid-update; the next run often closes it. If it stays, trust Horizon: find the real transaction and act as for `missing_on_chain` or `paid_but_failed`. |
| `amount_mismatch`, `asset_mismatch`, `destination_mismatch` | The chain moved a different amount, asset or recipient than we recorded. | Pause the use case. Compare our item with the Horizon operation. A wrong asset usually means a wrong `SDP_ASSET_ID_*` ([§11](#11-configuration-mistakes)). Recover or top up the difference by hand, then **Mark resolved** each affected payout with the hashes. |
| `source_mismatch` | Paid from an account that isn't the batch's wallet. | Check `SDP_ACCOUNT_*` and the wallet ids against [Mainnet SDP](#mainnet-sdp). Usually a settings mistake; fix and restart. If money really left the wrong wallet, rebalance by hand. |
| `funding_mismatch` | The funding transaction from Nest isn't on chain, or moved the wrong amount into the wallet. | Look the funding hash up (the `batch_funded` event). If the wallet was under-funded, top it up ([§2](#2-a-distribution-wallet-is-underfunded)). If it was over-funded, return the extra with the surplus return on the SDP recovery page. |
| `total_mismatch` | The payouts don't add up to the batch total. | A bug or a hand edit. Don't retry anything in that batch until it's understood. |
| `unrefunded_failure` | A Pay bulk payout failed and its money wasn't returned (recovery is off). | Turn recovery on (`SDP_RETRY_*`, `SDP_STUCK_AFTER`) or refund from the SDP recovery page. |
| `claims_mismatch` | Rider bonus deliveries don't match who was paid. | A paid rider with no claims, or claims kept for an unpaid rider. Check the rider's deliveries in `pay.sdp_rider_bonus_claims`; the cycle settles them. Escalate to the developer if it stays. |

**How a discrepancy closes:** only reconciliation closes it, when a later run no longer finds it. Fix
the cause (or record the payout as resolved); every payout change writes a batch event, which starts a
new run on the next sweep.

**Confirm:** the batch's latest run is `matched` and the discrepancy has `resolved_by = 'reconcile'`.

---

## 6. Suspected double payment

**You notice:** a `paid_but_failed` discrepancy; "Pay bulk refund blocked"; or a recipient or user
reports receiving twice.

The double-pay guard runs before every retry and refund. It looks on Horizon for the payout's own
transaction, and for any payment from the distribution wallet to that destination, for that amount and
asset, since the original batch was created, that isn't already a recorded payout. If it finds one,
nothing is sent and the payout is escalated (`refund_blocked` for Pay bulk).

**Check:**
1. **Pause the use case** ([§1](#1-pause-a-use-case)).
2. List the wallet's payments to that destination:
   `https://horizon.stellar.org/accounts/<wallet address>/payments?order=desc&limit=200`.
   Filter by `to`, `amount` and `asset_code`.
3. Match each payment to a payout. Every payout, including retries and refunds, is in
   `pay.sdp_batch_items` with its `tx_hash` ([Appendix B](#appendix-b-queries)).
4. In the SDP dashboard, check the payment's history for that receiver.

**Decide:**

| What the chain shows | Do this |
|---|---|
| Paid once, and our record says failed | **Mark resolved** with a note: "paid in `<tx hash>`". Don't retry or refund. |
| Paid once, and a Pay bulk refund is blocked | The payout was paid, so the payer is not owed: **Mark resolved** with the hash. |
| Not paid (the guard matched a payment from another batch to the same address and amount) | **Refund** (Pay bulk) or **Retry**. The guard waits while a batch on the same wallet is in flight; if the CMS answers `409 wallet_busy`, try again after that batch finishes. |
| Paid twice | Record the second payment as an incident. For a Choppaddi custodial wallet, recover the extra through Nest with the custody owner's approval. For an outside address, contact the recipient. Then **Mark resolved** both payouts with the hashes. |

**Confirm:** the next reconciliation is `matched`, no `refund_blocked` payout is left without a
resolution, and the use case is resumed.

---

## 7. Pay bulk refund waiting or blocked

**How Pay bulk refunds work:** a Pay bulk payout that fails, after its retries, is escalated and
refunded automatically from the `pay-bulk` wallet, where the payer's money is. The refund is the
payout's amount plus its share of the fee. It is paid as a `pay_bulk_refund` batch through SDP, once
per payout. Until SDP has paid it, the CMS shows "Refund on its way".

**"Pay bulk refund waiting":** Nest has no Stellar wallet for the payer, so nothing was sent. Each sweep
tries again, and the refund goes out once the payer has a wallet. If they never will, refund by hand
(below).

**"Pay bulk refund blocked":** the chain shows the payout paid. See [§6](#6-suspected-double-payment).

**A refund payout that fails** is retried, then escalated with a critical alert. It is never refunded
again. Retry it from the SDP recovery page, or refund by hand.

**Refund by hand** (only when SDP can't pay it):
1. Pay the payer from the `pay-bulk` wallet (it holds their money) and keep the hash. Run SDP API calls
   from a laptop with `curl`: the pay-api container has no `curl`, and the Coolify terminal scrambles
   long pastes.
2. On the SDP recovery page, **Mark resolved** *each* payout you refunded, with a note holding the
   amount, the fee share and the hash. Resolving a failed refund payout closes the original payout with
   it.
3. Do not write one note for the whole batch: payouts without their own record are refunded again.

**Confirm:** the payer's wallet shows the refund on Horizon, and every payout in the batch has
`item_refunded` or `item_resolved`.

**Pay bulk surplus:** what stays in `pay-bulk` after refunds (fees on paid payouts, rounding) can be
sent back to the vault from the SDP recovery page (`GET` / `POST /pay/sdp/admin/surplus`). It goes to
`SDP_SURPLUS_ADDRESS` and needs an `Idempotency-Key`.

---

## 8. The escalated queue keeps growing

**You notice:** many "SDP payout escalated" alerts, or the escalated list on the SDP recovery page keeps
getting longer.

**Check:** group the queue by reason ([Appendix B](#appendix-b-queries)).

| Most common reason | Likely cause | Go to |
|---|---|---|
| `ERR_NO_TRUSTLINE`, `ERR_ACCOUNT_NOT_FOUND` | Recipients not activated, or the asset not enabled | [§4](#4-recipient-trustline-missing-or-account-doesnt-exist). If it is every rider, check the rider app's activation flow. |
| `ERR_INSUFFICIENT_BALANCE` | Wallet drawn down | [§2](#2-a-distribution-wallet-is-underfunded) |
| `ERR_SDP_TIMEOUT`, `ERR_UNKNOWN` | SDP or Horizon unhealthy | [§3](#3-sdp-is-down-or-its-transaction-service-is-stuck) |
| `ERR_SDP_REJECTED` | SDP refuses the request (wrong asset id, wallet, or key scope) | [§11](#11-configuration-mistakes), [§9](#9-sdp-refuses-the-api-key-or-it-is-about-to-expire) |
| Max attempts reached | A retryable error that didn't clear within `SDP_RETRY_MAX` attempts | Fix the cause, then **Retry** from the page |

**Fix:** pause the affected use case, fix the shared cause, then retry the queue from the SDP recovery
page. Retry a single payout first and wait for it to complete before retrying the rest.

**Confirm:** the queue shrinks and no new escalations arrive for that reason.

---

## 9. SDP refuses the API key, or it is about to expire

**You notice:** "SDP refused pay-api's API key" (SDP answered 401 or 403), or "SDP API key expires
soon" (30 and 14 days before `SDP_API_KEY_EXPIRES_AT`, then daily from 7 days). The mainnet key
`pay-api-mainnet` expires **2027-06-16**.

**Rotate the key:**
1. In the SDP dashboard (owner login), create a new API key with the same scope (the `rider`,
   `merchant` and `pay-bulk` wallets) and the same permissions as the current one. Keep assets
   read-only. Set an expiry.
2. Save the key in the team password manager.
3. In Coolify, set `SDP_API_KEY` and `SDP_API_KEY_EXPIRES_AT` (the new expiry) on both `pay-api` and
   `pay-worker`. Restart both.
4. Check: pay-worker polls without 401s, and a Pay bulk preview works.
5. Delete the old key in the SDP dashboard.

If the key was refused before its expiry, check whether it was deleted or its scope changed in the
dashboard, then rotate as above.

**Confirm:** the alerts stop and the next batch polls normally.

---

## 10. Redeploy or restore SDP

**Before a planned redeploy:**
1. Pause all three use cases ([§1](#1-pause-a-use-case)).
2. Wait until no batch is `submitted` or `processing` (SDP payouts page).
3. Redeploy `sdp-mainnet` in Coolify.
4. Check `/health`, sign in to the dashboard, and check that the three wallets show their balances.
5. Resume the use cases.

**Restore after data loss, or rebuild from scratch:**
1. Deploy a new stack from `deploy/sdp-mainnet/docker-compose.yml` with the **same**
   `SDP_DIST_ENC_PASSPHRASE` and `SDP_CHAN_ENC_PASSPHRASE` (team password manager). Without those two
   values the wallet keys can't be decrypted. Both must be Stellar secret seeds (`S…`), not hex.
2. Load the newest `sdp_mainnet` dump from S3 into the new database.
3. For a stack built from nothing (no dump): fund the host account with about 50 XLM **before** the
   first deploy, or channel-account creation fails. Then create the tenant with `POST /tenants/`, make
   it the default with `POST /tenants/default-tenant {"id":"…"}`, and fix the tenant's base URLs
   (SDP sets them to `choppaddi.<host>`).
4. If you can't open the Coolify server shell, run admin API calls from the `db` container's terminal:
   its `wget` reaches `http://sdp-api:8003`. Send the login as a header so characters in the key can't
   break the URL:
   `AUTH=$(printf 'choppaddi-admin:%s' "$K" | base64 | tr -d '\n')`, then
   `wget -qO- --header "Authorization: Basic $AUTH" …`.
5. Other SDP 7.1.0 gotchas: the EC256 key goes in as one line with literal `\n`; `/login` needs a
   `Device-ID` header; the organisation's MFA setting overrides `DISABLE_MFA`.

After a restore, batches SDP had but the dump didn't will show as stuck. Treat them as in
[§3](#3-sdp-is-down-or-its-transaction-service-is-stuck): check Horizon before acting.

---

## 11. Configuration mistakes

These have caused real incidents. Check them first when something new fails right after a deploy or a
settings change.

| Symptom | Cause | Fix |
|---|---|---|
| SDP refuses to start a disbursement; payouts never begin | `SDP_ASSET_ID_USDC` or `SDP_ASSET_ID_NGNC` holds the wrong SDP asset id (on 2026-12-16 the USDC setting held the NGNC id) | Compare with SDP's assets list, fix, restart pay-api and pay-worker. Refund the affected Pay bulk batch with **Refund all**, or as in [§7](#7-pay-bulk-refund-waiting-or-blocked). |
| Funding or refunds fail with a Nest error, or `nest_rejected` / "Forbidden" | `NEST_API_URL` goes through Cloudflare, which blocks `/internal/*` | Use the internal address (`http://<nest internal alias>:3000/api/v1`), then restart. |
| A refund from the vault fails with `op_src_no_trust` | The vault holds no USDC | Pay bulk refunds come from `pay-bulk` since 2026-12-17; check pay-api is current. |
| Reconciliation or recovery is off after a deploy | One of their settings is missing or invalid | The boot log names it (`sdp … config problem=`). Set it and restart. |
| A setting "doesn't take" | Coolify applies env at start only | Restart, then `echo "[$NAME]"` in the container. |
| Nest's funding goes to the wrong wallet | Nest's `SDP_*_ADDRESS` doesn't match pay-worker's `SDP_ACCOUNT_*` | Both must hold the addresses in [Mainnet SDP](#mainnet-sdp). |

---

## Appendix A: settings

All on `pay-api` and `pay-worker` unless marked. Values live in Coolify; secrets also in the team
password manager.

| Setting | Purpose |
|---|---|
| `SDP_BASE_URL` | SDP API. Empty turns SDP off. |
| `SDP_API_KEY`, `SDP_API_KEY_EXPIRES_AT` | API key and its expiry (for the expiry alert) |
| `SDP_TENANT_NAME` | SDP tenant |
| `SDP_WALLET_ID_RIDER_NGNC` / `_VENDOR_USDC` / `_PAY_BULK` | SDP wallet ids |
| `SDP_ASSET_ID_NGNC` / `_USDC` | SDP asset ids |
| `SDP_ACCOUNT_RIDER_NGNC` / `_VENDOR_USDC` / `_PAY_BULK` (pay-worker) | Each wallet's Stellar address, for reconciliation and the double-pay guard |
| `SDP_RIDER_ENABLED`, `SDP_VENDOR_ENABLED`, `SDP_PAY_BULK_ENABLED` | Pause switches ([§1](#1-pause-a-use-case)) |
| `SDP_POLL_INTERVAL`, `SDP_POLL_BATCH`, `SDP_HTTP_TIMEOUT` | Sweep timing |
| `SDP_RIDER_CYCLE_INTERVAL` | Rider bonus cycle (0 = off) |
| `SDP_RECONCILE_EVERY`, `SDP_ALERT_REMIND_EVERY` | Reconciliation re-check and alert reminder |
| `SDP_RETRY_MAX`, `SDP_RETRY_BACKOFF`, `SDP_STUCK_AFTER` | Recovery |
| `SDP_ADMIN_ROLES` | Nest roles allowed to use the SDP recovery actions |
| `SDP_SURPLUS_ADDRESS` | Where the Pay bulk surplus goes (the vault) |
| `SDP_PAY_BULK_FEE_RATE` | Pay bulk fee |
| `SDP_RIDER_NGNC_ADDRESS` / `SDP_VENDOR_USDC_ADDRESS` / `SDP_PAY_BULK_ADDRESS` (Nest) | Where Nest sends batch funding |
| `PAY_ALERT_EMAILS` (Nest) | Who gets the alerts |

## Appendix B: queries

Read-only. Run them against pay-api's Postgres.

Open discrepancies:

```sql
SELECT d.batch_id, b.use_case, d.item_id, d.kind, d.expected, d.actual, d.opened_at
FROM pay.sdp_discrepancies d JOIN pay.sdp_batches b ON b.id = d.batch_id
WHERE d.resolved_at IS NULL ORDER BY d.opened_at;
```

Escalated payouts by reason:

```sql
SELECT b.use_case, i.error_code, count(*)
FROM pay.sdp_batch_items i JOIN pay.sdp_batches b ON b.id = i.batch_id
WHERE i.status = 'escalated' GROUP BY 1, 2 ORDER BY 3 DESC;
```

Batches that aren't moving:

```sql
SELECT id, use_case, status, total_amount, asset_code, sdp_disbursement_id, updated_at, last_error
FROM pay.sdp_batches
WHERE status IN ('funded', 'submitted', 'processing') AND updated_at < NOW() - INTERVAL '1 hour'
ORDER BY updated_at;
```

Every payout to one address, with its hash (for [§6](#6-suspected-double-payment)):

```sql
SELECT b.use_case, b.id AS batch_id, i.id AS item_id, i.amount, b.asset_code, i.status, i.tx_hash, i.created_at
FROM pay.sdp_batch_items i JOIN pay.sdp_batches b ON b.id = i.batch_id
WHERE i.wallet_address = '<address>' ORDER BY i.created_at;
```

A payout's history:

```sql
SELECT event_type, from_status, to_status, payload, created_at
FROM pay.sdp_batch_events WHERE item_id = '<item id>' ORDER BY created_at;
```
