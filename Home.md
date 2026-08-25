# Babylonian Calculator

A **single-file calculator that thinks in base 60** — type numbers like the Babylonians, see every number drawn as real cuneiform wedge glyphs, use a full scientific calculator, and convert between 12 unit categories including live crypto, stock, and currency prices.

Runs anywhere: no install, no server, no dependencies — just open `SexagesimalCalculator.html` in any modern browser. Works fully offline for math; internet is only used to refresh exchange rates.

## Pages in this wiki

| Page | Contents |
|---|---|
| [[Calculator Guide]] | Display, digit pad, operator pad, all 24 scientific keys |
| [[Number Formats]] | Base‑60 input (`1;30,25`), DMS/HMS angles & time, output styles |
| [[Keyboard Shortcuts]] | Every key binding, calculator & converter |
| [[Unit Converter]] | All 12 categories: crypto, stocks, currency, length, data… |
| [[Advanced Usage]] | Operator precedence, implicit multiplication, precision model |
| [[Base 60 Primer]] | How the Babylonian system works — wedges, zero, your clock |
| [[Troubleshooting]] | Common issues and fixes |

## Feature highlights

- **Cuneiform echo** — live rendering of numbers in authentic Unicode cuneiform (auto-falls back to built-in vector glyphs if your device lacks the font)
- **Place-value digit pad** — 60 keys, one tap per base‑60 place, just like pressing clay
- **Scientific suite** — trig (DEG/RAD), logs, powers, factorial, percent, `mod`, `nCr`, `nPr`, `abs`, reciprocal, smart square/cube
- **Four result notations** — decimal → `1;34` → `°′″` → `h m s`
- **12-category converter** — including BTC/ETH/SOL prices, 25 US stocks, 42 world currencies
- **History panel**, dark/light theme, copy buttons, keyboard-driven UI

## Quick start

1. Download `SexagesimalCalculator.html` from the repo and double-click it.
2. Tap some digits, press `=`.
3. Press the **`94`** button in the side rail to cycle how results are displayed.
4. Open **Convert** to switch units.

## Repository layout

```
SexagesimalCalculator.html   ← the entire app (open this)
engine.js                    ← parser/evaluator/converter engine (source)
ui.js                        ← interface layer (source)
template.html                ← markup & styles (source)
build.js                     ← bundles the three sources into the deliverable
test.js · smoke.js           ← engine tests + headless UI checks
README.md                    ← same documentation, single-file edition
```

Rebuild the deliverable yourself: `node build.js`