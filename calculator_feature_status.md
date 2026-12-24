# Calculator Feature Status

Current implementation checklist for the CLI calculator (`./calc "math"`).

**Status Legend:**
- **Implemented:** Working in the current codebase.
- **Started:** Partially implemented or contains known edge cases/limitations.
- **Missing:** Planned or recommended, not yet implemented.

---

## Input, Parsing & Output

| Feature | Status | Current State in Code |
| :--- | :--- | :--- |
| **CLI & stdin input** (`./calc "math"`) | **Implemented** | `main.c` reads `argv + 1` or falls back to `getCalc()` when no arguments are passed. |
| **Whitespace handling** | **Started** | `getCalc()` strips spaces, but `solve()` does not strip spaces inside quoted CLI arguments like `./calc "2 + 3"`. |
| **Multi-digit & decimal numbers** | **Implemented** | `combineDigits()` groups digits and `.` into single number tokens. |
| **Negative numbers** | **Started** | Handled at the start of an expression or after an operator (`2+-3`), but not after an opening delimiter (`(-5)`) or before a group (`-(2+3)`). |
| **Delimiter validation** (`()`, `[]`, `{}`) | **Implemented** | Stack-based validation in `areDelimitersValid()` catches unclosed and mismatched brackets. |
| **Nested & multiple delimiters** | **Started** | Nested brackets work, but `solve()` uses `if (openingDelimiters > 0)` instead of a loop, so multiple sibling groups like `(1+2)+(3+4)` are not all evaluated. |
| **Comma vs. decimal separator** | **Started** | `getCharType()` treats `,` as `NUMBER`, which conflicts with `parseAndEvalArgs()` expecting `,` to separate function arguments. |
| **Implicit multiplication** (`2(3+4)`, `2sin(30)`) | **Missing** | Not handled by the tokenizer or evaluator. |
| **Clean output formatting** | **Implemented** | `trimTrailingZeros()` strips unnecessary decimal zeros before printing. |

---

## Basic & Intermediate Arithmetic

| Feature | Status | Current State in Code |
| :--- | :--- | :--- |
| **Basic operators** (`+`, `-`, `*`, `/`) | **Implemented** | Handled in `applyBinaryOperator()`. |
| **Operator precedence** | **Implemented** | `getOperatorPrecedence()` orders unary ops, `^`, `* / %`, and `+ -`. |
| **Division-by-zero protection** | **Implemented** | Checked in `applyBinaryOperator()` before dividing. |
| **Exponentiation** (`^`) | **Started** | `power()` only loops `while (last > 0)`, so negative and fractional exponents (e.g., `2^-3`, `9^0.5`) do not compute properly. |
| **Modulo** (`%`) | **Started** | `mod()` uses `while (first > last)`, so `mod(6, 6)` returns `6` instead of `0`, and `last <= 0` can cause an infinite loop. |
| **Percentage calculations** | **Missing** | `%` is only wired to modulo, not percentage (`/ 100`). |

---

## Scientific Functions & Constants

| Feature | Status | Current State in Code |
| :--- | :--- | :--- |
| **Trig functions** (`sin`, `cos`, `tan`) | **Implemented** | Implemented via Taylor series in `computeTrig()` (`tan` lacks a `cos == 0` division-by-zero check). |
| **Degrees / Radians mode** | **Started** | `computeTrig()` supports both via `is_deg`, but `is_deg = true` is hardcoded in `evalUnaryOperation()`. |
| **Natural logarithm** (`ln`) | **Implemented** | Implemented via series expansion in `evalUnaryOperation()` with a `nb <= 0` domain check. |
| **Logarithm** (`log` / base-n) | **Started** | Recognized by `isUnaryOperation()`, but `evalUnaryOperation()` exits with `"Not yet added -> log"`. |
| **Square root & nth root** (`sqrt`, `root`) | **Missing** | Listed in `note.md`; not in parser or evaluator. |
| **Constants** (`pi`, `e`) | **Missing** | Marked as a `TODO` in `combineDigits()`. |
| **Scientific notation** (`1.5e3`, `2e-4`) | **Missing** | Listed in `note.md`; `e` is currently tokenized as `VARIABLE`. |
| **Extra math ops** (`abs`, `!`, `asin`/`acos`/`atan`) | **Missing** | Not yet defined. |

---

## Robustness, Variables & Testing

| Feature | Status | Current State in Code |
| :--- | :--- | :--- |
| **Variables & assignment** (`x = 5`) | **Started** | `getCharType()` classifies `=` as `OPERATION` and letters as `VARIABLE`, but no storage or evaluation logic exists. |
| **Syntax validation** | **Missing** | Malformed inputs (e.g., `2++3`, trailing operators like `5*`, or unknown characters returning type `99`) are not rejected before evaluation. |
| **Consistent error handling** | **Started** | `solve()` returns `NULL` on empty input or bad delimiters, but math/memory errors call `exit(EXIT_FAILURE)` directly. |
| **Unit test suite** | **Implemented** | `calc_test.c` tests core, parser, evaluator, math, and stack functions. |