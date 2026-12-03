# Library and 7-Zip

## The C library

`make` builds `build/libplzo.a`, `build/libplzo.so` and `build/liblzo2.so.2`.
The headers in `include/lzo/` are LZO 2.10's API (same names, types and
values), so a program written for LZO builds unchanged:

```c
#include <lzo/lzo1x.h>

lzo_init();
static unsigned char wrk[LZO1X_999_MEM_COMPRESS];
lzo_uint clen = sizeof out;
lzo1x_999_compress_level(in, n, out, &clen, wrk, NULL, 0, NULL, 9);
lzo_uint dlen = n;
lzo1x_decompress_safe(out, clen, back, &dlen, NULL);
```

Link with `-lplzo`, or put `liblzo2.so.2` where the program looks for LZO's.
On x86-64 and AArch64 the LZO1X decoders use the assembly path.

## FreePascal

`uses plzo;` (`pas/plzo.pas`), nothing to link: `PlzoCompress(method, ...)`,
`PlzoDecode(variant, ...)`, `PlzoOptimize1x`, and the lzop container
(`PlzoLzopWrite`, `PlzoLzopRead`). The units can also be used one by one
(`plzo999`, `plzo1bc`, `plzo2a`, `plzo1x`, `plzodec`). The Pascal code writes
the same bytes as the C code.

## 7-Zip

`make 7z` (`make 7z-win` for the Windows DLLs) builds `plzo7z.so` /
`plzo7z.dll`: the library and a 7-Zip codec in one file. Put it in the
`Codecs` folder next to 7-Zip (or 7-Zip-zstd):

```sh
7z a -m0=LZO1X -mx=1 out.7z files     # -mx 1-6 LZO1X-1, 7-9 LZO1X-999
```

In the GUI: Parameters `0=LZO1X`. The coder cuts the data into blocks of up
to 256 KB (a property of the coder) and compresses each as an independent
LZO1X stream; it is a coder, not a filter: fast, not small.

| method | ID | state |
|---|---|---|
| `LZO1X` | `03 7F 70` | experimental (7-Zip's range for experimental methods; `03 7F 71`..`7F` left for other variants) |

Its stream: [FORMAT-7Z.md](https://github.com/YadeWira/plzo/blob/main/doc/FORMAT-7Z.md). Checked on Linux and on
Windows 10, x64 and x86.
