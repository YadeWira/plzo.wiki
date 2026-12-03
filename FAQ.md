# FAQ

**Lossless?** Yes. `plzo x` gives back the original byte for byte, after
checking every checksum of the `.lzo`; `plzo a` reads its `.lzo` back and
compares before writing it.

**Is a `.lzo` from plzo an lzop file?** Yes: the same bytes lzop 1.04 writes
for the same level and options, and lzop reads plzo's files and the other way
round.

**Does it compress better than LZO?** No, the same: it writes LZO 2.10's
bytes. What it adds is an MIT license, a faster decoder on x86-64, and
recompression in zpaq-std.

**Can I use it instead of liblzo?** Yes: the same C API and a `liblzo2.so.2`
drop-in; or the Pascal unit. For recompression, use only the compressors
listed as exact in [[What plzo handles|What-plzo-handles]].

**Is it really clean-room?** No LZO source was read and the library was not
disassembled; every rule was found by observing its output
([PROVENANCE.md](https://github.com/YadeWira/plzo/blob/main/doc/PROVENANCE.md)).

**Cross-platform?** Linux, macOS and Windows; every build writes the same
bytes (the selftest digest is checked on each). See [[Platforms]].

**Damaged files?** `x` and `t` stop with an error at the block that fails and
write nothing; `--keep-corrupt` keeps what decoded before it.

**Threads?** `-th N` compresses or extracts several files at once; each file
is one stream.

**Encryption?** No. lzop's checksums catch accidents, not tampering.

**Where is the binary?** Not released yet: [[Building]].

**How to report a bug?** `plzo report FILE`: [[Reporting bugs|Reporting-bugs]].
