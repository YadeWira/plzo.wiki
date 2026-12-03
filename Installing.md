# Installing

**There is no release yet** (the version in the source is 0.2.0). Until the
first one, build plzo from source: [[Building]]. It needs FreePascal 3.2 for
the command and a C compiler (gcc or clang) for the library and the plugins.

```sh
git clone https://github.com/YadeWira/plzo
cd plzo
make cli            # build/plzo
build/plzo selftest
```

`plzo selftest` compresses and decodes every LZO method on generated data
and ends with `selftest: 1599 runs, 0 failures, digest A6EE854D`; the digest
covers every compressed byte and is the same on every platform, so a
different one means a build that writes other bytes.

The first release will carry, per platform, the `plzo` command, the C library
(`libplzo`, and `liblzo2.so.2` as a drop-in), the 7-Zip codec and the
zpaq-std plugin, with a `SHA256SUMS` file; this page will list the archives.
Until then: the library and the 7-Zip codec in [[Library and 7-Zip|Library-and-7-Zip]],
the plugin in [[The zpaq-std plugin|The-zpaq-std-plugin]].
