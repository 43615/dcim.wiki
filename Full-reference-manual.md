This page details the behavior and valid arguments of all available language features. For a list of operating modes, run `dcim h`.

Argument type abbreviations: `[A]`: string A, `B`: number B, `#C`: rounded number C, `#D1-10`: rounded number D in range 1-10 (inclusive).

All rounding is towards zero (discarding the fractional part).

## Number input
All-features example: `'_123.abcZYX@_987`
- Because `-` is the subtraction operator, `_` is used as the negative sign.
- Encountering a second `_` or fractional separator `.` starts a new number. Separating different numbers with spaces is still recommended for clarity.
- Exponential notation uses `@` instead of the traditional `e`/`E` to work with all input bases unambiguously.
  - The exponent must be a decimal integer regardless of input base.
- The input base can be changed with `i`, see below.
- To input digits above 9 (a-z or A-Z), the number needs to be prefixed with `'`. All subsequent letters will then also be processed as part of the number until the number is finished (such as on whitespace).
- "Empty" numbers like `.`, `_`, `_.` and `'` default to 0.
- Digits that are too high for the current input base, such as `'a` when input base is 10, are not allowed.