# How it works

## Decoding

The nine formats are documented in [FORMAT-1-1A-2A.md](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-1-1A-2A.md)
and [FORMAT-1B-1C-1F.md](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-1B-1C-1F.md) (LZO1X/1Y/1Z are
public in many independent decoders). Each decoder was written from those
notes and fuzzed against liblzo's own `_safe` decoder until the return code
and the output agreed on every damaged stream.

## Matching a compressor without its source

LZO's compressors are not specified: two valid streams can differ, and a
recompressor needs the exact one. plzo's were found black-box
([PROVENANCE.md](https://github.com/YadeWira/plzo/blob/main/doc/PROVENANCE.md)):

1. **An oracle.** `tools/oracle.py` loads the system `liblzo2` at run time;
   crafted inputs show one rule at a time (the hash, the window, the
   match-length limits, when a literal run ends).
2. **A model and a diff.** plzo's model compresses the corpus and a tokenizer
   (`tools/tok1x.py`) lines up its stream with LZO's: the first token that
   differs says which decision was wrong.
3. **Mutations.** For the last rules of LZO1X-999, single bytes of a real
   file were changed (`tools/mut999.py`): a decision that flipped showed
   which earlier positions it depended on. That found the rule that a search
   stops at a candidate giving a longer match than that candidate's own
   search did ([COMPRESSOR-1X-999.md](https://github.com/YadeWira/plzo/blob/main/doc/COMPRESSOR-1X-999.md)).
4. **The work memory.** The caller allocates the compressor's work memory
   and passes it in; when the call returns it still holds the dictionary.
   Reading that buffer after compressing growing prefixes of a file
   (`tests/wrkdump.c`) shows which position was written to which slot at
   each step: the bucket shapes, a write counter shared by all buckets, the
   fill of empty entries. That solved the last ones, `lzo1b`/`lzo1c` levels
   6, 8, 9 and 99, `lzo1_99` and `lzo1a_99`
   ([COMPRESSOR-1B-1C.md](https://github.com/YadeWira/plzo/blob/main/doc/COMPRESSOR-1B-1C.md)).
5. **The corpus decides.** A compressor counts as exact only when it writes
   LZO's bytes on every file of the corpus and on fuzz inputs; it then stays
   exact in every later release ([STABILITY.md](https://github.com/YadeWira/plzo/blob/main/doc/STABILITY.md)).

## The command's recompressors

`pc` stores each block of an lzop file decompressed when plzo recompresses it
to exactly the same bytes, and verbatim when not; `rr` compresses that file
with lz6. `r` leaves the blocks as they are and codes the LZO1X stream itself
with lzocm, a context-mixing model that knows the stream's tokens. All three
rebuild the `.lzo` and compare it before writing.

## Recompressing (zpaq-std's `-sa`)

For an lzop file, each block that plzo recompresses to exactly the same bytes
is stored decompressed, where zpaq's context mixing models the data itself;
the rest is kept verbatim. At extraction the block's ZPAQL program, which
carries LZO1X-1, LZO1X-1(15) and LZO1X-999, compresses the data again and
writes the original file ([FORMAT-SA.md](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-SA.md)).
