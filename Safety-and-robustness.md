# Safety and robustness

The family's first rule: the original comes back byte for byte, or nothing
is written.

## What plzo does

- **Verifies before writing.** `a` decompresses its `.lzo` and compares it with
  the input (on a thread of its own); `x` checks every checksum the `.lzo`
  carries (lzop's Adler-32 or CRC-32, of the data and of the compressed data
  when present) before the output takes its name.
- **Writes durably.** An output goes to a temporary in the same directory,
  is flushed to the disk, and is renamed only once complete; with `-f` the
  temporary is renamed over the old entry, never written through a link.
  Signals delete the temporaries; `--clean-temps` removes those of a killed
  run.
- **Refuses bombs before decoding.** `x` adds up the blocks' sizes from their
  headers and refuses an original above `--max-output` (4 GB by default).
- **Decodes damaged streams safely.** Every decoder gives an error code on a
  damaged or truncated stream and never reads or writes outside its buffers:
  fuzzed against liblzo's own `_safe` decoders (same return code, same bytes;
  10^5 to 10^6 cases per format), also under AddressSanitizer.
- **Refuses an output that is its own input**, also through a link.

- **The recompressors check what they wrote.** `pc`, `rr` and `r` rebuild the
  `.lzo` from their own file and compare it with the input before the name is
  taken; `x` checks the rebuilt `.lzo`'s size and BLAKE3-128.

The table below was measured on `a` and `x` with `.lzo` files; the same runs
were not made for `.plpc`, `.plc` and `.plr`.

## What it does not do

It does not repair a damaged `.lzo` (`--keep-corrupt` keeps what decoded
before the failing block), and it does not authenticate one: lzop's
checksums catch accidents, not tampering.

## Against lzop

lzop 1.04 (with liblzo 2.10) is the tool that writes and reads the same
files. Measured on 2026-12-02 on Linux x86-64, plzo 0.2.0 from `main`: 20 files
of the corpus (44 KB to 768 KB: text, documents, executables, images, audio),
compressed by `lzop -3` (the same bytes `plzo a` writes), then damaged and
extracted by each tool (`plzo x -o OUT`, `lzop -d -o OUT`). Every test was
run twice with the same results (except the kills, which depend on timing).

| test | plzo | lzop 1.04 |
|---|---|---|
| Single-bit flips in the `.lzo`: 4000 per tool. Counts are error / silent wrong output (exit 0) / crash / timeout | 3986 / 0 / 0 / 0, plus 14 identical outputs | 3986 / 0 / 0 / 0, plus the same 14 identical. The 14 flips turn one match into another that copies the same bytes; the output is the original |
| Truncation: 1000 per tool | 1000 / 0 / 0 / 0 | 1000 / 0 / 0 / 0 |
| 1 to 16 random bytes changed: 2000 per tool | 2000 / 0 / 0 / 0 | 2000 / 0 / 0 / 0 |
| A file left under the output name after a reported error | No (0 of 6986) | Yes, 6974 of 6986: the blocks decoded before the one that failed (a 256 KB block, for example) |
| Checksum of the original stored in the file | Yes: lzop's Adler-32 (or CRC-32) of each block, and of the header; all checked | The same format and checks |
| Compressor decodes and compares before writing, by default | Yes (`--no-verify` turns it off) | No |
| Compressor fuzz: 1000 inputs (random bytes, runs, damaged corpus files up to 300 KB) at levels 1-9, each `.lzo` extracted by both tools | 1000 of 1000 restored, by both | 1000 of 1000 restored, by both |
| Disk full (a 4 MB tmpfs, a 7 MB original) | rc 1, "No space left on device", nothing left; with `-f` an old file under the output name stays intact | rc 1, a truncated 4 MB file under the output name; with `-f` the old file is lost |
| Output name is a symlink | Refuses without `-f`. With `-f`, a temporary is renamed over the link: the target is untouched, and a dangling link's target is not created | Refuses without `-f`. With `-f` it writes through the link (the target is overwritten), and creates a dangling link's target |
| Killed during the write (SIGKILL as soon as the output or its temporary appears, 10 trials) | Final name absent in 10 of 10; a hidden `.plzo-tmp-PID-N` stays, which the next run names once it is an hour old and `--clean-temps` deletes. Ctrl-C and the other signals delete it at once | A partial file under the final name: 10 of 10 in one run, 8 of 10 in a second (the other 2 had finished) |
| fsync of the output | Yes: the file before its rename and the directory after (2 fsync calls per output; `--no-sync` turns them off) | No (0 calls) |
| A file that needs a newer lzop (version needed set to 0x7000, header checksum fixed) | Refused, rc 1, "a newer lzop version is needed", nothing written | Refused, rc 1, "you need a newer version of lzop", nothing written |

Both decoders reject every damaged file: lzop's format checks every block, and
both tools check it. What differs is what stays on the disk: plzo never
leaves an unverified file under the output's name; lzop leaves one in nearly
every case of damage, a full disk or a kill.

## How it was measured

The scripts are in the repository,
[tests/robust/](https://github.com/YadeWira/plzo/tree/main/tests/robust):

- `flips.py`: compresses the sample files with `lzop -3`, makes the damaged
  copies (seeded: the same cases every run) and runs both tools on each in a
  fresh directory, 30 s each.
- `cfuzz.py`: the compressor fuzz.
- `full.sh` (a tmpfs mounted at 4 MB) and `misc.sh` (links, `strace -e
  fsync,fdatasync`, the future version, the kills).

Found by these runs and fixed before publishing them: a full disk was
reported as "Stream write error"; plzo now names the system's reason ("No
space left on device").
