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

## The recompressors

Intel Xeon E5-2697A v4, Linux. The `pc` numbers with an archiver are from
2026-12-03 (the command was then called `r`); the `rr` and `r` ones from
`main` with lz6 2.5.0 (2026-12). Times were taken on a loaded machine: a
guide to their order, not a speed measurement.

`plzo pc` undoes the LZO blocks of an lzop file that plzo rebuilds byte for
byte, so that an archiver compresses the data instead of LZO's output
([doc/FORMAT-PLPC.md](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-PLPC.md)). `/usr/share/doc` of a Debian 13
system as a tar (717 MB), compressed by `lzop -3` (337 MB), then by an
archiver:

| | `.lzo` | `.plpc` | |
|---|---|---|---|
| `xz -9` | 247,437,604 B | 215,505,124 B | 12.9 % smaller |
| `zstd -19` | 280,313,725 B | 234,792,837 B | 16.2 % smaller |

`pc` took 3.9 s and `x` 3.2 s on it (`-1` to `-6`); LZO1X-999 files (`-7`
to `-9`) recompress at about 1.3 MB/s.

`plzo rr` does both steps itself: the `.plpc` compressed by lz6, in a `.plc`
([doc/FORMAT-PLC.md](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-PLC.md)). A 48 MB tar of text compressed
by `lzop -3` (14,005,619 B) gives 6,402,862 B at `rr -5` and
5,367,948 B at `rr -15` (about a minute); one of binaries (18,481,455 B),
9,306,362 and 7,345,085 B. At `-15` it is a little smaller than `xz -9` on
their `.plpc` (5,447,768 and 7,407,208 B).

`plzo r` compresses the `.lzo` as it is, with lzocm: a context-mixing model
of the LZO1X stream itself (a match's offset coded as its first bytes and
the rank of its source), 5 levels, symmetric (`x` takes as long as `r
--no-verify`), in a `.plr` ([doc/FORMAT-PLR.md](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-PLR.md)). The
same two tars, one file, the encode alone (`r` checks by decoding after it,
which doubles its time unless `--no-verify`):

| | what it does | text `.lzo` 14,005,619 B | binaries `.lzo` 18,481,455 B | `x` | memory |
|---|---|---|---|---|---|
| `pc` | LZO blocks undone, for an archiver | `.plpc` 48,001,937 B, 0.5 s | `.plpc` 48,001,937 B, 0.6 s | 0.4 s | ~25 MB |
| `rr -9` | the `.plpc` by lz6 | 5,795,877 B, 25 s | 8,395,534 B, 20 s | ~1 s | 640-690 MB |
| `r -1` | the `.lzo` by lzocm | 7,034,431 B, 6 s | 10,929,683 B, 9 s | as `r` | 80-85 MB |
| `r -3` (default) | | 5,535,491 B, 40 s | 7,829,339 B, 48 s | as `r` | 170-175 MB |
| `r -5` | | 4,204,254 B, 179 s | 6,411,639 B, 210 s | as `r` | 600 MB |

`r -4` and `-5` give the smallest files; `r` is slow both ways (0.1 to
2 MB/s), and `rr -14` is already smaller than the default `r -3` here
(5,391,655 and 7,357,784 B); `rr` is the fast one to decompress; `pc` leaves the compression to an archiver.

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
