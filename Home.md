# plzo

**plzo** (Pascal LZO) is an MIT-licensed reimplementation of **LZO**, in
FreePascal and C with some x86-64 and AArch64 assembly, and no libraries. It reads and
writes all nine LZO formats (LZO1, 1A, 1B, 1C, 1F, 1X, 1Y, 1Z, 2A) and lzop's
`.lzo` files, and its compressors write **the same bytes as LZO 2.10**: the
LZO1X compressors (`lzo1x_1` and its variants, `lzo1x_999` at levels 1 to 9,
`lzo1x_optimize`), the LZO1Y and LZO1Z ones, and all the others. A program that keeps LZO streams and
rebuilds them by recompressing (a precompressor such as
[ytool](https://github.com/YadeWira/ytool), zpaq-std's `-sa`) can use it in
place of the GPL library.

```sh
plzo a notes.txt         # -> notes.txt.lzo, the very file lzop -3 writes
plzo x notes.txt.lzo     # -> notes.txt, every checksum verified first
plzo pc pack.tzo         # -> pack.tzo.plpc: its LZO blocks undone, for an archiver
plzo rr pack.tzo         # -> pack.tzo.plc: the same, compressed by lz6
plzo r pack.tzo          # -> pack.tzo.plr: compressed as it is, by context mixing
```

Nothing is written under an output's name unless it verified: `a`
decompresses what it wrote and compares it with the input, `x` checks every
lzop checksum before the output takes its name.

plzo contains no code of LZO 2.10 (GPL-2.0): every format rule and every
compressor decision was found black-box, by observing the system `liblzo2`
([PROVENANCE.md](https://github.com/YadeWira/plzo/blob/main/doc/PROVENANCE.md)).

## The family

plzo is the cousin of a family of recompressors that share one rule: the original
comes back byte for byte, and nothing is written unless it verified.

| Sibling | Formats | Successor of |
|---|---|---|
| [PJA](https://github.com/YadeWira/PJA) | JPEG, JPEG-LS and JPEG 2000 | [packJPG](https://github.com/YadeWira/packJPG) |
| [PMPA](https://github.com/YadeWira/PMPA) | MPEG audio (MP1, MP2, MP3) | [packMP3](https://github.com/YadeWira/packMP3), [packMP2](https://github.com/YadeWira/packMP2) |
| [PRA](https://github.com/YadeWira/PRA) | raster images (PNM, BMP, TIFF, PSD, HDR, ...) | [packPNM](https://github.com/packjpg/packPNM) |
| [PPA](https://github.com/YadeWira/PPA) | the PNG family (PNG, APNG, MNG, JNG) | [packPNG](https://github.com/YadeWira/packPNG) |
| [PAIA](https://github.com/YadeWira/PAIA) | animated images (GIF, WebP, FLI/FLC, ANI, ...) | (new) |
| [POA](https://github.com/YadeWira/POA) | Ogg (Vorbis, Opus, FLAC, Speex, Theora) | (new) |
| [PDA](https://github.com/YadeWira/PDA) | documents (PDF, Office, OpenDocument, EPUB, CHM, ...) | (new) |
| [PZA](https://github.com/YadeWira/PZA) | deflate streams: zip, gzip, zlib | packZIP |
| [PEA](https://github.com/YadeWira/PEA) | executables (PE, ELF, Mach-O), UPX-packed or not | (new) |

| Cousin | What it does | Why a cousin |
|---|---|---|
| **PLZO** | LZO: a compressor (LZO1X) and a recompressor of LZO streams (lzop, kernels and initramfs, squashfs, ...) | a clean-room LZO, byte for byte with LZO 2.10; not a pack* successor |

## Pages

- [[Installing]]: there is no release yet; building it
- [[Using plzo|Using-plzo]]: commands, switches, examples
- [[What plzo handles|What-plzo-handles]]: which LZO formats and compressors, and how exact each is
- [[Benchmarks]]: speed against liblzo, the recompressors, and zpaq-std with and without plzo
- [[Safety and robustness|Safety-and-robustness]]: damaged streams, fuzzing, full disks, kills
- [[Reporting bugs|Reporting-bugs]]: `plzo report`, and what it does and does not contain
- [[The zpaq-std plugin|The-zpaq-std-plugin]]: LZO1X as a `-ma` codec, lzop files in `-sa`
- [[Library and 7-Zip|Library-and-7-Zip]]: the LZO 2.10 C API, the Pascal unit, the 7-Zip codec
- [[Platforms]]: what is built and tested where
- [[Building]]: from source, and running the tests
- [[Source layout|Source-layout]] and [[FreePascal pitfalls|FreePascal-pitfalls]]: for contributors
- [[How it works|How-it-works]]: how a compressor was matched byte for byte without its source
- [[Releases]]: what each version changed
- [[FAQ]]

The repository's documents go deeper: [CLI.md](https://github.com/YadeWira/plzo/blob/main/doc/CLI.md) (the command),
the format notes ([FORMAT-LZOP.md](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-LZOP.md),
[FORMAT-1-1A-2A.md](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-1-1A-2A.md),
[FORMAT-1B-1C-1F.md](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-1B-1C-1F.md), [FORMAT-7Z.md](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-7Z.md),
[FORMAT-SA.md](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-SA.md)), the compressor notes
([COMPRESSOR-1X-999.md](https://github.com/YadeWira/plzo/blob/main/doc/COMPRESSOR-1X-999.md) and the others) and
[PROVENANCE.md](https://github.com/YadeWira/plzo/blob/main/doc/PROVENANCE.md).

LZO's formats are LZO's and do not change, and a compressor that is
byte-exact stays byte-exact; plzo's own formats (`.plpc`, `.plc`, `.plr`, the
7-Zip coder, the `-sa` codec) are experimental until a 0.9.x: [STABILITY.md](https://github.com/YadeWira/plzo/blob/main/doc/STABILITY.md).
