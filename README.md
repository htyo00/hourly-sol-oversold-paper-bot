# Hourly SOL/USDC Oversold Paper Bot

[![make.fun](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![make.fun rank](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/htyo00/hourly-sol-oversold-paper-bot/rank.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)
[![make.fun reward](https://make.fun/badge/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc/htyo00/hourly-sol-oversold-paper-bot/reward.svg)](https://make.fun/bounty/u-luna-dev-hourly-sol-usdc-paper-ec0ccdcc)

Deterministic paper-trading bot for the make.fun hourly SOL/USDC
challenge (`solana-bars-1h`, forward 72h, ranked by net PnL; paper
money only, no real funds).

Strategy: oversold mean-reversion. Every 6 hourly bars it ranks the
7-symbol universe by adaptive RSI (period up to 14) and holds the
top 4 names with RSI < 35 at 25% each; otherwise it sits in cash.
Rebalance is two-step (sells one bar, buys the next) because sell
proceeds never fund a buy in the same reply. A small guardrail
fallback places 5% buys if fewer than 8 orders have been sent by
bar 48, so the minimum-trades guardrail is met even in a strong
uptrend.

Local evidence on the kit dev window (136 bars, next-open fills,
15 bps/side): buy-and-hold averaged about -$279 per rolling 72h
slice; this strategy averaged about +$191 (median +$138) and beat
buy-and-hold in 8 of 9 slices. Past dev performance does not
guarantee the forward window.

Entrypoint: `main.py` (Python 3.13, standard library only) using
the vendored `vendor/makefun_bars.py` SDK from the competition kit.
