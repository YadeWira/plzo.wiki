# FreePascal pitfalls

plzo shares the family's list (PJA's
[FreePascal pitfalls](https://github.com/YadeWira/PJA/wiki/FreePascal-pitfalls)
and the group template). The ones that mattered here:

- **`{$R+}` does not check pointer accesses.** The codecs work on `PByte`,
  so a bound check in the source is the only one there is: every decoder
  checks its input and output bounds itself, and the Pascal port is fuzzed
  and compared with the C library (`tests/pas_diff.pas`).
- **On 64 bits, FPC multiplies two `Cardinal`s in 64 bits.** LZO's hashes
  (`0x9f5f * ...`, `0x1824429d * ...`) must wrap at 32 bits: the product is
  computed as a `QWord` and cut with `LongWord()` before the shift
  (`pas/plzo1x.pas`, `pas/plzo999.pas`).
- **Global state and threads.** The 999 compressors keep per-call state;
  in C it is thread-local, in Pascal it lives in a record per call (`TCtx`), so the
  command's threads never share it.

New traps found in plzo go here, each with how it showed up and the fix.
