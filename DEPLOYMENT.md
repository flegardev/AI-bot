# Deployment — AI Trading Bot

A Python **worker/CLI process** (not a web server). Runs a continuous loop in
`paper` mode by default; `backtest` is one-shot; `live` trades real money and
requires explicit opt-in. There is no HTTP port or health endpoint — deploy it
as a **background worker**, not a web service.

## Runtime
- Python **3.12 or 3.13**. The worker image uses `python:3.13-slim`.
- Direct dependencies are pinned in `requirements.txt`; the full transitive environment is pinned in `requirements.lock`.

| Command | Purpose |
|---------|---------|
| `python -m venv .venv && . .venv/bin/activate` | Create env |
| `pip install -r requirements.lock` | Reproducible install |
| `python -m pytest` | Run the unit and live-safety mock tests after installing pytest |
| `python main.py backtest` | One-shot backtest |
| `python main.py paper` | Paper simulation |

## Docker
```bash
docker build -t ai-bot .
# Paper mode (safe default), persist state to a volume:
docker run -d --name ai-bot \
  --env-file .env \
  -v ai-bot-state:/app/state \
  ai-bot
# Backtest (one-shot):
docker run --rm --env-file .env ai-bot backtest --broker binance --symbol BTC/USDT
```
The image defaults to paper mode with Binance market data and runs as the non-root user `appuser`. `pip` and
`setuptools` are removed after the locked dependencies install because package
installation is not a runtime responsibility. CI builds the exact image and scans
for fixed high/critical OS and Python findings before promotion.

## Recommended hosting (background worker)
| Priority | Platform | Notes |
|----------|----------|-------|
| **Primary** | **Railway** or **Render** *background/worker* service | No public port. Set env vars in the dashboard; attach a disk mounted at `/app/state`. Restart-on-failure. |
| Fallback | **Fly.io** (process group, no `[http_service]`) or a **VPS** | On a VPS run the Docker image with `--restart unless-stopped`, or a `systemd` unit. Mount a volume for `/app/state`. |

Do **not** deploy to Vercel/Netlify (no long-running process / no serverless fit).

## Environment variables (server-only) — see `.env.example`
| Variable | Default | Notes |
|----------|---------|-------|
| `TRADING_MODE` | `paper` | Keep paper mode enabled for research. |
| `BINANCE_API_KEY` / `BINANCE_API_SECRET` | empty | Only needed for live/testnet order placement. |
| `USE_TESTNET` | `true` | Keep true until validated. |
| `ENABLE_LIVE_TRADING` / `I_UNDERSTAND_REAL_MONEY_RISK` | `false` | Keep execution opt-ins disabled for paper or backtest. |
| `MAX_DAILY_LOSS_PCT` / `MAX_DRAWDOWN_PCT` / `MAX_OPEN_POSITIONS` | 0.03 / 0.10 / 1 | Kill switches (enforced; test-covered). |
| `INITIAL_BALANCE` | `10000` | Simulation balance for backtest and paper flows. |
| `STATE_DIR` | `state` (`/app/state` in Docker) | Persist paper state and `live_reconciliation.json` here. |

## Safety (verified by tests)
- Live trading is **disabled by default**. See the repository's [safety audit](AUDIT.md) and current research PR for outstanding execution validation.
- Live balance and open-order reconciliation failures stop execution; the configured simulation balance is never substituted.
- Binance spot entries use atomic OCO exit protection when the pinned adapter exposes it. The fallback path cancels partial exits and closes the new fill; incomplete compensation is durably marked for manual reconciliation and blocks restart.
- Daily-loss, drawdown, position-count, and session guards block invalid/over-limit trades.
- Never commit real API keys. Use platform secret stores / `--env-file`.

## ML model — not shipped, train before relying on it
No `ml/model.pkl` is committed (the file is git-ignored). The ML confidence
filter is off by default. Leave `USE_ML_FILTER=false` for rule-based research.

Two supported options:
```bash
# 1. Train a model from a backtest (saves ml/model.pkl on the pinned sklearn):
python main.py backtest --train-ml

# 2. Or run without the ML filter (rule-based signals only):
python main.py paper
```
`joblib` model files use Python pickle semantics and can execute code while
loading. Only use a locally trained or otherwise trusted, integrity-controlled
`ml/model.pkl`; never download and load an untrusted model. A version-incompatible
model may fail to load and disable the filter, but that error handling is not a
security sandbox.
