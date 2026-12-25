# Black Friday Price Monitor

**[Manual operacional / Operations handbook](docs/OPERATIONS.md)** — contas, responsabilidades, processos, execução, validação e recuperação.

**English** · [Português (Brasil)](README.pt-BR.md)

![Python](https://img.shields.io/badge/Python-3.12-3776AB) ![SQLite](https://img.shields.io/badge/storage-SQLite-003B57) ![Schedule](https://img.shields.io/badge/schedule-paused-lightgrey) [![Monitor](https://github.com/luizcssantos1/blackfriday-price-monitor/actions/workflows/monitor.yml/badge.svg)](https://github.com/luizcssantos1/blackfriday-price-monitor/actions/workflows/monitor.yml)

Python automation for discovering and tracking candidate refrigerator offers, with SQLite history and Telegram notifications.

**Status:** all monitor jobs are paused (including manual dispatch). The workflow is retained for recovery, but its job is unconditionally skipped.

## Features
- Side-by-side refrigerators, explicit 220 V, total price up to BRL 5,000 before shipping.
- Allowed brands: Electrolux, Midea, LG, Samsung and Brastemp.
- Tavily candidate discovery with hourly/monthly quota protection and alternating searches.
- Direct monitoring only of authorized URLs listed in `urls.json`, with compatible JSON-LD and explicit in-stock availability.
- SQLite history, accepted/rejected candidate records, Telegram alerts and health report.

## Setup
Use Python 3.12. Install dependencies with `pip install -r requirements.txt`. Register authorized product URLs in `urls.json`. Set environment variables locally or Actions secrets: `TAVILY_API_KEY`, `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`. Never commit secrets. Confirm provider quotas before enabling discovery.

## Run locally
```sh
python -m unittest -v test_discovery test_telegram
python discovery.py
python monitor.py
```

## CI/CD and data
[Monitor de geladeiras](https://github.com/luizcssantos1/blackfriday-price-monitor/actions/workflows/monitor.yml) when re-enabled and manually dispatched, executes tests, discovers candidates, monitors registered URLs and sends a health report. Write permission is used to persist `prices.db`, `candidates.json` and `rejected.json`. No current coverage or passing-test count is claimed.

## Limitations
Candidates are not verified offers. Confirm product model, seller, condition, stock, voltage, shipping to Brasília and total installment price before purchase. Monthly quota and provider policies apply. Direct access requires authorization; do not bypass access controls.

## Roadmap
- [ ] Standalone CI tests without external requests
- [ ] Coverage reporting
- [ ] Improved product and installment validation
- [ ] Historical price dashboard

## License
No license file was found; reuse rights are not specified.
