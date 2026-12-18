# Choppaddi Pay: production deployment

**Milestone:** SCF Tranche 3 · D3 Step 16 · **Owner:** Progress Eyaadah · **Last reviewed:** 2026-12-18

This document describes how Choppaddi Pay runs on Stellar mainnet: what is deployed, how a change
reaches production, how it is configured, how we know it is healthy, and how to roll it back.
Failures of individual payouts are covered in the SDP operational runbook.

---

## Contents

- [What runs in production](#what-runs-in-production)
- [Security model](#security-model)
- [How a change reaches production](#how-a-change-reaches-production)
- [Before a release](#before-a-release)
- [Deploy order](#deploy-order)
- [Check the deploy](#check-the-deploy)
- [Configuration](#configuration)
- [Monitoring and alerts](#monitoring-and-alerts)
- [Controls and limits](#controls-and-limits)
- [Rollback](#rollback)
- [Backups and recovery](#backups-and-recovery)

---

## What runs in production

```
Browser (pay.choppaddi.com, www.choppaddi.com, vendor and CMS apps)
   │
   ▼
Gateway ──► pay-api ──────(internal network)──────► Nest API ──► Stellar (Horizon)
              │   ▲                                   │  signs and submits every payment
              │   │ reads balances and confirms       │  holds custody keys
              ▼   │ transactions on Horizon           │
            Redis ◄── pay-worker (background jobs) ───┘
              │          │
          Postgres       └──► SDP (Stellar Disbursement Platform) ──► Stellar
         (schema pay)
```

| Component | What it does | Runs on | Deploys from |
|---|---|---|---|
| **pay.choppaddi.com** | Pay web app (Next.js) | Cloudflare Workers | GitHub Actions on a push to `production` |
| **Gateway** (Go) | Single public entry point. Routes `/api/v1/pay/*` to pay-api and the rest to Nest and the Go services | Coolify | `production` branch |
| **pay-api** (Go) | Pay's HTTP API: balances, USDC sends, withdrawals, USDC checkout, NEAR top-ups, payment links, merchant API, Pay bulk. **Holds no keys.** Applies its own database migrations at start | Coolify | `production` branch |
| **pay-worker** (Go) | Same image as pay-api, started with `--entrypoint=/app/pay-worker`. Runs the background jobs (below) | Coolify, its own app | `production` branch |
| **Nest API** (NestJS) | Accounts, login, KYC, transaction PIN, custody and signing. Exposes `/internal/*` routes that pay-api calls to move money. Runs the payment-health checks and sends alert emails | Coolify | `production` branch |
| **SDP** | Stellar Disbursement Platform: rider bonuses, vendor branch payouts, Pay bulk payments | Coolify, its own stack and database | Pinned SDP release |
| **Postgres** | pay-api's records, in schema `pay` | Coolify | — |
| **Redis** | Job queue (Asynq) for pay-worker | Coolify | — |
| **Horizon** | Stellar's public API, mainnet | Stellar | — |

**pay-worker jobs:**

| Job | Does |
|---|---|
| `payment:confirm`, `payments:reconcile` | Confirms submitted USDC payments on Horizon; reconciles records against the chain |
| `deposit:poll`, `volume:index` | Detects incoming USDC deposits to Choppaddi wallets |
| `withdrawal:poll` | Follows withdrawals to completion |
| `checkout:advance`, `checkouts:sweep` | Moves USDC marketplace checkouts and their refunds forward |
| `merchant:settle`, `merchant:sweep`, `merchant:webhook` | Settles merchant payments and delivers merchant webhooks |
| `near:sweep`, `near:routes` | Follows NEAR Intents cross-chain top-ups; checks which routes are healthy |
| `sdp:submit`, `sdp:sweep` | Sends SDP batches; polls, reconciles and recovers them; runs the rider bonus cycle |

Each job is unique per tick, so running more than one pay-worker copy does not run a job twice.

---

## Security model

- **Keys live only in Nest.** pay-api and pay-worker never hold a Stellar secret key. Every payment is
  a call to a Nest `/internal/*` route, and user-initiated payments require the user's transaction
  PIN, which Nest checks.
- **pay-api authenticates to Nest with a service token** (`PAY_API_SERVICE_TOKEN`, the same value on
  both sides). It verifies users' Nest login tokens itself with the shared `JWT_ACCESS_SECRET`.
- **Internal routes are not public.** pay-api and pay-worker reach Nest over the private network.
  Public requests to `/internal/*` are refused at the edge.
- **SDP is reached over the private network** with an API key scoped to its three payout wallets. The
  SDP dashboard is restricted to the team.
- **Secrets** (tokens, API keys, database passwords, SDP encryption secrets) are kept in the
  deployment's environment and in the team password manager. They are never committed to a repository
  or written into documents.
- **The containers run as a non-root user**, built from a minimal Alpine image.

---

## How a change reaches production

```
feature branch ──PR──► staging ──(testnet)──► PR staging → production ──(mainnet)
```

1. **Branch from `staging`.** Each change is its own branch and pull request into `staging`.
2. **Checks.** Before opening the PR: `make lint` (gofmt and `go vet`) and `make test`. The CI
   workflow runs format, vet, build, `go test -race` and a Docker build.
3. **Review.** Every PR is reviewed before merge. Changes touching custody, PIN, signing or auth get a
   security review.
4. **Testnet.** Merging into `staging` deploys to testnet (Stellar testnet, SDP testnet). The change is
   tested there end to end.
5. **Release.** A PR from `staging` into `production` is opened and merged by the release owner.
   Merging it is the release.
6. **Nobody pushes to `production` directly**, including during an incident. A hotfix is a branch and
   a PR like any other change.

---

## Before a release

- [ ] **Read the diff** between `production` and `staging`: every commit in it is about to go live.
- [ ] **Migrations.** List new files in `migrations/`. Check each one against production's real
      schema, which can differ from testnet's. A migration must be additive (new tables, new nullable
      columns, new indexes) so the previous version of the code still runs if we roll back.
- [ ] **New settings.** Any new environment variable is set on **pay-api and pay-worker** (and Nest,
      if it needs one) **before** the deploy. A missing required setting stops boot.
- [ ] **Frontend build variables.** A new `NEXT_PUBLIC_*` value is set as a build variable; the
      frontend needs a new build, not a restart.
- [ ] **Order of services.** If pay-api calls a new Nest route, Nest is released first.
- [ ] **Payouts.** If the change touches SDP or any money movement, decide whether to pause the
      affected use case during the deploy.
- [ ] **Note the current version** (commit or image) of each app you will deploy, for rollback.
- [ ] **Timing.** Release when the team can watch the alerts for the next hour.

---

## Deploy order

1. **Nest**, when the release includes Nest changes that pay-api depends on. Nest applies its own
   migrations at start and checks its schema before it does.
2. **pay-api.** At start it takes a database lock, applies any new migrations in order, and logs
   `migrations up to date applied=<n>`. If a migration fails, pay-api exits and the new container never
   becomes healthy. Check the log before retrying.
3. **pay-worker.** It applies no migrations. If it starts before pay-api has migrated, its jobs fail
   and are retried until the tables exist, so the order is safe but pay-api first is cleaner.
4. **Gateway**, only when routes change.
5. **pay.choppaddi.com.** The `production` push builds and deploys the Worker through GitHub Actions.

After **any** environment change, restart the app: settings are read when the container starts, and
an edit does nothing until then.

---

## Check the deploy

1. **Health.** Both pay-api and pay-worker answer `GET /ready` (database and Redis reachable). The
   image's health check uses it; the deployment shows both as healthy.
2. **Boot logs.**
   - pay-api: `migrations up to date`.
   - pay-worker: `sdp worker scheduled`, `sdp reconcile on=true`, `sdp recovery on=true`.
   - Any `config problem=` line means a setting is missing or invalid. Optional features with a bad
     setting switch themselves off and log it rather than stop.
3. **The new code is the code answering.** Make one signed-in request that only the new version can
   answer (a new field or route). A container behind a stale internal alias can keep serving the old
   version even after a successful deploy.
4. **Payment health.** The CMS **Payment health** page shows every flow as OK, and no alert emails
   arrive.
5. **Smoke test** with small amounts: a USDC send between team wallets, and a NEAR top-up quote. For an
   SDP change, a one-payout Pay bulk to a team wallet.

---

## Configuration

**Rules:**
- **The network is set by `HORIZON_URL`**, never by `NODE_ENV` or `APP_ENV`. A testnet Horizon URL
  means testnet. Several features refuse to start on the wrong network (for example NEAR `live` mode on
  testnet, or simulated mode on mainnet).
- **Required settings stop boot** when missing or invalid. Optional feature groups (SDP
  reconciliation, recovery, alerts) are all-or-nothing: a partial or bad group switches that feature
  off and logs why.
- **No hardcoded values.** Asset issuers, accounts, fees, limits and timeouts come from settings.
- **Database connections:** `DB_MAX_CONNS` is per process. Keep the total across pay-api, every
  pay-worker copy and anything else on the same database within its connection limit.

**pay-api and pay-worker settings, by group:**

| Group | Settings |
|---|---|
| Core | `APP_ENV`, `HTTP_ADDR`, `LOG_LEVEL`, `DATABASE_URL`, `DB_MAX_CONNS`, `REDIS_URL`, `WORKER_CONCURRENCY`, `ALLOWED_ORIGINS`, `HTTP_READ_TIMEOUT`, `HTTP_WRITE_TIMEOUT`, `SHUTDOWN_TIMEOUT` |
| Nest | `NEST_API_URL` (private address, ending `/api/v1`), `PAY_API_SERVICE_TOKEN`, `JWT_ACCESS_SECRET` |
| Stellar | `HORIZON_URL`, `USDC_ASSET_CODE`, `USDC_ISSUER_ADDRESS`, `NGNC_ASSET_CODE`, `NGNC_ISSUER_ADDRESS`, `GHSC_ISSUER_ADDRESS` |
| Platform accounts (public keys only) | `VAULT_PUBLIC_KEY`, `USDC_COLLECTION_PUBLIC_KEY`, `PAYMENT_PUBLIC_KEY`, `REVENUE_PUBLIC_KEY`, `RIDER_OFFLINE_SALES_PUBLIC_KEY` |
| Fees | `PAY_NGNC_FIAT_FEE_RATE`, `PAY_GHSC_FIAT_FEE_RATE` |
| USDC deposits | `USDC_DEPOSIT_INDEX_INTERVAL`, `USDC_DEPOSIT_INDEX_RATE_PER_SEC` |
| USDC checkout | `USDC_CHECKOUT_ENABLED`, `USDC_CHECKOUT_MAINNET`, `USDC_CHECKOUT_MARGIN`, `EXCHANGE_RATE_API_KEY` |
| NEAR Intents | `NEAR_INTENTS_MODE` (empty = off, `live` on mainnet), `NEAR_INTENTS_BASE_URL`, `NEAR_INTENTS_API_KEY`, `NEAR_SOURCE_ASSETS`, `NEAR_STELLAR_USDC_ISSUER`, `NEAR_REFUND_INTENTS_ACCOUNT`, `NEAR_TOPUP_MIN_USDC`, `NEAR_TOPUP_MAX_USDC`, `NEAR_SLIPPAGE_BPS`, `NEAR_QUOTE_*`, `NEAR_WATCH_*`, `NEAR_LATE_*`, `NEAR_ROUTES_*`, `NEAR_ALERT_*`, `NEAR_EXPORT_*` |
| Payment links | `PAYMENT_LINK_BASE_URL`, `PAYMENT_LINK_MIN_USDC`, `PAYMENT_LINK_MAX_USDC`, `PAYMENT_LINK_DEFAULT_TTL`, `PAYMENT_LINK_MAX_TTL`, `PAYMENT_LINK_QUOTE_TTL`, `PAYMENT_LINK_PUBLIC_RATE_PER_MIN` |
| Merchant API | `MERCHANT_SECRET_KEY`, `MERCHANT_API_MAX_KEYS`, `MERCHANT_API_RATE_PER_MIN`, `MERCHANT_WEBHOOK_TIMEOUT`, `MERCHANT_EXPORT_ROLES` |
| SDP | `SDP_*` (connection, wallets, assets, polling, pause switches, reconciliation, recovery); listed in the SDP operational runbook |

**Nest settings that belong to Pay:**

| Setting | Purpose |
|---|---|
| `PAY_API_SERVICE_TOKEN` | Must equal pay-api's; authorises `/internal/*` calls |
| `PAY_ALERT_EMAILS` | Who receives every Pay alert |
| `PAYMENT_HEALTH_ALERTS_ENABLED` | `true` turns on the scheduled health alerts |
| `PAYMENT_HEALTH_INTERVAL_MINUTES`, `PAYMENT_HEALTH_WINDOW_MINUTES` | How often to check, over how long a window |
| `PAYMENT_HEALTH_MIN_ATTEMPTS`, `PAYMENT_HEALTH_MAX_FAILURE_RATE` | Failure-rate alert threshold |
| `PAYMENT_HEALTH_STUCK_MINUTES`, `PAYMENT_HEALTH_STUCK_MINUTES_<FLOW>` | When a payment counts as stuck, overall or per flow |
| `PAYMENT_HEALTH_MIN_BALANCES` | Platform accounts to watch, as `ACCOUNT:ASSET:MIN` entries |
| `SDP_RIDER_NGNC_ADDRESS`, `SDP_VENDOR_USDC_ADDRESS`, `SDP_PAY_BULK_ADDRESS` | Where Nest sends SDP batch funding |

---

## Monitoring and alerts

**One channel.** Every Pay alert is an email to `PAY_ALERT_EMAILS`, sent by Nest's alerting service.
Repeats are throttled, and open problems are re-sent on a schedule until fixed.

**Payment health (Nest).** Every `PAYMENT_HEALTH_INTERVAL_MINUTES`, Nest checks each Pay flow over the
last `PAYMENT_HEALTH_WINDOW_MINUTES`:

| Flow | Covers |
|---|---|
| `ngnc` | NGNC wallet payments |
| `usdc_send` | USDC sends |
| `pay_withdrawal` | Withdrawals to a bank |
| `usdc_checkout`, `checkout_refund` | Marketplace orders paid in USDC, and their refunds |
| `merchant` | Merchant API payments |
| `sdp` | SDP payouts |
| `near` | NEAR Intents top-ups |

It alerts on a failure rate above `PAYMENT_HEALTH_MAX_FAILURE_RATE` (once there are at least
`PAYMENT_HEALTH_MIN_ATTEMPTS`), on payments stuck past their time limit ("Payment health: `<flow>`",
high), and on any watched account below its minimum ("Low balance: `<account>` `<asset>`", critical).
The CMS **Payment health** page shows the same picture live.

**pay-worker alerts** cover what Nest can't see:
- **SDP:** reconciliation mismatches, escalated payouts, underfunded wallets, stuck batches, blocked
  refunds, a refused or expiring API key. Each is described, with its fix, in the SDP operational
  runbook.
- **NEAR Intents:** routes down and back, no route left, stuck or unrecorded top-ups, refunds owed,
  failure spikes.

**Dashboards (CMS):** Payment health; SDP payouts; SDP recovery; NEAR monitoring.

**Logs:** structured logs from pay-api and pay-worker in the deployment's log view. Keys and tokens are
never logged.

---

## Controls and limits

Switches that stop or limit a flow without a code change. Each takes effect after a restart of the apps
that read it.

| Control | Effect |
|---|---|
| `SDP_RIDER_ENABLED`, `SDP_VENDOR_ENABLED`, `SDP_PAY_BULK_ENABLED` = `false` | Pauses that SDP use case; money already sent is still followed and refunds still happen |
| `USDC_CHECKOUT_ENABLED` = `false` | Turns off paying marketplace orders with USDC |
| `NEAR_INTENTS_MODE` empty | Turns off NEAR top-ups; the app falls back to "USDC on Stellar" |
| `NEAR_TOPUP_MIN_USDC`, `NEAR_TOPUP_MAX_USDC` | Size limits per NEAR top-up |
| `PAYMENT_LINK_MIN_USDC`, `PAYMENT_LINK_MAX_USDC` | Size limits per payment link |
| `MERCHANT_API_RATE_PER_MIN`, `PAYMENT_LINK_PUBLIC_RATE_PER_MIN` | Request rate limits |
| Unverified-user USDC limits | Caps USDC top-ups and checkout for users without KYC |

**In an incident:** switch off the affected flow first, then investigate.

---

## Rollback

1. **Stop the damage.** If money is moving wrongly, switch the flow off ([Controls and limits](#controls-and-limits)).
2. **Redeploy the previous version** of the affected app (the commit or image noted before the
   release). For the frontend, roll the Worker back to its previous deployment.
3. **Then fix forward.** Revert the change on a branch, PR it through `staging` to `production`.

**Migrations are not rolled back automatically.** Because every migration is additive, the previous
code runs on the new schema. Each migration has a matching `.down.sql`, but it is run by hand only, by
the owner, after a backup, and only if the old code truly can't run on the new schema.

**Settings:** an environment change is rolled back by restoring the old value and restarting.

---

## Backups and recovery

- **Databases** (pay-api, Nest and SDP) are backed up daily to off-site storage, with an alert if a
  backup is missed.
- **Secrets** are kept in the team password manager as well as in the deployment, so a lost server
  can't lose them. SDP's wallet keys can only be recovered with its encryption secrets.
- **The chain is the final record.** Every payment has a Stellar transaction hash. After a restore,
  pay-worker's reconciliation compares the restored records with Horizon and flags any difference.
- **Restoring SDP** is covered step by step in the SDP operational runbook.
