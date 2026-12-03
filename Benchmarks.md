# Benchmarks

plzo writes LZO 2.10's bytes, so its ratio is LZO's: the numbers that differ
are speed, and what plzo adds to archivers.

## Speed against liblzo 2.10

LZO1X-1 on 30 MB of text and executables, one thread; Intel Xeon E5-2697A v4,
Linux, gcc -O2; plzo at commit 1f581fa, 2026-11-27.

| | compress | decompress (safe) |
|---|---|---|
| liblzo 2.10 | 464 MB/s | 626 MB/s |
| plzo, C | 388 MB/s | 639 MB/s |
| plzo, x86-64 assembly | | 913 MB/s |

The assembly decoder is 1.46 times liblzo's speed; compression is 16 %
slower. Both write the same bytes (ratio 0.648 on this set).

The FreePascal command links the same assembly decoder (2026-12-03):
`plzo x` decodes LZO1X at 863 MB/s with it against 575 MB/s with its
Pascal code, same machine (`plzo bench --cpu=asm` / `--cpu=plain`). On
AArch64 it is checked for identical results only; no speed measured yet.

## In zpaq-std

zpaq-std with plzo's `-sa` codec `lzop0` (lzop files stored with their LZO
blocks undone and rebuilt at extraction):

| set | | zpaq-std alone | with `-sa` plzo | |
|---|---|---|---|---|
| mixed folder, 60 files (40 `.lzo` from lzop `-1`/`-3`), 12 MB | `-m5` | 8,299,574 B | 8,043,695 B | 3.1 % smaller |
| the same | `-m1` | 9,881,220 B | 8,837,234 B | 10.6 % smaller |
| 9 `.lzo` from lzop `-1`, `-7` and `-9`, 2 MB | `-m5` | 1,478,027 B | 1,385,583 B | 6.3 % smaller |

zpaq-std 2.19.0 (a pre-release for the first two rows), plzo 0.2.0 from `main` (2026-11-28; the last row 2026-12-02, after
LZO1X-999 went into the ZPAQL decoder).

## How it was measured

- Speed: `plzo bench --methods` and a C harness over the same 30 MB, best of
  3 runs, liblzo loaded from the system.
- Archives: `zpaq-std a out.zpaq DIR -m5` against
  `zpaq-std a out.zpaq DIR -sat:plzo:lzop0 -m5`, then extraction by zpaq-std
  and by zpaq 7.15, compared with the inputs.
- Not measured yet: other LZO implementations (minilzo is LZO's own code),
  and multi-threaded runs of the command.
