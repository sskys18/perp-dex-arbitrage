# perp-dex-arbitrage

A Python asyncio service that compares perpetual-market quotes across exchange adapters and emits arbitrage signals. It reports opportunities; it does not place or manage trades.

## Data flow

`main.py` creates adapters for Hyperliquid, Paradex, Backpack, Nado, Extended, Pacifica, and StandX. At startup it discovers symbols and requests fee rates, using adapter defaults when a fee request fails. It subscribes to market data for symbols found on at least two venues.

Each normalized quote updates the in-memory state engine. Quotes older than the configured two-second age limit are excluded. The arbitrage engine compares the best sell bid and buy ask across different venues using fee-adjusted scores. With the current defaults, a signal must meet both a 5 basis point edge and a $0.10 absolute edge, and the same symbol has a five-second cooldown.

Signals are printed and stored in SQLite. The database path defaults to `signals.db` and can be changed with `SIGNALS_DB_PATH`. If Telegram is configured, startup notifications are sent and signals at or above 15 basis points are sent to the configured chat.

Signals are not executable-profit guarantees. The service does not submit orders, manage inventory, hedge positions, or account for all execution and transfer costs. Treat the reported edge as an indicator for further review, not as an instruction to trade.

## Requirements and setup

The Dockerfile uses Python 3.12. The requirements include `exchange-adapters` from `sskys18/exchange-adapter`, which requires authorized GitHub access. Configure access through your normal secure Git setup before installing; do not put credentials in the requirements file or commit them.

```bash
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Optional Telegram settings are read from the environment or a local `.env` file:

| Variable | Purpose |
| --- | --- |
| `TELEGRAM_BOT_TOKEN` | Enables Telegram notifications. |
| `TELEGRAM_CHAT_ID` | Destination for startup and qualifying signal notifications. |
| `SIGNALS_DB_PATH` | SQLite database path. Defaults to `signals.db`. |

Keep Telegram credentials out of source control. To start the live monitor, run `python main.py` only when you intend to connect to the exchange APIs and WebSocket feeds.

## Offline and deployment notes

There is no offline replay mode in the current entry point. `python main.py` discovers live symbols, requests fee data, and subscribes to exchange feeds. `test_connectivity.py` also connects to exchange WebSocket endpoints. Do not run either as an offline demo.

The Dockerfile builds the same live service and requires access to the private adapter dependency. It accepts `GH_TOKEN` as a build argument and writes a Git URL rewrite containing that value in a build layer before removing the setting in a later step. Do not use a reusable token with this Dockerfile as written; never put credentials in a repository or public build log. The Terraform configuration provisions AWS resources, so it is separate from local signal analysis and should only be applied deliberately.
