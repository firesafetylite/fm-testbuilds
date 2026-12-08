# fm — test builds

Download-only repository for `fm` test builds. Source is not published here.

## Download

Grab the latest **`fm-installer.zip`** from the
[Releases](../../releases/latest) page.

It contains:

| Path | What it is |
|---|---|
| `bin/macos-arm64/fm` | CLI for Apple Silicon Macs |
| `bin/linux-x64/fm` | CLI for x86_64 Linux — fully static, no libc dependency |
| `runtime-macos-arm64/` | llama.cpp engine for macOS |
| `runtime-linux-x64/` | llama.cpp engine for Linux — also fully static |
| `install.sh`, `uninstall.sh`, `lib/` | the installer |
| `HANDOFF.md` | usage notes and known limitations |

Because both Linux pieces are statically linked, the Linux build runs on any
x86_64 distribution — Debian, Ubuntu, Fedora, Arch, Alpine, musl or glibc. No
system libraries, no engine download.

## Install

```sh
unzip fm-installer.zip
bash fm-installer/install.sh
```

The installer scans the machine, recommends a model, and shows a numbered list
to pick from. `--yes` takes the recommendation, `--dry-run` shows the plan
without writing anything.

Then:

```sh
fm respond "hello"
```

## Uninstall

```sh
fm uninstall
```

Moves the CLI, config, engine, and (optionally) models to the Trash. Nothing
is ever deleted outright.

## Reporting a bug

Please include the output of:

```sh
fm diagnostics --debug
```

That prints version, OS, backend, model, context size, and the tail of the
debug log.

## Build status

| Platform | Status |
|---|---|
| macOS arm64 | Tested: install, model download, inference, tool calls, uninstall |
| Linux x86_64 (musl tested) | Tested: install, inference, tool calls, uninstall |
| Linux x86_64 (glibc) | **Untested** — static binaries should work by construction, but a clean Ubuntu run is the first thing worth doing |
| macOS x86_64 (Intel) | Not built |
| Linux aarch64 | Not built |

## Requirements

- macOS on Apple Silicon, or x86_64 Linux
- ~6 GB usable RAM for the smallest catalogue model
- `curl` and `tar`

## Note

These are test builds, not a release. Expect rough edges; the diagnostics
command above is the fastest way to get a useful report.
