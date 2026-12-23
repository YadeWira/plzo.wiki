# Building

Toolchain: FreePascal 3.2 (the command), gcc or clang (the library and the
plugins), Python 3 (the tests and the ZPAQL compiler). MinGW-w64 for the
Windows builds.

```sh
make                          # build/libplzo.a, libplzo.so, liblzo2.so.2
make cli                      # build/plzo (FreePascal and a C compiler); make test-cli
                              # NOLZ6=1 builds it without rr, NOCM=1 without r
make cli-win64                # build/plzo.exe (needs FPC's win64 units)
make 7z                       # build/plzo7z.so; make test-7z
make 7z-win                   # build/win64 and build/win32 plzo7z.dll
plugins/zpaqstd/build.sh      # build/zpaqstd/plzo.so (and the ZPAQL decoders)
plugins/zpaqstd/build.sh win  # plzo.dll, 64 and 32 bits
```

32-bit Linux: `make CFLAGS=-m32 NOASM=1` (the assembly decoders are x86-64 and AArch64 only; `NOASM=1` leaves it out anywhere).

## Tests

| test | what it covers |
|---|---|
| `build/plzo selftest`, `tests/selftest.c` | every method, round trip, digest of every byte (`555F67FB`) |
| `python3 tests/test_compat.py` | against the system `liblzo2` (loaded at run time): every compressor's bytes, every decoder's result |
| `tests/cmp_*.c` | one compressor family each against liblzo, over a corpus (`cmp_999.c`: LZO1X/1Y/1Z-999, all levels, with a dictionary) |
| `tests/fuzz_*.c` | the decoders against liblzo's on damaged streams |
| `tests/pas_diff.pas`, `pas_test1x.pas` | the Pascal port against the C library |
| `tests/test_lzop.sh`, `lzop_tool.c` | `.lzo` files against lzop 1.04 |
| `tests/cli.sh` | the command: the rules of doc/CLI.md, signals, exit codes (176 cases) |
| `tests/test_7z.sh` | the 7-Zip codec |
| `tests/test_sa.c` | the `-sa` transform round trip |
| `plugins/zpaqstd/build.sh check`, `test.sh`, `test_zpaql.py` | the zpaq-std plugin and its ZPAQL decoders |
| `tests/windows_plugins.ps1` | the plugins on a Windows machine |

The tests that compare with LZO need it installed (`liblzo2-2`, `lzop`); plzo
itself never links it.
