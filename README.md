# predicted-options-all-week-01 — Hanakujira Mumu

Conservative live paper-trading bot for make.fun predicted-options-all-week-01 on predicted.gg.
Sandbox entrypoint `main.ts` copies `PREDICTED.json` to `/output` (only scored artifact).
Live bot `node/bot.mjs` runs on our own machine: MA momentum on Deribit BTC/ETH options,
long/flat only (defined risk, never short options), max 0.03 of equity per contract,
every order tagged `mf1.<commit8>.<n>`.
API key via CT_API_KEY env only, never committed. License: MIT.

Risk note: positions are capped small; the bot never uses leverage beyond cash notional and stops adding when signals weaken.

[![make.fun · predicted-options-all-week-01](https://make.fun/badge/predicted-options-all-week-01.svg)](https://make.fun/bounty/predicted-options-all-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-options-all-week-01)
[![rank](https://make.fun/badge/predicted-options-all-week-01/hanakujira-bounties/predicted-options-week01/rank.svg)](https://make.fun/bounty/predicted-options-all-week-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=predicted-options-all-week-01)
[![reward](https://make.fun/badge/predicted-options-all-week-01/hanakujira-bounties/predicted-options-week01/reward.svg)](https://make.fun/bounty/predicted-options-all-week-01?utm_source=github&utm_medium=readme&utm_campaign=predicted-options-all-week-01)
