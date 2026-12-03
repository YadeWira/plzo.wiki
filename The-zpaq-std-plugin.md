# The zpaq-std plugin

`plzo.so` / `plzo.dll`, built by `plugins/zpaqstd/build.sh` (`build.sh win`
for the Windows DLLs), goes in the `codecs` folder next to zpaq-std
(2.19.0 or later). Both codecs are **experimental**.

| codec | kind | files | use |
|---|---|---|---|
| `lzo1x` | `-ma` (`-mae`, `-mat`) | any | `-mae:plzo:lzo1x:5`: each block one LZO1X stream, levels as lzop's (1 LZO1X-1(15), 2-6 LZO1X-1, 7-9 LZO1X-999 + optimize) |
| `lzop0` | `-sa` (`-sae`, `-sat`) | lzop files (`.lzo`, `.tzo`, initramfs) | `-sat:plzo:lzop0`: the blocks plzo rebuilds byte for byte (lzop methods 1, 2 and 3, LZO1X-999 since 2026-12-02) are stored undone; the rest verbatim |

```sh
zpaq-std a out.zpaq files -mae:plzo:lzo1x:5
zpaq-std a out.zpaq files -sat:plzo:lzop0 -m5    # shows file by file what lzop0 takes
zpaq-std codecinfoex plzo:lzop0
```

## The ZPAQL decoders

Every block carries its decoder, so any zpaq, 7.15 included, extracts it
without the plugin; with the plugin, zpaq-std decodes natively.

| codec | decoder | size | memory |
|---|---|---|---|
| `lzo1x` | `plugins/zpaqstd/lzo1x.zpaql`, by hand: a state machine fed one byte at a time | about 500 bytes of bytecode | M a 64 KB ring, no H |
| `lzop0` | `plugins/zpaqstd/sa/plzo_sa.zl`, compiled by PJA's `zpaqlc`: LZO1X-1, LZO1X-1(15) and LZO1X-999 (levels 1-9) with `lzo1x_optimize` | 8,008 bytes of bytecode | H 2^20 words (4 MB), M the segment plus 2^19 |

`lzop0` blocks use a context-mixing model (zpaq's `-m4` components) and are
kept only when smaller than `-m` alone. Its stream:
[FORMAT-SA.md](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-SA.md). The decoder is not frozen yet: a change
of the stream makes a new codec name (`lzop1`), and `lzop0` blocks keep
being read through their own ZPAQL.

## Tests

`build.sh check` (zpaq-std's `codec_check`, ASan and UBSan), `test.sh`
(`-mat`, extraction by zpaq-std and zpaq 7.15, damaged archives) and
`test_zpaql.py` (the `-ma` decoder in PJA's interpreter): details in
[plugins/zpaqstd/README.md](https://github.com/YadeWira/plzo/blob/main/plugins/zpaqstd/README.md). CI runs a
`-mae`/`-sat` round trip with zpaq-std 2.19.0 and zpaq 7.15.
