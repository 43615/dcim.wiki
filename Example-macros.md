The complexity is to ensure that no garbage is left in registers. Numbers are in base 10, use `{` and `}` if you're in a different base.
- Clear screen: `[clear]\` on most *nixes, `[cmd /c cls]\` on Windows
- Leave only the top element on the stack: `zRz1-C` or `SacLa`
- Reverse the entire stack: `zSa[laRla1-dsa1!=b]SblbxLaLb2C` (unsafe: `zsa[laRla1-dsa1!=b]sblbx`)
  - "Three-point turn" version, assuming regs a and b are empty: `zdSz[Sa]rX[LaSb]lzX[Lb]LzX`
  - *I know these are ridiculously long, there is no simple command for this since it's rarely useful.*
- Isolate 5th character of string: `5/_1/`
- Infinite loop with constant memory usage (CPU stress test): `[lax]salax`
- Sum the entire stack: `[+]z2-X`
- Average the entire stack: `zSa[+]la1-XLa/`
- Factorial (assuming positive integer): `d1-dSa[d1-]rX[*]LaX`
- Clear all registers: `0[d,Z[d,L1C]rX1+]65536X1C`
- Crude "benchmark" of CPU speed (lower=better): `[[timens]"]2Xr-P`
### Interesting ways of quitting (try to find your own!)
- `113ax` - value of `q`
- `69 420 2 7^|ax` - haha funny numbers
- `1.562tax` - x tan grows rapidly close to xπ2/=
- `zzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzzax` - top-of-stack increment
- `[Quit! ]19*1-gax` - 6 19*114=
- `[qxd]1~1~@8Xx` - chain reaction using `[x]`, needs a lot of memory (`@7` for lite version)