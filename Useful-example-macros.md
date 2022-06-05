The complexity is to ensure that no garbage is left in registers. Numbers are in base 10, use `{` and `}` if you're in a different base.
- Clear screen: `[clear]\` on most *nixes, `[cls]\` on Windows
- Leave only the top element on the stack: `zRz1-C` or `SacLa`
- Reverse the entire stack: `zSa[laRla1-dsa1!=b]SblbxLaLb2C` (unsafe: `zsa[laRla1-dsa1!=b]sblbx`)
  - "Three-point turn" version, assuming regs a and b are empty: `[Sa]z1-X[LaSb]ZaX[Lb]ZbX`
- Isolate 5th character of string: `5/_1/`
- Infinite loop with constant memory usage (CPU stress test): `[lax]salax`
- Sum the entire stack: `[+]z2-X`
- Clear all registers: `0[d,Z[d,L1C]rX1+]65536X`
- Crude "benchmark" of CPU speed: `[[timens]"]2Xr-P`