# Full reference manual

This page details the behavior of all available commands/features. For a list of operating modes, run `dcim -h`.

Look [here](wiki/Example-macros) for advanced examples.

## Introduction, core ideas and working principles
- dc:im (or dcim for compatibility) is an improved rewrite/successor of GNU dc, itself based on a "***d***esk ***c***alculator" program from around 1970-72 *(predating C!)*.
- It implements a unique RPN calculator/stack machine/programming language using simple atomic commands. Applications range from a powerful interactive calculator to an esoteric math-focused programming language.
- All commands are only one character long, which results in compact but probably hard-to-understand scripts.
- The main working area is a (theoretically unlimited) ***stack/LIFO queue*** of "objects". New objects are ***pushed*** to the top/end of the stack, commands ***pop*** as many as they need and push their results.
- All objects are either ***numbers*** or ***strings***.
- Objects may also be stored in ***registers*** in several different ways.
- Strings consisting of dc:im commands may be executed as ***macros***. Together with the conditional execution commands, this makes dc:im a Turing-complete language in which code *is* data.

## Technical details
- All "state" (stack/register contents and parameters) is permanent across one instance of dc:im.
- Numbers are stored in a binary floating-point format with variable precision, based on IEEE 754:
  - (signed mantissa 0.5≤|m|<1 with length [W](#environment-parameters)) * 2 ^ (exponent in range ±1'073'741'823)
  - *The normally implied 1 at the start of the mantissa is stored explicitly here, meaning that W=1 can only store powers of 2. For example, to achieve the same precision as IEEE 754 "double", W must be set to 54.*
- This corresponds to an allowed OoM range of ≈10^±323'228'496. Numbers that fall outside this range become 0 or ±∞ respectively. There is also a special "Not a number" value, generated when performing computations on ±∞. NaN and ±∞ may cause unhandled issues, commands that need integers implicitly convert them to 0.
- For accurate storage of integers, W can be considered the maximum length in binary. W=16 is `unsigned short`, W=32 is `unsigned int` and so on.
- Strings are stored in the UTF-8 format internally; manipulation commands index them by characters.
- Nested macro execution is accomplished without "real" recursion and is only limited by how many macro strings can be stored in (heap) memory. Tail calls of macros (`...x]`/`...=a]`) are optimized, looping macros have constant memory usage.
- All command parsing is done directly on the strings, which are stored in reverse to work in O(n) time. Because all programming is done via strings, such optimizations are significant.

## Notation conventions for command signatures
- Argument type abbreviations: `A`: any type, `[B]`: string, `'C`: number, `'D.`: integer, `'E.1..10`: integer in range 1-10 (inclusive).
- Commands always try to pop exactly as many objects of correct types as specified. If not enough objects are available, nothing is popped; if the types don't match or a semantic error occurs, the popped objects are wasted.
- Similar commands with identical signatures are documented together for brevity.
- Commands that expect integers always implicitly round numbers "towards zero" (discarding the fractional part).
- `█R` means that command `█` takes a register name (next character) or uses the [direct register selector](#registers).
- The part after `->` is the output which is pushed to the stack.

## Number input (standard)
"Pangram" example: `'_123.abcZYX@_987` (valid in base 36)
- Because `-` is the subtraction command, `_` is used as the negative sign (only in standard number i/o).
- Encountering a second `_` or fractional separator `.` starts a new number (`...` creates 3 zeros). Separating different numbers with spaces is still recommended for clarity.
- The input base can be changed with `i`, see [below](#environment-parameters).
- Exponential notation is available and uses `@` instead of the traditional `e`/`E` to work with all input bases unambiguously.
  - The exponent must be a decimal integer regardless of input base. It is always applied to the current input base (`1@20` in base 2 = `1048576` in base 10).
  - If no mantissa is given before `@`, 1 is implied.
- Digits above 9 (a-z or A-Z) would normally be processed as commands and impossible to input. To force letters to be part of a number, it needs to be prefixed with `'`. This will affect all encountered letters until the number ends (on whitespace or a non-letter command).
  - *This might seem inelegant since GNU dc just uses capital A-F for hexadecimal digits. However, escaping allows for bases up to 36 and allows A-F to be used as new commands (which they are).*
- "Empty" numbers like `.`, `_` and `'` default to 0.
- Digits that are too high for the current input base, such as `'a` when I=10, are not allowed.

## String input
Strings are sequences of Unicode characters. They can be input `[within square brackets]`. Nesting is possible, the string only ends at the matching `]`. There is no escaping mechanism; unmatched literal brackets and other problematic characters like line feeds can be generated with `a` (see [below](#macros-and-string-conversion)).

## Any-base input and output
- Numbers can* be input and output in [bases over 36](#environment-parameters) using a special format.
- Any-base numbers consist of parentheses containing individual digit values (decimal integers) separated by spaces, with one optional negative sign anywhere and one optional fractional separator `.` between two digits, as well as an optional exponential part.
- "Pangram" example: `(-123 456.789@-4321)` (valid in base 790 and higher)
- As this format doesn't interfere with command processing, both `-` and `_` may be used as negative signs. Output uses `-`.
- Like with normal number input, the exponent must be a decimal integer and is always applied to the current input base.
- Digits too high for the input base are not allowed and break the entire number.
- "Empty" digits (like two spaces in a row) are implicitly converted to 0.
- *\*Due to a limitation of the current base conversion algorithm, any-base output is limited in the amount of digits that can be printed and may create inaccurate digits at the end of fractional values. It is only guaranteed to be correct for integers of non-extreme size.*

## Printing
For disambiguation, all niladic printing commands (intended for interactive/diagnostic use) print brackets around strings. As `n` and `P` are intended for script output, they print strings "raw".

Printing of numbers is always controlled by the [parameters K and O](#environment-parameters). Negative numbers are printed using `_` to match the input syntax.
- `p` is the most basic ***p***rinting command. It prints the top-of-stack with a newline, without altering anything.
- `f` prints the entire (***f***ull) main stack (top object first) without altering it. Useful as a learning/diagnostic tool.
- `A n` pops one object and prints it with ***n***o newline.
- `A P` ***p***ops one object and ***p***rints it with a newline.
- `FR` prints the entire (***f***ull) register R, including arrays.

## Arithmetic
- `'A 'B + -> 'Z` adds two numbers.
- `'A 'B - -> 'Z` subtracts B from A.
- `'A 'B * -> 'Z` multiplies two numbers.
- `'A 'B / -> 'Z` divides A by B.
- `'A. 'B. % -> 'Z.` computes A modulo B.
- `'A. 'B. ~ -> 'Y. 'Z.0..` performs Euclidean division of A by B, pushing the floor quotient Y and the remainder Z (always positive).
- `'A 'B ^ -> 'Z` raises A to the Bth power.
- `'A. 'B. 'C. | -> 'Z.0..` computes A^B mod C efficiently and with higher limits.
- `'A v -> 'Z` computes the positive square root (***√***) of A.
- `'A 'B V -> 'Z` computes the principal Bth root (***√***) of A. Equivalent to A^(1/B).
- `'A g -> 'Z` computes the natural lo***g***arithm of A.
- `'A 'B G -> 'Z` computes the Bth lo***g***arithm of A. Exactly equivalent to ln(A)/ln(B).
- `'A ° -> 'Z` converts a degree value to radians. Equivalent to `[°]"*`.
- `'A uytUYT -> 'Z`: trigonometric functions: sine, cosine, tangent, arc-sine, arc-cosine, arc-tangent. Angles in radians.
  - *Mnemonic/reason for placement: On QWERTY, this is one of two three-key runs not used by GNU dc. T matches "tangent", sin and cos are next to it to create the traditional three-key layout found on many calculators (albeit reversed).*
- `'A.1.. N -> 'Z.` generates a ra***n***dom integer 0≤Z<A. Mersenne twister with high-entropy seeds, can't vouch for cryptographic security.
- `[A] " -> 'Z` gets the constant or conversion factor with name A if it exists [(list+explanation)](./List-of-constants-and-unit-conversion-factors).

## String manipulation
These are "overloaded" versions of arithmetic commands with the same adicity, but different types.
- `[A] [B] + -> [Z]` concatenates two strings.
- `[A] 'B. - -> [Z]` removes |B| characters from string A: from the back if B>0 or from the front if B<0.
- `[A] 'B. * -> [Z]` repeats string A |B| times, reversing it if B<0.
- `[A] 'B. / -> [Z]` truncates string A to length |B|, removing characters from the back if B>0 or from the front if B<0.
- `[A] 'B.0.. % -> [Z]` isolates the Bth character of A (starting at 0).
- `[A] 'B.0.. ~ -> [Y] [Z]` splits string A at the Bth character, pushing the left side Y (B characters long) and the right side Z.
- `[A] [B] ^ -> 'Z.-1..` searches A for the first occurence of B, pushing the index of the first character (-1 if not found).
  - *Empty B always returns 0.*
- `[A] [B] [C] | -> [Z]` searches A for occurences of B, replacing them with C.
  - *Empty B results in C being inserted between all characters (`[abc][][-]|` -> `[-a-b-c-]`).*
- `[A] g -> 'Z.0..` pushes the length of string A.
- `'A " -> [Z]` converts number A to its string representation as if it was printed.

## Stack manipulation
- `c` ***c***lears the entire stack.
- `'A.0.. C` ***c***lears the top A objects from the stack.
- `d` ***d***uplicates the top-of-stack.
- `'A.0.. D` ***d***uplicates the top A objects of the stack.
- `r` swaps (***r***everses) the top 2 objects of the stack.
- `'A. R` ***r***otates the top |A| objects of the stack: upwards if A>0, downwards if A<0.
- `z -> 'Z.0..` pushes the depth of the main stack (amount of objects).

## Environment parameters
These control how numbers are handled. The lowercase commands (`kiow`) alter them, the uppercase commands (`KIOW`) push them to the stack.
- `'A.-1.. k`: Output precision (originally "s***k***ale"), amount of digits after the period. If set to -1, as many digits are printed as is necessary to reconstruct the number exactly. Default = -1.
- `'A.2.. io`: ***I***nput and ***o***utput bases. Default = 10. Values over 36 force a special ["any-base" format](#any-base-input-and-output).
- `'A.1..4294967295 w`: ***W***orking precision, mantissa size in bits of all newly created numbers. Default = 256.
- `KIOW -> 'Z.` pushes the corresponding parameter to the stack.
- There is also a "parameter stack" which allows to temporarily use a default parameter context and then return to the previous one. All relevant operations always use the last/top entry of the stack. To avoid accidentally changing the precision of existing numbers, working precision is not stored on this stack and can only be altered with `w`.
- `{` creates a new parameter context with defaults `_1k 10i 10o`.
- `}` returns to the previous context or resets the parameters if no previous context exists.
- Thus, numbers in curly brackets are always interpreted as base-10.

## Registers
- 65536 registers are available for usage. A limited size ensures efficient access via an array. This specific value was chosen to enable any character from Unicode's Basic Multilingual Plane to be used as a register name.
- Registers are themselves stacks, but the objects stored on them are more complex: Each "register object" also contains an unlimited array of normal objects. See the [memory model diagram](#memory-model-diagram).
- Register manipulation commands need a register number. They either take the next character of the input and convert it to its numerical Unicode value or read from the "direct register selector" (DRS) if it's enabled.
  - *For example, `sa` and `97,s` are equivalent assuming [I=10](#environment-parameters).*
- The DRS becomes disabled after one use by any register manipulation command (even on semantic errors).
  - *This single-use behavior was chosen to introduce only one new command.*
- `'A.0..65535 ,` writes to the DRS and enables it.
- `A sR` ***s***aves an object to register R, overwriting the top object if one already exists.
- `A SR` pushes an object to register R.
- `lR -> Z` ***l***oads the top object of register R without removing it.
- `LR -> Z` pops an object from register R.
- `A 'B.0.. :R` saves an object to the top-of-register's array at index B.
- `'A.0.. ;R -> Z` loads an object from the top-of-register's array at index A.
- Because entire arrays can't be loaded onto the main stack, they are normally ignored (`l`) or wasted (`L`). To enable moving and copying of arrays, a buffer for one register object is available.
  - `j` and `J` are like `l` and `L`, but load to the buffer (overwriting its previous content) instead of the main stack.
  - `h` and `H` are like `s` and `S`, but read from the buffer (preserving it).
  - *Mnemonics: J looks like a flipped L, H is next to it on QWERTY.*
- `ZR -> 'Z.0..` pushes the depth of register R.

## Macros and string conversion
- `A x` assumes A is a string and e***x***ecutes it as a series of dc:im commands. If A is a number, it's pushed back to the stack (no-op).
- `[A] 'B.0.. X` e***x***ecutes A B times.
  - *`X` is almost equivalent to `*x`, but is affected by `Q` and ensures the strings are separated (`[5]3*x` creates 555, `[5]3X` creates three 5s).*
- `!` inverts the next comparison operator. Double negation is allowed.
  - *Negation status only persists within the current line of input in `-i` and the current expression/script in `-e`/`-f`.*
- `'A 'B =<>R`: Comparison operators, compare two numbers and execute the top-of-register (like `lRx`) if the comparison is true. Including `!`, the valid operators are `= < > != !< !>`. A and B are swapped relative to the traditional direction of the operators (B is on the "left side", `1 2>R` would execute R).
  - *Comparison of strings is possible with `a`/`A` (below).*
- `q` ***q***uits dc:im immediately. If the [DRS](#registers) is set, its value is returned as the exit code.
- `'A.0.. Q` ***q***uits A levels of nested/repeated macro execution ("breaks" A levels). It will never exit dc:im prematurely.
- `?` prompts for one line of input and executes it. Enables scripts to request user input.
- `'A.0..1114111 a -> [Z]` or `[A] a -> 'Z.0..1114111` converts number A to a string containing the character with that number or converts the first character of string A to its numerical value.
- `'A. A -> [Z]` or `[A] A -> 'Z.0..` splits number A into a sequence of bytes (most significant first) and converts it to a UTF-8 string or converts string A back to its numerical representation. Invalid UTF-8 sequences are checked for.
  - *`[example]A` -> 65 78 61 6d 70 6c 65 = 28561332491021413*

## Special
- `[A] &` executes the file with name A as a macro script if it's accessible (like file mode).
  - *Enables easy usage of scripts from within interactive mode.*
- `[A] $ -> [Z]` pushes the environment variable with name A if it exists.
- `[A] \` executes A as one or more OS commands (arguments separated by ` `, commands separated by `;`). The command(s) may also be of the form `var=val`, which sets an environment variable (scope: this dc:im instance and child processes created via `\`).
  - *The syntax is very basic, this is not supposed to be a shell.*
  - *Keep in mind that in Windows, many commands are not binaries and must be called via cmd. For example, `[cmd /c cls]\` must be used to clear the screen.*
- `#` marks the beginning of a comment. If a macro string contains it, everything after it is ignored. In file mode, all comments are removed (until the end of the line) before executing the script.
- Any other characters except for whitespace and NUL cause an "invalid command" message when being interpreted as commands.

## Memory model diagram
Note: "theoretically unlimited" only means that no limit is hard-coded by me. The ultimate limit is your available system memory, but you may encounter smaller ones depending on your system architecture and OS.
```
Basic object "Obj":
┌────────┐
│ String │
├────────┤
│ Number │
├────────┤
│  Type  │
└────────┘
Boolean "Type" (true iff string) solely determines how an object is treated. The thereby "deactivated" field is never used.

Main stack:
┌─────┬─────┬─────┬────
│ Obj │ Obj │ Obj │ ... theoretically unlimited
└─────┴─────┴─────┴────

Register object "RegObj":
┌─────┐
│ Obj │ principal object (accessed by s/l)
├─────┴─┬───────┬───────┬────
│ Obj 0 │ Obj 1 │ Obj 2 │ ... array of objects (accessed by :/;), theoretically unlimited
└───────┴───────┴───────┴────
Each RegObj contains one principal Obj and an optional indexed array of Objs.
Arrays are continuous (all indices in the initialized range are always valid to read from).
Writing to or reading from an uninitialized array element initializes all previously nonexistent Objs with the number 0 (using current W).
Manual freeing isn't possible, arrays can only grow.

Register:
┌────────┬────────┬────────┬────
│ RegObj │ RegObj │ RegObj │ ... accessed by S/L, theoretically unlimited
└────────┴────────┴────────┴────
S and L create and destroy entire RegObjs.

RegObj buffer:
┌────────┐
│ RegObj │ initialized with number 0 (W=256) and empty array
└────────┘
With just the usual dc commands, easy handling of entire arrays is impossible since l ignores arrays and L wastes them.
To solve this, a buffer for one RegObj is available. It can be written to with j/J and read from with h/H.

Array of all registers:
┌────────────┬────────────┬────────────┬─────┬────────────────┐
│ Register 0 │ Register 1 │ Register 2 │ ... │ Register 65535 │
└────────────┴────────────┴────────────┴─────┴────────────────┘

Parameter stack:
┌────┬────┬────┬────
│ K0 │ K1 │ K2 │
│ I0 │ I1 │ I2 │ ...
│ O0 │ O1 │ O2 │
└────┴────┴────┴────
All relevant commands (kioKIOpfnPF" and number input) always use the last/top entry. New entries are created by { with the values (-1,10,10).
} destroys the top entry, creating a new one if the stack becomes empty.
```

## Command overview/cheat sheet
Black commands are present in GNU dc, blue commands are new and red commands are altered (incompatible).
Excuse the jank, this was made quickly using [this](http://www.keyboard-layout-editor.com/) tool.
![dcim](https://user-images.githubusercontent.com/53740368/186794261-67d75254-8994-4178-9199-c9a560432038.png)