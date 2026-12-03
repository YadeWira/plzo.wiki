# Reporting bugs

## The short way

```sh
plzo report FILE -o report.txt
```

It writes a plain-text report and prints a link that opens a new issue at
[github.com/YadeWira/plzo/issues](https://github.com/YadeWira/plzo/issues)
with it.

## What a report contains

The version, commit, build date, FreePascal version, target, system,
processor, the code path and the threads; the command line with every path
cut to its name; for FILE its size, CRC-32 and what `plzo info` says of it
(with `a`'s dry run up to 64 MB).

## What it does not contain

None of the file's contents, not the name stored in a `.lzo` (only its
length), no folder names.

## Sharing the file

`--with-file` copies FILE beside the report as `plzo-report-NAME`. Zip it
before attaching it, and only if its contents may be public.

## Before reporting

- `plzo t FILE.lzo`: does the file itself verify?
- `plzo selftest`: does the build end with `digest A6EE854D`?
- For a stream that differs from LZO 2.10's: the input, the function and the
  level are enough to reproduce it.

## Exit codes

1 is about the file (damaged, unreadable), 2 about the command line; **3 is a
bug in plzo** and always worth a report. Speed problems: `plzo bench FILE`
and `--stats`.
