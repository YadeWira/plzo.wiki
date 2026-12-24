# Releases

Binaries and checksums are on the
[releases page](https://github.com/YadeWira/plzo/releases). Newest first:

| version | date | what changed |
|---|---|---|
| [0.2.1](https://github.com/YadeWira/plzo/releases/tag/v0.2.1) | 2026-12-23 | fix: `lzo1x_optimize` and `lzo1y_optimize` of the C library corrupted the stream, silently, when `dst` did not already hold the data (0.2.0 is affected; the `plzo` command and the plugins are not). macOS support is theoretical, untested |
| [0.2.0](https://github.com/YadeWira/plzo/releases/tag/v0.2.0) | 2026-12-23 | first release. The command (`a`, `x`, `pc`, `rr`, `r`), the C library, the 7-Zip codec and the zpaq-std plugin; `.plpc`, `.plc` and `.plr` experimental, but read by every later release |
| (unreleased) | 2026-12-22 | recompression of lzop files: `pc` (`.plpc`), `rr` (`.plc`, lz6 2.5.0) and `r` (`.plr`, lzocm); all three formats experimental |
| (unreleased, `main`) | 2026-12-02 | `lzo1x/1y/1z_999` byte-exact at every level, with a dictionary too; `plzo a -7..-9` writes lzop's file; LZO1X-999 in the `-sa` ZPAQL decoder; LZO's formats unchanged, plzo's own formats experimental |
