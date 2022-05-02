This page details the behavior of all available language features. For a list of operating modes, run `dcim h`.

## Core ideas
- dcim is an improved rewrite and spiritual successor of GNU dc, itself based on a "**d**esk **c**alculator" program from around 1971.
- It implements a unique RPN calculator/stack machine/programming language using simple atomic commands. Applications range from a powerful interactive calculator to a math-focused scripting language.
- Most commands are only one character long, which results in compact but probably hard-to-understand scripts.
- The main working area is a (theoretically unlimited) **one-dimensional stack** of "objects". New objects are **pushed** to the top/end of the stack, commands **pop** as many as they need and push their results.
- All objects are either **numbers** or **strings**.
- Objects may also be stored in **registers** in some different ways.

## Notation conventions
- Argument type abbreviations: `A`: any type, `[B]`: string, `#C`: number, `#D.`: integer, `#E.1-10`: integer in range 1-10 (inclusive). All rounding to integers is "towards zero" (discarding the fractional part).
- `?r` means that command `?` takes a register name (next character) or uses the direct register selector.
- The part after `->` is the output which is pushed to the stack.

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

## String input
Strings are simply any characters surrounded by `[` and `]`. Nesting is possible, the string only ends at the matching `]`. There is no escaping mechanism; unmatched literal brackets and other problematic characters like line feeds can be generated with `a` (see below).

## Printing commands
- `p` is the most basic printing command. It prints the top-of-stack with a newline, without altering anything.
- `f` prints the entire main stack (top object first) without altering it. Useful as a diagnostic tool.
- `A n` pops one object and prints it without a newline.
- `[A] P` or `#A. P` pops one object. If it's a string, it gets printed without a newline. If it's a number, it's split into a sequence of bytes (most significant first) and printed as a UTF-8 string. Invalid UTF-8 sequences are checked for.
- `Fr` prints an entire register like `f`, including arrays.

## Arithmetic and string manipulation commands
- `#A #B + -> #Z` or `[A] [B] + -> [Z]` adds two numbers or concatenates two strings.
- `#A #B - -> #Z` or `[A] #B - -> [Z]` subtracts B from A or removes |B| characters from string A: from the back if B>0 or from the front if B<0.
- `#A #B * -> #Z` or `[A] #B * -> [Z]` multiplies two numbers or repeats string A |B| times, reversing it if B<0.
- `#A #B / -> #Z` or `[A] #B / -> [Z]` divides A by B or truncates string A to length |B|, removing from the back if B>0 or from the front if B<0.
- `#A. #B. % -> #Z.` computes the remainder of A/B, or A modulo B.
- `#A. #B. ~ -> #Y. #Z.` performs Euclidean division of A by B, returning the quotient Y and the remainder Z (always positive).
- `#A #B ^ -> #Z` raises A to the Bth power.
- `#A. #B. #C. | -> #Z.` computes A^B mod C efficiently and with higher limits.
- `#A v -> #Z` computes the positive square root of A.
- `#A #B V -> #Z` computes the principal Bth root of A.
- `#A g -> #Z` computes the natural logarithm of A.