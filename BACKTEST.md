# Backtest — polar-night-sol-sprint

Strategy: strict oversold mean-reversion (RSI(14) < 28 and close > 1.2σ
below its 20h mean; 20% of equity per dip, max 4 positions; exits RSI > 60,
+2.0 ATR target, −2.5 ATR stop, 24-bar time stop; paced $90 exploration
sleeve targeting 14 filled trades). This is deliberately different from the
two Solana entries built the previous day, which were both regime-gated
momentum rotations (rank by trailing momentum, top-names deployment on a
12-bar rebalance clock, median-trend exposure gate). No ranking, no
rebalance clock, no regime gate here — per-symbol capitulation entries with
per-position exits.

## Method

Rolling 72-hour windows (the final window's duration) over the kit's dev
bars (136 hourly bars × 7 symbols), starts every 2 bars → 33 overlapping
windows. Decisions at a bar's close fill at the next bar's open; 15 bps
cost per side (10 bps fee + 5 bps slippage; pool impact negligible at this
size against >$1.5M depth); positions flattened at the last close.
Buy-and-hold is equal-weight across all seven symbols with the same costs.
The dev tape is a broad downtrend (every symbol −3% to −14% over 136 bars),
so buy-and-hold is negative in most windows — beating it here is necessary,
not sufficient, evidence.

## Results (33 windows, $10,000 capital)

| metric | strategy | buy-and-hold |
| --- | ---: | ---: |
| median PnL | +$93 | −$363 |
| 90th-percentile PnL | +$334 | — |
| worst-window PnL | −$80 | — |
| windows beating buy-and-hold | 91% (30/33) | — |
| trades per window (min / median) | 14 / 20 | 7 |
| worst max drawdown | 1.4% | — |

Guardrails (≥8 trades, ≤25% drawdown): worst window clears trades by 75%
and drawdown by an order of magnitude.

## Variants tried and rejected

- Donchian breakout + ATR trailing stop + pyramiding: median −$100 to
  −$175 across lookbacks/trails, beat buy-and-hold only ~65%.
- Hybrid (mean-reversion + breakout sleeve): median −$17 to −$139, worse
  worst window (−$350 to −$457); the breakout sleeve bled in this tape.
- Loose mean-reversion (RSI < 35–40): median +$22 to +$37, worst −$147 to
  −$223 — more trades, worse tail. Strict RSI < 28 is the edge.
- Parameter plateau: RSI entry 26–30, target 2.0–2.5 ATR, size 14–25% all
  behaved alike (median +$53 to +$96); shipped values sit mid-plateau.

## Honest caveats

One 136-bar dev tape, overlapping windows, and a downtrend that flatters a
cash-default dip buyer. In a straight-line rally this bot sits in cash and
loses to buy-and-hold by design; its path to a paid place is a choppy or
falling final window where snap-backs repeat. No win is claimed.

## Grade-local (kit, dev window, process driver)

Net PnL +$173.14 (return +1.73%), 32 trades over 7 symbols, win rate 75%,
max drawdown 2.43%, guardrails met, two executions reproduced byte for
byte. Buy-and-hold baseline on the same dev window: −$869.34, 7 trades,
max drawdown 10.92%. Docker driver unavailable on this machine
(`spawnSync docker ENOENT`); process driver used, so result_sha256 will
differ from the server's.
