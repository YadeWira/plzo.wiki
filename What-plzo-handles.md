# What plzo handles

Measured against liblzo 2.10 and lzop 1.04 (Debian's builds) on x86-64,
2026-11-27 to 2026-12-03. The corpus: 438 files of up to 200 KB from all 11
categories of a 93 GB collection of real files, plus 1500 more at 256 KB and
60 whole files of up to 3 MB for LZO1X-999.

## Modeled: byte-identical with LZO 2.10

| part | exact since (commit date; no release yet) |
|---|---|
| decoders of all 9 formats (`*_decompress` and `*_decompress_safe`; C and Pascal, LZO1X also in x86-64 and AArch64 assembly): same return code and same bytes, damaged and truncated streams included (10^5 to 10^6 fuzz cases each) | 2026-11-27 |
| `lzo1x_1`, `lzo1x_1_11`, `lzo1x_1_12`, `lzo1x_1_15`, `lzo1y_1` | 2026-11-27 |
| `lzo1`, `lzo1a`, `lzo1f_1`, `lzo1f_999` | 2026-11-27 |
| `lzo1_99`, `lzo1a_99` | 2026-12-03 |
| `lzo1b`/`lzo1c` levels 1-5 and 7, `lzo1b_999`, `lzo1c_999`, `lzo2a_999` | 2026-11-27 |
| `lzo1b`/`lzo1c` levels 6, 8, 9 and 99 | 2026-12-03 |
| `lzo1x_optimize` | 2026-11-27 |
| `lzo1y_optimize` | 2026-12-03 |
| `lzo1x_999`, `lzo1y_999`, `lzo1z_999`, levels 1-4 | 2026-11-27 (1Z: 2026-11-28) |
| `lzo1x_999`, `lzo1y_999`, `lzo1z_999`, levels 5-9 (`lzo1x_999_compress` is level 8), with and without a preset dictionary | 2026-12-02 |
| lzop `.lzo`: every file lzop writes is read; `plzo a` writes lzop's file byte for byte at `-1` to `-9`, with `--crc32` and filters | 2026-11-27 (`-7`..`-9`: 2026-12-02) |
| the LZO 2.10 C API: every function, with the same names, types and values; `liblzo2.so.2` as a drop-in | 2026-11-27 |

Since 2026-12-03 that is every compressor of LZO 2.10: none writes
other bytes than the library.

## Recompressed

| input | commands |
|---|---|
| lzop files (`.lzo`, `.tzo`) | `pc`, `rr`, `r`; zpaq-std's `-sa` (codec `lzop0`, which also takes lzop-compressed initramfs) |

LZO inside other containers (squashfs and other file systems, kernels in
other wrappers, loose streams) is not taken yet.

## Every case is checked

- Differential tests (`tests/test_compat.py`, `tests/cmp_*.c`) load the
  system `liblzo2` at run time and compare every byte with plzo's.
- The decoders were fuzzed against liblzo's: same return code, same output.
- The Pascal port is compared with the C library (`tests/pas_diff.pas`).
- For the dictionary compressors the work memory the caller passes was
  also read back after each call: it holds the dictionary, so it shows
  which position went to which slot (`tests/wrkdump.c`).
- The selftest's digest (`555F67FB`) is the same on every platform CI runs.
- In zpaq-std's `-sa`, a block is undone only when plzo recompresses it to
  exactly the same bytes; everything else is kept verbatim
  ([FORMAT-SA.md](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-SA.md)).
