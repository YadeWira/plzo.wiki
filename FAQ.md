# FAQ

**Lossless?** Yes. `plzo x` gives back the original byte for byte, after
checking every checksum of the `.lzo`; `plzo a` reads its `.lzo` back and
compares before writing it. `pc`, `rr` and `r` do the same with the `.lzo`
they rebuild.

**Is a `.lzo` from plzo an lzop file?** Yes: the same bytes lzop 1.04 writes
for the same level and options, and lzop reads plzo's files and the other way
round.

**Does it compress better than LZO?** `plzo a` no: it writes LZO 2.10's
bytes. For what is already in a `.lzo`, `pc`, `rr` and `r` give smaller
files ([[Benchmarks]]).

**Can I use it instead of liblzo?** Yes: the same C API and a `liblzo2.so.2`
drop-in; or the Pascal unit. For recompression, use only the compressors
listed as exact in [[What plzo handles|What-plzo-handles]].

**Is it really clean-room?** No LZO source was read and the library was not
disassembled; every rule was found by observing its output
([PROVENANCE.md](https://github.com/YadeWira/plzo/blob/main/doc/PROVENANCE.md)).

**Cross-platform?** Linux and Windows; every build writes the same bytes (the
selftest digest is checked on each). macOS support is theoretical, untested. See [[Platforms]].

**Damaged files?** `x` and `t` stop with an error at the block that fails and
write nothing; `--keep-corrupt` keeps what decoded before it.

**Threads?** `-th N` compresses or extracts several files at once; each file
is one stream.

**Encryption?** No. lzop's checksums catch accidents, not tampering.

**Where is the binary?** On the
[releases page](https://github.com/YadeWira/plzo/releases); see [[Installing]].

**How to report a bug?** `plzo report FILE`: [[Reporting bugs|Reporting-bugs]].
