# Number Formats

All input styles can be mixed freely within one expression — each number literal is parsed on its own terms.

## Base-60 with radix — `1;30,25`

| Symbol | Role |
|---|---|
| `;` | radix ("decimal") point — separates whole places from fractions |
| `,` | separator between successive places |

`1;30,25` = 1 + 30/60 + 25/3600 = **1.50694…**

Fraction-only forms work: `;30` = **0.5**.

## Integer places only — `1,30,25`

Without `;`, commas separate whole places:
`1,30,25` = 1×60² + 30×60 + 25 = **5,625**

Typing `3600` gives back `1,0,0`.

## Angles & time — DMS / HMS

These all mean twelve and a half degrees (or hours):

| Style | Example |
|---|---|
| Degree signs | `12°30'0"` |
| Letters | `12d30m0s` · `3h25m10s` |

Minutes and seconds *are* base-60 fractions — that's why the notation cycler offers `°′″` and `h m s` output.

## Plain decimals — `1.5`

Accepted everywhere. Constraints:

- can't mix `.` with `,` or `;` inside one number
- only one `;` per number
- every place must be 0–59

## Output styles

Press the notation button in the rail to cycle (example value 85.4166…):

| Label | Style | Shows |
|---|---|---|
| `94` | decimal (default) | `85.4166666666667` |
| `1;34` | sexagesimal | `1,25;25` |
| `°′″` | degrees-min-sec | `85°25'0"` |
| `h m s` | hours-min-sec | `85h25m0s` |

Non-terminating base‑60 fractions display to **8 places**. Floating-point noise is suppressed: `1÷3×3` shows exactly **1**.
