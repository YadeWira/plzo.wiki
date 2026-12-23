# Releases

There is no release yet. The source is at 0.2.0. When one is made, its
binaries and checksums go on the
[releases page](https://github.com/YadeWira/plzo/releases) and a row here,
newest first:

| version | date | what changed |
|---|---|---|
| (unreleased, `main`) | 2026-12-22 | recompression of lzop files: `pc` (`.plpc`), `rr` (`.plc`, lz6 2.5.0) and `r` (`.plr`, lzocm); all three formats experimental |
| (unreleased, `main`) | 2026-12-02 | `lzo1x/1y/1z_999` byte-exact at every level, with a dictionary too; `plzo a -7..-9` writes lzop's file; LZO1X-999 in the `-sa` ZPAQL decoder; LZO's formats unchanged, plzo's own formats experimental |
