# Installing

Download the archive for your platform from the
[releases page](https://github.com/YadeWira/plzo/releases) (see the table below), or build
from source: [[Building]]. Building needs FreePascal 3.2 for the command and a
C compiler (gcc or clang) for the library and the plugins.

```sh
git clone https://github.com/YadeWira/plzo
cd plzo
make cli            # build/plzo
build/plzo selftest
```

`plzo selftest` compresses and decodes every LZO method on generated data
and ends with `selftest: 3198 runs, 0 failures, digest 555F67FB`; the digest
covers every compressed byte and is the same on every platform, so a
different one means a build that writes other bytes.

## The release's archives

`V` is the version. Every release has a `SHA256SUMS` file: check a download
with `sha256sum -c SHA256SUMS --ignore-missing`.

| archive | what is inside | platforms |
|---|---|---|
| `plzo-V-PLATFORM` | the `plzo` command | linux-x86_64, linux-arm64, windows-x64 (macos-arm64: theoretical, may be missing) |
| `plzo-V-lib-PLATFORM` | the C library, LZO's headers, the 7-Zip codec (on Linux also `liblzo2.so.2`) | those, and linux-x86, windows-x86 |
| `plzo-V-zpaqstd-plugin-PLATFORM` | the zpaq-std plugin | all six |
| `plzo-V-zpaqstd` | the plugin's sources, which build alone | any |

Linux and macOS archives are `.tar.gz`, Windows ones `.zip`. There is no
32-bit command yet (nor one for Windows XP). After installing the command,
run `plzo selftest`.

More: [[Library and 7-Zip|Library-and-7-Zip]] and
[[The zpaq-std plugin|The-zpaq-std-plugin]].
