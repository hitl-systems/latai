# latai

latai runs signed model packs (GGUF files) on your own machine. It is a command line tool, a C
library (`liblatai`), a local HTTP server on a Unix socket, and SDKs that bind the C library. It is
built on llama.cpp.

This repository holds the releases. The runtime is closed source and ships as a binary.

## Status

`0.2.0` is a pre-release. The archives are **not code signed**, so macOS and Windows warn when you
first run them. No model is included, and no pack key is built in yet: you add the public key of
whoever made your pack (see [Trust a pack key](#trust-a-pack-key)).

## Download

Get the archive for your platform from [Releases](https://github.com/hitl-systems/latai/releases).

| Platform | Archive |
|---|---|
| Linux x86_64 (glibc) | `latai-<version>-x86_64-unknown-linux-gnu.tar.gz` |
| Linux arm64 (glibc) | `latai-<version>-aarch64-unknown-linux-gnu.tar.gz` |
| macOS arm64 (Apple silicon) | `latai-<version>-aarch64-apple-darwin.tar.gz` |
| Windows x86_64 | `latai-<version>-x86_64-pc-windows-msvc.zip` |
| Windows arm64 | `latai-<version>-aarch64-pc-windows-msvc.zip` |

Check the download against `sha256.sum` from the same release:

```sh
sha256sum --check --ignore-missing sha256.sum
```

Use `shasum -a 256 --check` on macOS and `Get-FileHash` on Windows.

## Install

Unpack the archive and keep its files together. Put the folder on your `PATH`.

| In the archive | What it is |
|---|---|
| `latai` (`latai.exe`) | the command line |
| `liblatai.so`, `liblatai.dylib`, `latai.dll` | the C library |
| `include/` | `latai.h` and `latai_errors.h` |
| `lib/latai/` (on Windows: DLLs beside `latai.exe`) | the llama.cpp libraries |
| `NOTICE`, `THIRD_PARTY_LICENSES`, `sbom.cdx.json` | third-party licences and the component list |

On macOS, remove the download quarantine once, because the files are not signed:

```sh
xattr -dr com.apple.quarantine latai-<version>-aarch64-apple-darwin
```

Then check that it starts:

```sh
latai --version
latai status
```

`latai status` prints the data directory in use. Set `LATAI_DATA_DIR` to an absolute path to choose
another one. The data directory holds the packs, the keys and `latai.toml`.

## Trust a pack key

A pack is two files from its publisher: `<name>.gguf` and `<name>.gguf.minisig`. latai installs a
pack only if a key it trusts signed it. Copy the publisher's public key into the data directory:

```sh
mkdir -p "<data>/keys/packs"
cp their-key.pub "<data>/keys/packs/"
```

## Run a pack

The examples use a pack called `x4r-l8`. Use the name of yours (`latai inspect <file>` prints it).

```sh
latai install x4r-l8.gguf
latai list
latai run x4r-l8 --text "hello"
```

A request can also be a JSON file:

```sh
cat > request.json <<'EOF'
{"pack": "x4r-l8", "inputs": {"type": "text", "text": "hello"}, "output": {"max_tokens": 8}}
EOF
latai run x4r-l8 --request request.json --json
```

`--stream` prints the output as it is generated. Every failure has a code (for example `E0316` for
an unknown pack) and a hint. `LATAI_LOG=debug` prints diagnostics on stderr. `latai --help` lists
every command.

## Use it from a program

- **C:** `liblatai` exports one function, `latai_get_api`, which returns the table of calls
  declared in `include/latai.h`.
- **HTTP:** `latai serve` listens on a local Unix socket, never on a TCP port. It is not available
  on Windows.

## Licences

The runtime's source is not published. Each archive carries `NOTICE` and `THIRD_PARTY_LICENSES`
for the third-party code it contains, llama.cpp included. A pack has the licence of its model,
which its publisher states.
