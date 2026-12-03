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

## What it does not do

It does not repair a damaged `.lzo` (`--keep-corrupt` keeps what decoded
before the failing block), and it does not authenticate one: lzop's
checksums catch accidents, not tampering.

## Against other tools

Not measured yet in the family's table (bit flips, truncation, fuzzing, disk
full, symlinks, kills, fsync, against lzop 1.04). It will be filled before
the first release.
