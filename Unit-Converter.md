# Unit Converter

Switch tabs at the top: **Calculator** ⇄ **Convert**. The tab opens on **Crypto** (BTC → USD).

## Layout

```
[ Crypto ] [ Stocks ] [ Currency ] [ Length ] [ Weight ] …   ← category pills
┌──────────────────────────────────────────────┐
│  AMOUNT (sexagesimal)              = decimal │
│  [ ; ]  [ ⌫ ]  [ C ]                          │
├──────────────────────────────────────────────┤
│  [ unit ▾ ]   ⇄   [ unit ▾ ]                  │
├──────────────────────────────────────────────┤
│  rate note (click to force refresh)           │
│  RESULT ───────────────────────── [copy]      │
│  𒁹𒌋 cuneiform result                         │
└──────────────────────────────────────────────┘
```

- **Amount field** — dial with the digit pad (max 15 chars); decimal equivalent shown beneath
- **Unit dropdowns** — alphabetically sorted; **⇄** swaps them instantly
- **Rate note** — reports price-data age; tap it to refresh all rates
- **Results** — plain text (with copy) plus cuneiform rendering (4 fractional places)

Entering `2`, then `;`, then `30` gives amount `2;30` = 2.5 — fractions of any unit are natural.

## Crypto (10 coins)

BTC Bitcoin · ETH Ethereum · USDT Tether · BNB BNB · SOL Solana · XRP XRP · ADA Cardano · DOGE Dogecoin · TRX TRON · DOT Polkadot

Prices from the CoinGecko API in USD; cross-conversion both ways works (BTC→EUR, JPY→SOL).

## Stocks (25 tickers)

AAPL Apple · MSFT Microsoft · NVDA NVIDIA · GOOGL Alphabet · AMZN Amazon · META Meta · AVGO Broadcom · TSLA Tesla · BRK‑B Berkshire · JPM JPMorgan · V Visa · LLY Eli Lilly · WMT Walmart · MA Mastercard · XOM Exxon Mobil · UNH UnitedHealth · JNJ Johnson & Johnson · PG P&G · ORCL Oracle · HD Home Depot · COST Costco · NFLX Netflix · ABBV AbbVie · BAC Bank of America · KO Coca-Cola

Prices fetch **on demand** per ticker ("Loading the price of TSLA…"), through three relay routes with an 8 s timeout each and one silent retry. All 25 always appear in the dropdown.

## Currency (42 fiat)

USD EUR GBP JPY CHF CNY CAD AUD NZD INR SGD HKD KRW THB IDR MYR PHP VND PKR AED SAR EGP ZAR NGN KES BRL MXN ARS CLP COP SEK NOK DKK PLN CZK HUF RON TRY RUB UAH ILS **IRR** **IQD**

Rates quoted per 1 USD (open.er-api.com), cached ~6 hours, retry after failure after 10 minutes, offline falls back to last known data.

## Physical units

| Category | Units |
|---|---|
| **Length** | mm · cm · m · km · in · ft · yd · mi |
| **Weight** | mg · g · kg · t · oz · lb · st |
| **Volume** | ml · l · tsp (5 ml) · tbsp (15 ml) · cup (250 ml) · fl oz · gal (US) |
| **Temperature** | °C ⇄ °F ⇄ K (below absolute zero refused) |
| **Time** | s · min · h · day · wk |
| **Speed** | m/s · km/h · mph · knots · ft/s |
| **Area** | mm² · cm² · m² · ares · ha · km² · in² · ft² · yd² · acres · mi² |
| **Energy** | J · kJ · cal · kcal · Wh · kWh · BTU |

## Data Storage — full ladder to Quettabyte

**Decimal SI** — ×1000 steps:
bit · B · KB · MB · GB · TB · PB · EB · ZB · YB · RB · **QB**
ending at **QB, quettabyte (10³⁰ bytes)** — newest SI prefix (2022). One QB ≈ a trillion terabytes.

**Binary IEC** — ×1024 exact power-of-two steps:
KiB · MiB · GiB · TiB · PiB · EiB · ZiB · YiB · RiB · **QiB**
ending at **QiB, quebibyte (2¹⁰⁰ bytes)** — binary conversions are bit-exact.
