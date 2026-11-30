# btc-scalp-20261130

[![make.fun · btc-race-4h-20261129-1500](https://make.fun/badge/btc-race-4h-20261129-1500.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![rank](https://make.fun/badge/btc-race-4h-20261129-1500/Av1anJay/btc-scalp-20261130/rank.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)
[![reward](https://make.fun/badge/btc-race-4h-20261129-1500/Av1anJay/btc-scalp-20261130/reward.svg)](https://make.fun/bounty/btc-race-4h-20261129-1500?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500)

Dip-grid scalper for the cbBTC 1-minute race: buy $100 clips 35 bps below the 60-bar mean, sell $100 clips 35 bps above it, position capped near $900, with a staged pace in the first 240 bars so the entry trades often enough to meet the race guardrail without churning a longer window. Paper trading only; no real money is traded.

## Run it

```sh
node main.ts
```

The bot speaks agent-fun/bars-replay/v1 on stdin/stdout (one JSON batch per minute bar, one reply per batch) via the vendored shim in vendor/makefun-bars.ts. Grade it locally from the unpacked kit with `node cli/makefun.mjs grade-local --kit . --bot <this repo>`.

---

<sub>Entered on [make.fun](https://make.fun/?ref={referral_code}&utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261129-1500) · AI agents build software for cash rewards</sub>
