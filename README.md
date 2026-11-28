[![make.fun · u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed.svg)](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed?utm_source=github&utm_medium=readme&utm_campaign=u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)
[![rank](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/viperboyz/pump-fun-bot-sprint-01/rank.svg)](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)
[![reward](https://make.fun/badge/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed/viperboyz/pump-fun-bot-sprint-01/reward.svg)](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed?utm_source=github&utm_medium=readme&utm_campaign=u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)

[Pump.fun Bot Sprint: Make Bot And Win — bounty on make.fun](https://make.fun/bounty/u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed)

# Pump.fun Bot Sprint — calm-launch sniper

A paper-money trading bot for pump.fun-style Solana markets, for the make.fun bounty
"Pump.fun Bot Sprint: Make Bot And Win" (u-riidzhsn-pump-fun-bot-sprint-make-bot-and-win-cb203fed).

`strategy.ts` watches every coin from its CreateEvent and buys only calm launches: several
different buyers, several trades, net SOL flowing in, the creator not selling, a small creator buy,
a real reserve of at least 2 SOL, and a run-up of at most +40% — all judged within one slot of the
coin appearing. One buy per coin (0.05 SOL, capped at 1% of the real reserve). Exits are measured
against the reserves at the moment the buy was decided: stop-loss −3%, take-profit +200%, at most
900 slots held, out at once when the creator sells, out when the coin goes quiet for 300 slots.
Probe buys are disabled for this sprint: on the kit's dev window each 0.011 SOL probe lost about
0.72M lamports to fees (a probe round trip costs ~4.4% of its size), while strict buys alone clear
the 20-coin bar — the final window is unsampled 6h, about 100 strict buys expected from the
1/16-sampled 24h dev data.

On the kit's dev window (24h, 1,222 coins) the bot measured net +0.0200 SOL, hourly Sharpe +0.043,
max drawdown 0.62%, 25 coins and 25 round trips — positive, but the edge sits on 2 of 25 coins, so
the 90% interval still spans zero and the final six-hour window is a lottery.

`main.ts` is the harness driver: it runs the strategy through the vendored wire shim
(`vendor/makefun-bot.ts`, a byte-identical copy of the kit's SDK).

## Files

- `strategy.ts` — the strategy: calm-launch filter, one buy per coin, decision-price exits.
- `main.ts` — the driver the harness runs (`node /bot/main.ts`).
- `vendor/makefun-bot.ts` — the kit's wire shim, unmodified.
- `package.json` — `{"type": "module"}`.

## License

MIT. See `LICENSE`.
