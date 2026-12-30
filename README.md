# Bloody Torrent

A fast, standalone BitTorrent + BEP 19 GetRight Webseed client written in [Blood](https://github.com/anomalyco/blood).

## Features

- **BitTorrent v1 (BEP 3 + BEP 23):** Bencode parser with exact raw `info` slice SHA-1 hashing, HTTP tracker announces (compact IPv4 and dictionary peers), concurrent TCP peer connections, and pipelined 16 KiB block requests.
- **BEP 19 GetRight Webseeding:** Concurrent HTTP/HTTPS `Range` workers pulling contiguous multi-piece batches from `url-list` mirrors over pooled HTTP/1.1 keep-alive connections (`pkg/http`), racing alongside live BitTorrent peers on a shared piece scheduler.
- **SHA-1 Verification & Resume:** Every piece is verified with a pure-Blood streaming SHA-1 implementation before writing to disk (`write_at`). Re-running against an existing directory verifies already-downloaded pieces (~280 MiB/s) and resumes cleanly.
- **Multi-file & Single-file Torrents:** Path-traversal validation, automatic directory creation, exact file-boundary slice mapping, and linear `std.os.Fd` resource management.
- **Native Binary:** Compiles via Blood + Clang/LLVM into a ~2 MiB standalone executable with zero garbage collector and zero lint warnings.

## Building

Requires [Blood](https://github.com/anomalyco/blood) (`0.0.25+`) and Clang 16+:

```sh
blood pkg lock
blood check
blood lint
blood test
blood build -o bloody-torrent
```

## Usage

```sh
./bloody-torrent <file.torrent> [-o <output_dir>] [--workers N] [--batch N] [--no-bt] [--no-webseed]
```

Options:
- `-o, --output <dir>`: Output directory (defaults to `./<torrent-name>`).
- `-w, --workers <N>`: Concurrent BEP 19 webseed workers (`1..64`, default `12`).
- `-b, --batch <N>`: Contiguous same-file pieces per webseed HTTP Range request (`1..32`, default `4`).
- `--no-bt`: Disable BitTorrent tracker/peer workers.
- `--no-webseed`: Disable HTTP/HTTPS webseed workers.

## Module Overview

| File | Responsibility |
| --- | --- |
| `sha1.blood` | Streaming RFC 3174 SHA-1 hasher and hex encoder |
| `bencode.blood` | Bencode decoder with exact raw `info` span capture |
| `metainfo.blood` | `.torrent` metadata parser, path validation, piece-to-file slice mapping |
| `storage.blood` | Linear-FD multi-file storage (`read_at`/`write_at`) and resume verifier |
| `scheduler.blood` | Thread-safe piece scheduler (per-peer claims + batched webseed claims) |
| `tracker.blood` | HTTP tracker announce client (compact + dictionary peers) |
| `peer.blood` | BEP 3 peer wire protocol (handshake, bitfield/have, pipelined requests) |
| `webseed.blood` | BEP 19 GetRight webseed worker with batched `Range` requests & mirror failover |
| `engine.blood` | Scoped `PoolTasks` download orchestrator and live progress bar |
| `main.blood` | CLI entrypoint and HTTP reactor/redirect layer wiring |

## License

MIT
