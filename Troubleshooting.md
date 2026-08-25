# Troubleshooting

| Symptom | Explanation & fix |
|---|---|
| **Converter shows stale prices** | Rates cache ~6 h. Tap the dashed **rate note** to force refresh; check connection. |
| **"offline — using last known"** | You're disconnected; app fell back to cached rates. Math keeps working. |
| **A stock never loads** | Fetched via public CORS relays which occasionally rate-limit. Wait a bit, tap the rate note to refetch — another route is tried automatically. |
| **Cuneiform shows as boxes** | Device lacks a cuneiform font. Nothing to do — the app detects this and draws built-in vector glyphs instead. |
| **Error text instead of result** | Usually a domain issue (`asin(2)`, `sqrt(−9)`, division by zero, `nPr` with k>n) or malformed input (two `;` in one number, mixing `.` with `,`). Fix the expression and retry. |
| **Huge numbers like `1.5e+21`** | Intentional scientific notation beyond 10¹⁵. |
| **Fresh start** | `Esc` or red `C` clears the expression; history clears via its **clear** link. |

## Data stored on your device

Only preferences/caches in `localStorage`; nothing leaves your device except rate queries:

| Key | Holds |
|---|---|
| `sexconv.theme` | light/dark preference |
| `sexconv.rates.v1` | fiat rates + timestamp |
| `sexconv.crypto.v1` | crypto prices + timestamp |
| `sexconv.stocks.v1` | stock prices + timestamps |
| `sexconv.stockroute.v1` | last working relay route |

## Network endpoints (Convert tab only)

| Purpose | Endpoint |
|---|---|
| Fiat rates | `open.er-api.com/v6/latest/USD` |
| Crypto | `api.coingecko.com/api/v3/simple/price` |
| Stocks | Yahoo Finance chart API via CORS relays (`allorigins.win`, `r.jina.ai`) |

## Rebuilding from source

```
node build.js        # bundles engine.js + ui.js + template.html
node test.js         # engine test suite
node smoke.js        # headless UI checks
```
