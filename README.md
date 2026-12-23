# BTC Signal 15

A mobile-friendly static website for multi-timeframe BTC analysis with automatic Kalshi 15-minute market discovery and quote retrieval.

## Deploy to Render using GitHub

1. Create a new GitHub repository named `btc-signal-15`.
2. Upload **all files in this folder** to the repository root (not the ZIP file itself).
3. In Render, choose **New + → Static Site**.
4. Connect the `btc-signal-15` GitHub repository.
5. Use these settings:
   - **Branch:** `main` (or the branch you uploaded)
   - **Build Command:** leave blank
   - **Publish Directory:** `.`
6. Click **Create Static Site**. Render will provide a public `onrender.com` URL.

The included `render.yaml` describes the same static-site configuration if you use Render Blueprints.

## Current capabilities and limitations

- Fetches public BTC/USDT one-minute candles from Binance and refreshes about every 30 seconds.
- Calculates trend readings for 1, 5, 15 and 24 hours.
- Automatically discovers open Kalshi KXBTC15M markets, selects the nearest-closing market, reads its settlement target and close time, and refreshes its order book to derive YES/NO asks. No Kalshi login or API key is required for public market data.
- Calculates a model-based above/below estimate, model edge, and a 20% contract-price take-profit level.
- Does not connect to a Kalshi account or place trades. Kalshi public market data is polled by the browser; order-book data can be delayed and displayed quotes are estimates of the current best ask, not guaranteed fills.
- Probabilities are experimental, simplified estimates and are not calibrated or backtested. Do not treat them as reliable forecasts or trade signals.

## Android

After deployment, open the Render URL in Chrome. Use Chrome's menu → **Add to Home screen** (or **Install app**, if offered) to create an app-like shortcut.


## Automatic Kalshi data

The page uses Kalshi public REST endpoints for the `KXBTC15M` series and selected market order book. Kalshi documents unauthenticated market and order-book access. If the browser blocks cross-origin requests or Kalshi changes its API, the app will show a feed error; a small Render backend proxy can be added if needed.
