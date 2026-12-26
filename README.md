# Crypto Signal Bot

Real-time cryptocurrency BUY / SELL / HOLD signals from Yahoo Finance price history and LiveCoinWatch live data, with automatic take-profit / stop-loss levels and interactive Plotly candlestick charts.

**▶ Try it:** https://nexoraailabs.netlify.app/demos/crypto-signal-bot/

Built by [Shahab Ullah Khattak](https://github.com/shahabk10) · [Nexora AI](https://nexoraailabs.netlify.app/)

## Features

- RSI-14 + SMA-20 signal logic (BUY / SELL / HOLD)
- Auto take-profit & stop-loss from volatility
- Candlestick chart with volume and RSI panels (Plotly)
- Multiple timeframes: daily, 4H, 1H, 15m; 30+ coins
- Live price, market cap and volume via LiveCoinWatch

## Tech stack

- Python 3.10+
- Streamlit (web UI)
- See `requirements.txt` for the full dependency list

## Run locally

```bash
git clone https://github.com/shahabk10/Crypto-Signal-Bot.git
cd Crypto-Signal-Bot
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run crypto_signal_bot.py
```

## Project structure

```
Crypto-Signal-Bot/
├── crypto_signal_bot.py
├── requirements.txt
├── src/
│   └── __init__.py
├── tests/
│   └── test_smoke.py
├── .gitignore
└── README.md
```

## Tests

```bash
pip install pytest
pytest -q
```

> **Disclaimer:** Educational project only — not financial advice. Signals are a simple technical indicator rule; always do your own research before trading.

> **Configuration:** Set your own LiveCoinWatch API key via the `LCW_API_KEY` environment variable / Streamlit secrets before deploying; never commit real keys.

## Author

Shahab Ullah Khattak — AI Engineer, Islamabad, Pakistan · [GitHub](https://github.com/shahabk10) · [Nexora AI](https://nexoraailabs.netlify.app/)
