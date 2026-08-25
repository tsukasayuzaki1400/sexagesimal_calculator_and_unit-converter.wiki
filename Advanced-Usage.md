# Advanced Usage

## Operator precedence (loosest → tightest)

1. `+ −` addition, subtraction
2. `× ÷ mod` — plus **implicit multiplication**
3. `nCr nPr` combinations & permutations
4. `^` powers (**right-associative**: `2^3^2` = 2^(3²) = 512) with unary minus (`−2^2` = −4)
5. Postfix `!` factorial and `%` percent
6. Numbers, constants, parentheses, functions

Example: combinatorics bind tighter than multiplication, so `5 nCr 2 × 10` = `(5 nCr 2) × 10`. Postfix binds tightest: `50%+1` = `(50%)+1`.

## Implicit multiplication

Adjacent values multiply automatically:
- `2pi` → 2π
- `(1;30)(2)` → 3
- `3(4+5)` → 27

## Word operators & validation

| Operator | Rules |
|---|---|
| `nCr` | non-negative integers; `k > n` yields 0; overflow-safe iterative product |
| `nPr` | errors if `k > n` |
| `!` | capped at 170! (doubles overflow beyond that) |
| `mod` | JavaScript remainder semantics: `-7 mod 3` → `-1` |

## Functions

`sin cos tan asin acos atan sqrt log ln exp abs`

Aliases: `arcsin arccos arctan root`. Domain violations (`asin(2)`, `sqrt(−9)`) raise a visible error instead of NaN.

Constants: `pi`, `e`, plus `Ans` (last result).

## Precision model

- IEEE-754 doubles internally
- Display noise suppressed: decimals to `toPrecision(15)`, sexagesimal to 8 places, converter to 10 significant figures
- Automatic scientific notation: calculator ≥10¹⁵ or <10⁻⁶; money ≥10²¹ or <10⁻³⁰
