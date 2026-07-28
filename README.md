# Tranquillo

Tranquillo is a Virtuoso Path A strategy for Maestro. It emits a KRW sleeve target
for a monthly buy-only contribution workflow; Maestro owns data acquisition,
order generation, account state, approval, and execution.

## Strategy

Default allocation:

- `TIGER_NASDAQ100_LEVERAGE`: 60%
- `KODEX_US_DIVIDEND_DOWJONES`: 40%

The strategy requests tradable `price` data for both domestic ETFs and returns a
`TargetAllocationResult` with KRW sleeve allocations. It does not call KIS or any
other broker/data API directly.

The manifest supports `paper` and `live_approval`. Live approval support means
Maestro may run the strategy in a live approval workflow; it does not move broker,
quote, account, or order-submission logic into Tranquillo.

## Maestro Registration

Tranquillo ships an app fragment at
`configs/fragments/tranquillo.yaml`. The fragment owns the strategy entrypoint,
default 60/40 strategy config, KRW sleeve membership, domestic ETF instrument
metadata, Yahoo symbol map hints, and the recommendation that this app is best
used with Maestro's `buy_only_contribution` order generation mode.

Operator profiles still own money-moving choices such as broker account,
execution sleeve routing, approval, risk limits, state/audit paths,
`order_posture`, `monthly_budget`, and `buy_day`. Those values should live in
the Maestro operator config or in a private operator-local overlay, not in the
app fragment.

```yaml
app_fragment_paths:
  - /root/projects/Symphony/Virtuoso/Tranquillo/configs/fragments/tranquillo.yaml

strategies:
  - id: tranquillo
    enabled: true
    weight: 1.0
```

Use Maestro's `buy_only_contribution` execution mode to turn this target into
monthly buy-only orders. In Symphony operator profiles this is normally resolved
through `strategy_accounts.yaml`: Tranquillo can map to one execution sleeve, or
to an operator-owned `multi_account_contributions` group when one Tranquillo
target must be allocated across several accounts. The app still emits one 60/40
target; Maestro owns account routing, `contribution.monthly_budget`,
`min_monthly_budget`, `max_monthly_budget`, and `buy_day`. Standalone examples
may still set `execution.contribution.monthly_budget` and
`execution.contribution.buy_day` directly.

Symphony's Tranquillo v1 group uses the domestic ETF substitutes as one
aggregate portfolio:

- `kis_ps / tranquillo_ps`: fixed 500,000 KRW monthly buy, SCHD-like domestic ETF
  only (`KODEX_US_DIVIDEND_DOWJONES`).
- `kis_isa / tranquillo_isa`: at least 1,660,000 KRW is required before a monthly
  buy can proceed; when cash is available, Telegram asks how much ISA cash to
  use. Both `TIGER_NASDAQ100_LEVERAGE` and `KODEX_US_DIVIDEND_DOWJONES` are
  allowed.

Maestro sums current holdings across the group accounts, applies the PS SCHD-like
buy first when funded, and uses ISA cash to move the combined Tranquillo holdings
toward the 60/40 target. It does not sell existing positions to force the target.

If the Tranquillo execution sleeve opts in to `contribution.funding_request`, a
monthly buy day with cash below `min_monthly_budget` creates a Telegram funding
request instead of silently producing no order. The funding request is only an
operator reminder to add cash. If the sleeve opts in to
`contribution.budget_request` and cash is at or above the minimum, Maestro sends
a separate Telegram budget request before generating orders. The operator can
choose the minimum, the recommended monthly amount, the full available cash, or
enter a custom `/budget <request_id> <amount>`. Budget selection only regenerates
the signal; any resulting orders still require separate Telegram approval.
Maestro applies the fee buffer once when calculating spendable account cash.
Large selected budgets are split at the operator profile's per-order notional
limit and remain subject to its independent daily notional and order-count
limits. The operator profile must also keep its explicit KRX holiday list current
so the 25th correctly rolls to the next trading day.

## Live Approval Preparation

`configs/tranquillo_kis_live_approval.example.yaml` is a safe example for KIS ISA
domestic ETF approval flow:

- It composes `configs/fragments/tranquillo.yaml`.
- KRW sleeve only.
- KIS domestic stock broker product only.
- ETF broker symbols `418660` and `489250`.
- Telegram approval required.
- Market session, reconciliation, broker quote, and broker risk gates enabled.
- Daily and per-order notional caps configured.
- `live_order_enabled: false` and `live_order_dry_run: true` by default.

Use private, uncommitted config for actual operation. Only that private config
should flip to `live_order_enabled: true` and `live_order_dry_run: false`.

Required KIS and approval values must come from environment variables:

```bash
export KIS_ACCOUNT_ID=...
export KIS_APP_KEY=...
export KIS_APP_SECRET=...
export KIS_ACCESS_TOKEN=...
export KIS_APPROVAL_KEY=...
export TELEGRAM_BOT_TOKEN=...
```

Do not commit account numbers, tokens, app keys, or Telegram chat/user IDs.

## Maestro Runtime Install

Install Tranquillo into the Maestro virtualenv before loading the strategy from a
Maestro config:

```bash
cd /root/projects/Symphony/Maestro
uv pip install --python .venv/bin/python /root/projects/Symphony/Virtuoso/Tranquillo
```

Use a normal package install for operator rehearsals so Maestro does not depend
on `PYTHONPATH` or an editable source path. Reinstall with the same command after
Tranquillo code changes.

Then progress through the operational modes:

1. Paper: run the Yahoo paper config and confirm target allocations and
   buy-only contribution orders.
2. Dry-run approval: run the live approval example with
   `live_order_enabled: false` and `live_order_dry_run: true`; confirm Telegram
   approval and live gates block broker submission.
3. Live approval: use a private config with real env vars and explicit operator
   approval before broker submission.
