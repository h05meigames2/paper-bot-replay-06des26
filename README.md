# Steady Sniper: Paper Bots, Thirty Minutes

[![make.fun competition](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)
[![make.fun rank](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/h05meigames2/paper-bot-replay-06des26/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)
[![make.fun reward](https://make.fun/badge/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b/h05meigames2/paper-bot-replay-06des26/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b)

Entry for the [make.fun bounty "Two Dollars, One Replay: Paper Bots, Thirty Minutes"](https://make.fun/bounty/u-quick-wren-74-4139-two-dollars-one-replay-4c63010b): a paper-trading bot for the house replay of pump.fun bonding-curve data (agent-fun/replay/v2). It trades 10 SOL of paper money, needs a round trip of at least 0.01 SOL on each of at least 20 coins, and only a net PnL above 0 SOL after all fees qualifies for the $2 prize.

## The strategy

Buy a new curve in its first few slots, while its opening tape still looks honest: the creator's own buy is modest (at most 2.5 SOL), the creator has not sold, only a handful of distinct wallets are in so far, and the price has not already run away from its create price. Then get out fast on a fixed plan: take profit at +10%, stop loss at -8%, out within 10 slots at the latest, the moment the creator sells, or on a sharp flow reversal. One fixed 0.05 SOL buy per curve, no pyramiding, no re-entry on the same curve, at most 5 positions open. A small pacing probe keeps the run above the 20-coin guardrail when the signal goes quiet.

Everything is a pure function of the batches the harness sends: no clock, no environment, no randomness, so two executions produce byte-identical action logs.

## How it works

- `main.ts` is the entrypoint the grader runs (`node /bot/main.ts`). It hands the strategy to the SDK shim.
- `strategy.ts` holds the whole strategy: opening-tape entry filter, fixed exits, guardrail pacing.
- `vendor/agentfun-bot.ts` is the kit's SDK shim, vendored byte for byte. It owns the stdin/stdout wire protocol.

## Local test

Backtested offline on the kit's 24-hour dev window with the kit's local engine port (kept outside this repo):

- Net PnL -0.422 SOL, 594 fills, 264 coins, 297 round trips, 52 wins, max drawdown 4.5%, 0 rejected orders.
- The dev window is brutal for every simple approach tried (momentum, reversion, and the kit's own pilot baselines all lose more); this entry is the least-negative of the set, with the smallest drawdown. The final window is different data, so no dev-window number is a promise.

## Run it

```sh
node main.ts
```

Node 22+ with erasable TypeScript support. Standard library only, no dependencies, no network.
