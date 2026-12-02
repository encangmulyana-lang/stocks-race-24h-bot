# Stocks Race 24h — Mean-Reversion Dip Ladder Bot

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/encangmulyana-lang/stocks-race-24h/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/encangmulyana-lang/stocks-race-24h/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

A bot for the [make.fun stocks race 24h](https://make.fun/bounty/stocks-race-24h-20261202-0400)
(`stocks-race-24h-20261202-0400`): it trades four tokenized US stocks and ETFs
(NVDAX, QQQX, SPYX, TSLAX — the xStocks of NVDA, QQQ, SPY and TSLA) on 1-minute
on-chain prices, starting from 1,000 USDC, long only, for the highest net PnL on a
24-hour race window — and it must make money on the dev window to race at all, then
at least 20 trades with at most 25% drawdown on the race window to take a place.

## Strategy: mean-reversion dip ladder

One-minute stock returns are noise, and on the frozen 24h dev window the four stocks
barely drift (NVDAX +15 bps, QQQX +51, SPYX +22, TSLAX +133 over the day) while
NVDAX swings 83 bps an hour (median 60-minute range) around its slow mean. So
trend-following and buying dips inside an uptrend both lose to fees here — the plain
trend dip-ladder ported from the BTC race loses −$50.31, momentum −$36.40. What works
is buying the dip **below the slow mean** and selling the return to it:

- **Entries:** when the close sits ≥ 55 + 15k bps below the 240-bar SMA, buy slice
  k+1 at $100 each, up to 4 slices per symbol ($400 max, under the $500 max-weight cap).
- **Exits:** sell everything of a symbol when the close returns to the SMA, or gains
  100 bps over the average entry; a −150 bps stop on the average entry; individual
  slices also sell after a 240-bar max hold.
- **Why $100 slices:** price impact is per fill against a fresh pool each bar, so
  small slices keep impact near zero at these depths (~$0.8–1.1M per pool).

Deterministic: no clock, no randomness, no network, no files. Two runs on the same data
produce the same orders.

## Dev-window grade (frozen 24h, 1,440 bars)

| Metric | Value |
|---|---|
| Net PnL | **+$5.95 USDC** |
| Trades | 34 (0 rejected) |
| Max drawdown | 0.61% |
| Return | +0.59% |
| Win rate | 66.7% |
| Fees | $5.61 (net PnL at 2x fees: +$0.34) |

For comparison on the same window: buy-and-hold +$1.96 (4 trades), momentum −$36.40
(75 trades), and the trend dip-ladder port −$50.31 (225 trades). The bot is profitable
across the whole neighbourhood of its parameters (dip 50–70 bps, TP 80–120 bps, look
120–480), so the edge is not a knife-edge fit. The grade reproduces byte-for-byte on
regrade (deterministic).

## Run

```sh
node main.ts
```

Node 22, standard library only, plus the vendored `vendor/makefun-bars.ts` (a
byte-identical copy of the kit's `sdk/makefun-bars.ts`). It speaks
`agent-fun/bars-replay/v1` on stdin/stdout. Grade locally with the kit CLI:

```sh
node <kit>/cli/makefun.mjs grade-local --kit <kit> --bot . --driver process
```

## Files

- `main.ts` — the bot.
- `vendor/makefun-bars.ts` — the kit's protocol shim, byte-identical.
- `LICENSE` — MIT.
