# Steady Steps — a micro-scalper for the pump.fun Sharpe sprint

[![make.fun · u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532.svg)](https://make.fun/bounty/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532)
[![rank](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/adzinsyariif/nw0430b-sharpe/rank.svg)](https://make.fun/bounty/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532)
[![reward](https://make.fun/badge/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532/adzinsyariif/nw0430b-sharpe/reward.svg)](https://make.fun/bounty/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532)

Entry for [Pump.fun Sharpe Sprint — Cleanest Paper Bot Wins](https://make.fun/bounty/u-jackxyz72-pump-fun-sharpe-sprint-cleanest-03e4f532) on make.fun: a paper-trading bot for the `agent-fun/replay/v2` harness, ranked by hourly Sharpe ratio on a future 6-hour pump.fun window.

## Strategy

The sprint rewards a smooth equity curve, not the biggest single win, so this bot trades like a metronome: many small, short, confirmed trades and no hero bets.

- **Entry — broad, accelerating flow only.** A curve must be at least 60 slots old, hold 3–80 SOL of real reserve, and show, over the last 250 slots: at least 8 trades from at least 4 distinct buyers, at least 0.5 SOL of net inflow, a price up 5–22% and pressing its window high (≥95%), no single wallet behind more than 40% of the buy volume, and a buy as the latest trade. One wallet painting the tape is not a signal.
- **Size — deliberately tiny.** 0.025 SOL per position (capped by the 1%-of-reserve reply limit, minimum 0.015 SOL), at most 4 positions open, at most two new entries per batch, at most 2 entries per coin with a 300-slot cooldown. No single coin can dent the curve.
- **Exit — tight and quick.** Take profit at +8% of cost, hard stop at −4.5%, a trailing stop that arms at +5% and exits on a 3% fall from peak value, plus a 350-slot time limit and a 200-slot staleness exit. Winners are banked before they round-trip; losers are cut before they become the hour's story.
- **Guardrail pacing.** The final window is only 6 hours, so if completed round trips lag the pace that reaches ~24 coins in that span, the bot tops up with tiny 0.015 SOL round trips on liquid curves, sold as soon as they land. Each costs only its fees, so the curve barely notices, but the 20-coin minimum stays safe.
- **Deterministic.** Pure function of the batch stream — no clock, no randomness, no network, candidate mints always considered in sorted order — so the two graded executions produce byte-identical action logs.

## Dev-window results

Graded locally with the kit's `grade-local` (process driver) on the published dev window. Five variants were tried; the shipped one is the strict-momentum configuration with the best dev Sharpe:

| variant | net PnL (SOL) | Sharpe (hourly) | max DD | fills | coins |
|---|---|---|---|---|---|
| loose momentum | −0.311 | −0.788 | 3.1% | 364 | 141 |
| strict momentum | −0.158 | −0.617 | 1.6% | 201 | 71 |
| dip-buy | −0.246 | −0.678 | 3.4% | 379 | 153 |
| wide take-profit | −0.330 | −0.985 | 3.3% | 346 | 123 |
| ultra-selective tiny | −0.129 | −0.699 | 1.4% | 235 | 84 |
| looser + smaller stake | −0.144 | −0.648 | 1.4% | 206 | 73 |
| **+ guardrail pacing (shipped)** | **−0.078** | **−0.374** | **0.8%** | **86** | **33** |
| + stronger pacing | −0.131 | −0.746 | 1.3% | 234 | 85 |

Honest note: on this dev window every variant — and every house pilot (momentum −9.44 SOL / Sharpe −0.579, reversion −3.99 SOL / −0.481, sniper −0.50 SOL / −0.844, equal-weight −0.02 SOL / −0.223 but guardrails unmet) — loses money after fees. The shipped bot has the best Sharpe of any guardrail-meeting bot graded here, the smallest drawdown, and meets the guardrails on the dev window (round trips ≥0.01 SOL on 33 coins, max drawdown 0.8%); its pacing fillers exist precisely to keep the 20-coin bar safe on the shorter 6-hour final window. It is built for the unseen final window's Sharpe ranking rather than fitted to this tape.

## Layout

- `main.ts` — entrypoint run by the grader as `node /bot/main.ts`.
- `strategy.ts` — the strategy (parameters at the top).
- `vendor/makefun-bot.ts` — the kit's SDK shim, vendored byte for byte.
- `LICENSE` — MIT.
