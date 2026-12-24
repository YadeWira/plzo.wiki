# Platforms

| OS | architectures | state |
|---|---|---|
| Linux | x86-64, x86 (32-bit), arm64 | CI on each push |
| macOS | arm64 (Apple silicon) | **theoretical, untested** |
| Windows | x64, x86 | CI on each push (MSYS2 MinGW); checked on Windows 10 in a VM |
| Windows XP | x86 | the selftest checked in a VM |

macOS support is theoretical: GitHub's macOS runners are often not to be had,
so nothing waits for them and nothing here is promised to work there.

What CI checks on every platform: the C library and the selftest, which must
end with `0 failures, digest 555F67FB` (every compressed byte, so every
platform writes the same streams). On Linux x64 and arm64 also
the FreePascal command and its selftest (on Linux, `tests/cli.sh` too); on Linux x64 the 7-Zip
codec test and the zpaq-std round trip (`-mae`, `-sat`, extraction by zpaq-std
2.19.0 and by zpaq 7.15). On x86-64 and AArch64 the assembly decoder is built and checked (`make
test-asm`), and the Pascal command uses it too (`--cpu=asm`, the default;
`--cpu=plain` is the Pascal code); on 32-bit x86 the C decoder.

Releases carry the command for Linux x86-64 and arm64 and Windows x64, and the
library and plugins for those and 32-bit Linux and Windows (macOS arm64 files
only when a runner built them): [[Installing]]. The
Windows command uses lzocm without AVX2: `r` writes the same bytes, slower.
