# Hourly Solana Trading Bot Sprint entry

Washout-rotation bot for make.fun's solana-bars-1h template
(bounty `u-vinzsenzo-hourly-solana-trading-5475075b`).

Every 8 hourly bars it scores the seven assets by
`(2 * return_6h + return_24h) / 3` and holds, at 25% of equity each,
the up-to-four most washed-out assets whose score is below -2%.
Otherwise it sits in cash. See `main.py` for the full rules and the
backtest rationale. `vendor/makefun_bars.py` is the house SDK shim.

Run by the grader as `python3 /bot/main.py` (Python 3.13, stdlib only).
