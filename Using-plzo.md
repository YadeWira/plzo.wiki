# Using plzo

The command follows the family's rules (PJA's `doc/CLI.md`), with lzop's
files: `plzo a` writes, byte for byte, what lzop 1.04 writes for the same
level, options, name, mode and time, and `plzo x` reads every lzop variant.
As a recompressor it has three commands, all undone by `plzo x`:

| command | output | what it does |
|---|---|---|
| `pc` | `.plpc` | the LZO blocks undone, for an archiver to compress ([format](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-PLPC.md)) |
| `rr` | `.plc` | the same, compressed by lz6 (`-1` .. `-15`) ([format](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-PLC.md)) |
| `r` | `.plr` | the `.lzo` compressed as it is, by context mixing (`-1` .. `-5`): slow both ways ([format](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-PLR.md)) |

The full reference is [doc/CLI.md](https://github.com/YadeWira/plzo/blob/main/doc/CLI.md).

```
plzo a [options] FILE...     compress:   notes.txt -> notes.txt.lzo
plzo pc [options] FILE...    precompress: x.lzo -> x.lzo.plpc
plzo rr [options] FILE...    precompress and compress: x.lzo -> x.lzo.plc
plzo r [options] FILE...     compress the lzop file as it is: x.lzo -> x.lzo.plr
plzo x [options] FILE...     extract:    x.lzo -> x, x.tzo -> x.tar; x.lzo.plpc, .plc, .plr -> x.lzo
plzo list FILE...            what each .lzo, .plpc, .plc or .plr holds
plzo t FILE...               extract and verify in memory, write nothing
plzo info FILE...            the structure of each file, and what plzo does with it
plzo report [FILE]           a bug report (none of the file's contents) and a link to open an issue
plzo bench FILE...           how fast this machine runs a, a --no-verify and x on them
plzo selftest                every LZO method of the library, and the container
plzo --version, plzo -V      the build, the compiler, the system
```

## Examples

```sh
plzo a -9 big.tar                 # big.tar.lzo, LZO1X-999 level 9: lzop -9's file
plzo a --crc32 -th 4 *.log        # four files at once, CRC-32 checksums
plzo x -o out/ backup.tzo         # out/backup.tar
plzo t *.lzo                      # verify, write nothing
plzo pc backup.tzo                # backup.tzo.plpc, for xz, zstd, 7-Zip or zpaq to compress
plzo rr -15 backup.tzo            # backup.tzo.plc
plzo r -5 backup.tzo              # backup.tzo.plr: smallest, slowest
plzo x backup.tzo.plc             # backup.tzo again, byte for byte
plzo info firmware.bin            # what a would write: "takes it: LZO1X-1 (-3), ..."
plzo bench --methods sample.bin   # every compressor of the library on one file
```

## Switches

| switch | what it does |
|---|---|
| `-1` .. `-9` | `a`: the level, as lzop's: `-1` LZO1X-1(15), `-2`..`-6` LZO1X-1, `-7`..`-9` LZO1X-999 at that level (default `-3`); `--fast` is `-1`, `--best` `-9` |
| `-1` .. `-15` | `rr`: lz6's level (default `-9`; from `-7` on, up to about 700 MB of memory) |
| `-1` .. `-5` | `r`: lzocm's level (default `-3`) |
| `--crc32` | `a`: CRC-32 instead of Adler-32, as `lzop --crc32` |
| `--filter=N` | `a`: lzop's byte delta filter of stride N (1..16) |
| `-o PATH`, `--output-dir=DIR` | output name (one input) or directory |
| `-f`, `--force` | replace an existing output, only with something that verified |
| `-th N` | threads (1..64; default the processors, up to 8), given to files, the largest first |
| `--max-output=SIZE` | `x`, `t`: refuse an original above SIZE (4G by default; `0` = no limit), read from the block headers before decoding |
| `--keep-corrupt` | `x`: keep output that does not verify as `NAME.corrupt` |
| `--no-verify`, `--no-sync` | skip the read-back of `a`, `pc`, `rr` and `r`; do not wait for the disk before renaming |
| `--clean-temps` | delete temporaries an interrupted run left (only plzo's, older than an hour) |
| `-n`, `-q`, `--stats`, `--json` | dry run; quiet; where the time went; one JSON object per file |

lzop's `-c`, `-d`, `-k`, `-U`, `-P`, `-N` and `-F` are not there: the family
has no mode that writes to standard output, and `plzo a` never deletes its
input.

## What to expect

- No output is replaced without `-f`, and then only by one that verified.
- `a` refuses a `.lzo`; `pc`, `rr` and `r` take only lzop files; `x` takes a
  `.lzo`, `.plpc`, `.plc` or `.plr` (by the magic, not the name). `NAME.lzo`
  gives `NAME`; `NAME.tzo` gives `NAME.tar`; `NAME.plpc`, `NAME.plc` and
  `NAME.plr` give `NAME`.
- `pc`, `rr` and `r` write their file only after rebuilding the `.lzo` from
  what they wrote; `pc` and `rr` only if at least one block was undone. `x`
  checks the rebuilt `.lzo`'s size and BLAKE3 before it takes its name.
- `x` gives the output the stored time and permission bits, as `lzop -d`.
- An output that is its own input is refused, also through a link.

## Exit codes

| code | when |
|---|---|
| 0 | every file went through (`info`: every file described, one plzo does not take included) |
| 1 | a file failed: not what the command takes, damaged, unreadable or unwritable |
| 2 | usage error |
| 3 | a bug in plzo; the run ends with `This is a bug in plzo. Please run: plzo report FILE ...` |
| 130, 143, 129, 141 | SIGINT, SIGTERM, SIGHUP, SIGPIPE, after deleting the temporaries |
