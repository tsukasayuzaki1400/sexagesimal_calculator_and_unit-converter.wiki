# Calculator Guide

The main screen has a **display**, three **keypads**, an **equals button**, and a small **toggle rail**.

## The Display

| Element | What it does |
|---|---|
| **Cuneiform echo** | Live rendering of the number being typed in wedge glyphs. Long numbers auto-shrink (normal → compact → tiny) to fit. |
| **Expression line** | Exact text of your expression, e.g. `(3+4)^2`. Empty state hints: *"type or tap cuneiform digits"*. |
| **Result line** | Gold-colored result after pressing `=`. |
| **Copy button** | Copies the displayed result; flashes green ✓ (~1.2 s) on success. |

## Digit Pad — place-value tapping

The large grid holds **60 keys**: every base-60 digit from 1–59 plus a dashed zero key. Each key shows the cuneiform glyph and its decimal value.

**One tap enters one whole base-60 place**, left to right:

1. Tap `1` → ones place
2. Press `;` (radix point)
3. Tap `30` → sixtieths
4. Tap `25` → thirty-six-hundredths

Result: `1;30,25` = 1.50694…

You never type "three-zero" for thirty — you tap the single key labeled **30**, exactly how a scribe pressed one glyph cluster per place.

The **dashed zero key** inserts an *empty place* (`1,0,30`) — see [[Base 60 Primer]] for why Babylonians needed this invention.

## Operator Pad

| Key | Action |
|---|---|
| `C` | Clear everything (red) |
| `⌫` | Delete last character |
| `;` | Radix point — start fractions |
| `^` | Power |
| `( )` | Grouping |
| `÷ × − +` | Arithmetic |

## Scientific Pad — all 24 keys

| Key | What it does | Example |
|---|---|---|
| `( )` | Parentheses | `2×(3+4)` |
| `x!` | Factorial (0…170!) | `5!` → `120` |
| `π` / `e` | Constants | `2π` |
| `sin cos tan` | Trig — honors DEG/RAD | `sin(30)` = `0.5` in DEG |
| `asin acos atan` | Inverse trig | domain ±1 for asin/acos |
| `log` / `ln` / `exp` | Base‑10 log, natural log, e^x | `log(1000)` → `3` |
| `√` | Square root (≥0) | `√9` → `3` |
| `Ans` | Previous result | `Ans×2` |
| `abs` | Absolute value | `abs(−5)` → `5` |
| `x²` / `x³` | Square/cube with smart wrap | `3+4 x²` → `(3+4)^2` = `49` |
| `1/x` | Reciprocal wrap | `4 1/x` → `0.25`; empty uses Ans |
| `%` | Percent (÷100) | `50%` → `0.5`, `200+10%` → `200.1` |
| `nCr` / `nPr` | Combinations / permutations | `5 nCr 2` → `10` |
| `mod` | Remainder | `7 mod 3` → `1` |

**Smart wrapping:** `x²`, `x³`, `1/x`, `%` inspect your input — bare numbers get clean suffixes (`9^2`), compound expressions get parenthesized (`(3+4)^2`). With nothing entered they operate on **Ans**.

## Toggle Rail

| Button | Meaning |
|---|---|
| **DEG/RAD** | Angle mode for trig. Default DEG: `sin(90)=1`. RAD: `sin(pi/6)=0.5`. |
| **`94` ⇄ `1;34` ⇄ `°′″` ⇄ `h m s`** | Result notation cycler — see [[Number Formats]]. History re-renders too. |

Pressing **`=`** copies the result into the input line so you can continue calculating immediately. See also [[Keyboard Shortcuts]].