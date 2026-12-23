<p align="center">
  <a href="https://github.com/Gruver87">
    <img src="https://raw.githubusercontent.com/Gruver87/Gruver87/main/assets/card-absolute-trading-bot-final.png" alt="absolute-trading-bot-final — Protocol Freeze Measurement Archive" width="880" />
  </a>
</p>

# KuCoin spot bot

**English** · [Русский](README.ru.md)

[![ci](https://github.com/Gruver87/absolute-trading-bot-final/actions/workflows/ci.yml/badge.svg)](https://github.com/Gruver87/absolute-trading-bot-final/actions/workflows/ci.yml)

Paper spot by default. A KuCoin order is sent only if `.env` has exactly `SPOT_LIVE=1` and the process was started with `--live`. This is not a profit promise and not a forecast. The bot does not import the DUP chain. License: all rights reserved by the author; this is not MIT.

**Research branches (not main / not an unlock):** [`research/v2-holdout`](https://github.com/Gruver87/absolute-trading-bot-final/tree/research/v2-holdout) (A3 freeze, holdout NOT_READY until post-cut tape), [`research/trend-following`](https://github.com/Gruver87/absolute-trading-bot-final/tree/research/trend-following) (Donchian gate FAIL). Tag `v2-candidate-a3-freeze`.

**New here?** → [`docs/START_HERE.md`](docs/START_HERE.md) — what you can run without risk, and why buys are off.

A repeat without `--once` runs the loop every `SPOT_INTERVAL_SEC` (default 60 seconds).

## Decision

New buys are off. The MEASUREMENT v1 strategy is stopped on the current tape (no edge); `SPOT_ENTRIES=1` does not turn the process on. Current protocol status: [docs/PROTOCOL_STATUS.md](docs/PROTOCOL_STATUS.md). The loop sells only a coin that is already open.

Historical window numbers and the v1 run model are in [docs/MEASUREMENT.md](docs/MEASUREMENT.md) (do not rewrite them silently).

## Money

Quote amounts are stored as integers: `1 USDT = 1_000_000`. Float and boolean values are refused on this path. One coin price is stored in `1e-12` USDT; cash stays in millionths, so a 3.5% stop still exists on a cheap coin. Every threshold below is in bps, `100 bps = 1%`.

## Run

```powershell
python -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt
copy .env.example .env
.\.venv\Scripts\python -m spotbot --once --sleeves
```

| Command | What it does |
|---|---|
| `python -m spotbot --once` | One paper RSI cycle |
| `python -m spotbot --mode liquidity --once` | One liquidity cycle, separate book |
| `python -m spotbot --sleeves --once` | Three sleeves, each with its own book |
| `python -m spotbot.ops_main` | Observation page only |
| `python -m spotbot.replay_main --symbol BTCUSDT` | Replay the rule on candles, no orders |
| `python scripts/unseen_gate.py` | Readiness of the unseen tape (the gate); without `--run` it does not replay candles; writes a line to `data/gate_history.jsonl` |
| `python scripts/unseen_gate.py --run` | Two gate windows through `replay_main`; does not turn entries on; journals eight medians |
| `python scripts/kucoin_keyed_smoke.py` | Keys: public clock + `GET /accounts`; places no orders; refuses when `SPOT_LIVE=1` |
| `python scripts/bot_gate.py` | Honesty needles (PROTOCOL_STATUS / Agent Skills) — not an edge claim |
| `.\scripts\test_all.ps1` | `bot_gate` + pytest; does not turn entries on |
| `.\scripts\link_agent_skills.ps1` | Mirror of Cursor skills from `dup-agent-skills` |
| `python -m pytest tests/ -q` | Rule check. Project root is on the import path |

KuCoin keys are not in the source. The process does not load a Telegram token. Public candles work without keys.

## KuCoin: what the operator needs

- Live `.env` needs **three** secrets: `KUCOIN_API_KEY`, `KUCOIN_API_SECRET`, `KUCOIN_API_PASSPHRASE`, plus usually `KUCOIN_API_KEY_VERSION=2` (passphrase signing as in KuCoin API v2).
- In config and the book, pairs stay without a hyphen (`BTCUSDT`). On the wire the KuCoin client itself sends `BTC-USDT`.
- Live orders go through Spot HF (`/api/v1/hf/orders/sync`, fills through `/api/v1/hf/fills`). A KuCoin order id is hex, not digits only.
- Candles: `type=5min` and time in **seconds**; up to 1500 bars per request. Public candle weight is higher than the old MEXC path — on frequent `replay` / `unseen_gate --run`, do not spin the loop without a pause.
- HTTP 429 still stops the loop; wait for `Retry-After` (at least two minutes if the header cannot be parsed).

## Where to look

| File | Topic |
|---|---|
| [docs/PROTOCOL_STATUS.md](docs/PROTOCOL_STATUS.md) | Protocol status: v1 stop, v2 draft in Project Context |
| [docs/TRADING.md](docs/TRADING.md) | Sleeves, entries, exits, price check, daily limit, pair filters |
| [docs/BOOK.md](docs/BOOK.md) | Books, live order, exchange limit, observation page |
| [docs/MEASUREMENT.md](docs/MEASUREMENT.md) | Historical v1 windows and how a run is counted |
| [docs/REFUSALS.md](docs/REFUSALS.md) | What the process refuses before moving cash |
| [docs/AGENT_SKILLS.md](docs/AGENT_SKILLS.md) | Cursor skills (v1 stop / no silent retune) · `.\scripts\link_agent_skills.ps1` |

## Variables

Empty keys in `.env.example`.

| Variable | Default | Meaning |
|---|---|---|
| `KUCOIN_API_KEY`, `KUCOIN_API_SECRET`, `KUCOIN_API_PASSPHRASE` | empty | Needed only for live orders |
| `KUCOIN_API_KEY_VERSION` | 2 | KuCoin key version (1 or 2) |
| `SPOT_SYMBOLS` | BTC, ETH, SOL | Paper-cycle list without `--sleeves` |
| `SPOT_PAPER_CASH_USDT` | 1000 | Starting paper cash |
| `SPOT_INTERVAL_SEC` | 60 | Pause between cycles |
| `SPOT_LIVE` | 0 | Live orders only together with `--live` and the value `1` |
| `SPOT_ENTRIES` | 0 | Does not turn entries on. The sign does not hold across neighboring windows |
| `SPOT_KILL` | 0 | `1` or the file `data/STOP` — pause new buys; exits still run |
| `SPOT_TAKER_BPS` | 5 | Fallback fee when the pair has none of its own yet |
| `SPOT_DAILY_LOSS_BPS` | 500 | Daily loss limit, 5% |
| `SPOT_DRAWDOWN_BPS` | 1000 | Drawdown from peak cash, 10% |
| `SPOT_STOP_COOLDOWN_SEC` | 900 | Entry pause after a stop |
| `SPOT_STOP_LOCK_COUNT` | 3 | How many stops on one pair lock it |
| `SPOT_STOP_LOCK_SEC` | 14400 | How many seconds the pair stays locked |
| `SPOT_SPREAD_BPS` | 30 | A buy does not go through a spread wider than this |
| `SPOT_OPS_PORT` | 19280 | Observation page, localhost only |
