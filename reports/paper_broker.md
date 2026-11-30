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
- US USD: equity=9,810.47, cash=7,640.13, return=-1.90%, max_dd=-4.60%, halt=False, positions=1, trades=8, dividends=0.00

## This run

- order/action events: 3
- 2026-11-30 US XOM SELL FILLED VERIFICATION_REVOKED
- 2026-11-30 US CVX BUY BLOCKED NOT_FROZEN_VERIFIED
- 2026-11-30 US XOM BUY BLOCKED NOT_FROZEN_VERIFIED
