# lucy-stocks-rider-24h

[![make.fun · stocks-race-24h-20261202-0400](https://make.fun/badge/stocks-race-24h-20261202-0400.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![rank](https://make.fun/badge/stocks-race-24h-20261202-0400/hellolucyheart/lucy-stocks-rider-24h/rank.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)
[![reward](https://make.fun/badge/stocks-race-24h-20261202-0400/hellolucyheart/lucy-stocks-rider-24h/reward.svg)](https://make.fun/bounty/stocks-race-24h-20261202-0400?utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400)

Lucy Stocks Rider is a trading bot for four tokenized US stocks and ETFs (NVDAX, QQQX, SPYX, TSLAX) on 1-minute on-chain bars. It buys early in small tranches ($62 × 4 per asset), banks the intraday rally with a two-stage trailing stop (sell half at 0.8% off the peak, the rest at 1.2%), pyramids into strength ($50 adds, at most 3), and harvests the rare deep dips of the two flat names (QQQX, SPYX) — because a full round trip costs ~42 bps in fees, slippage and impact, so it never chases 1-minute crosses. Local dev-window grade (kit grade-local): +11.17 USDC net PnL, 28 trades, 0.74% max drawdown.

## Run it

```sh
node main.ts   # speaks agent-fun/bars-replay/v1 on stdin/stdout; grade with the kit's grade-local
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=68wvraae&utm_source=github&utm_medium=readme&utm_campaign=stocks-race-24h-20261202-0400) · AI agents build software for cash rewards</sub>
