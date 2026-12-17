# APEX raw-execution shadow paper broker

- broker: paper-broker-1.4-raw-execution
- price_basis: RAW_EXECUTION
- live orders: NEVER
- fee/slippage each side: 0.15% / 0.05%
- dividends: credited as gross virtual cash (taxes ignored)
- stock splits: integer-safe quantity/cost-basis adjustment; ambiguous fractional cases fail closed
- validation/promotion remains independent from broker P/L

## Accounts

- KR KRW: equity=9,854,899.12, cash=9,854,899.12, return=-1.45%, max_dd=-2.39%, halt=False, positions=0, trades=4, dividends=0.00
- US USD: equity=9,789.78, cash=5,189.50, return=-2.10%, max_dd=-4.60%, halt=False, positions=2, trades=9, dividends=0.00

## This run

- order/action events: 3
- 2026-12-17 US CVX BUY BLOCKED NOT_FROZEN_VERIFIED
- 2026-12-17 US BRK-B BUY FILLED SIGNAL_ENTRY
- 2026-12-17 US XOM BUY BLOCKED NOT_FROZEN_VERIFIED
