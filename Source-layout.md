# Source layout

| path | what it does |
|---|---|
| `c/plzo_1x_d.c`, `plzo_1x_d.inc` | LZO1X/1Y/1Z decoders |
| `c/plzo_1_d.c`, `plzo_2a_d.c` | LZO1, LZO1A, LZO2A decoders |
| `c/plzo_1b_d.c`, `plzo_1c_d.c`, `plzo_1f_d.c`, `plzo_1bcf_d.inc` | LZO1B, 1C, 1F decoders |
| `c/plzo_1x_c1.c` | `lzo1x_1` and variants, `lzo1y_1` |
| `c/plzo_1x_999.c` | `lzo1x/1y/1z_999`, levels 1-9, with a dictionary |
| `c/plzo_1x_opt.c` | `lzo1x_optimize` and `lzo1y_optimize` |
| `c/plzo_1bc_c.c`, `plzo_1c_999.c`, `plzo_2a_999.c` | LZO1B/1C compressors, `lzo1c_999`, `lzo2a_999` |
| `c/plzo_1_c.c`, `plzo_1f_c.c` | LZO1, LZO1A, LZO1F compressors |
| `c/plzo_check.c` | Adler-32, CRC-32 |
| `c/plzo_lzop.c`, `plzo_lzop.h` | lzop's `.lzo` container |
| `c/plzo_sa.c` | the `-sa` transform of lzop files |
| `c/lzo_api.c`, `include/lzo/` | the LZO 2.10 API |
| `c/plzo7z.c` | the 7-Zip codec |
| `asm/plzo_1x_d_x64.S` | x86-64 assembly LZO1X decoder |
| `asm/plzo_1x_d_a64.S` | AArch64 assembly LZO1X decoder (also linked into the Pascal command) |
| `pas/plzo.pas` | the Pascal library's unit (everything below behind one interface) |
| `pas/plzo1x.pas`, `plzo999.pas`, `plzo1bc.pas`, `plzo1.pas`, `plzo1f.pas`, `plzo2a.pas`, `plzodec.pas`, `plzoopt.pas`, `plzocheck.pas`, `plzolzop.pas` | the Pascal port of the codecs and the container |
| `src/plzo_cli.pas`, `pas/plzocli.inc`, `pas/plzotool.pas` | the command |
| `pas/plzofs.pas`, `plzostage.pas`, `plzothread.pas`, `plzoconsole.pas` | durable writes, temporaries, threads, the console |
| `pas/plzoinfo.pas`, `plzoreport.pas`, `plzosysinfo.pas`, `plzocpu.pas`, `plzobench.pas`, `plzoselftest.pas` | `info`, `report`, `bench`, `selftest` |
| `plugins/zpaqstd/` | the zpaq-std plugin: `zs_plzo.c`, `lzo1x.zpaql`, `sa/plzo_sa.zl`, `sa/model_m4.cfg` |
| `tests/` | see [[Building]] |
| `tools/oracle.py`, `tok1x.py`, `tok1z.py`, `mut999.py`, ... | the black-box tools: the oracle around the system liblzo, stream tokenizers, the experiments behind the compressor notes |
| `tools/zpaql/` | PJA's ZPAQL compiler and interpreter |
| `doc/` | CLI, formats, compressors, stability, provenance |
