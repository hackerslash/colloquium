<div align="center">

<img src="src-tauri/icons/128x128.png" alt="Colloquium" width="112">

# Colloquium

Discord-style peer-to-peer desktop app for chat, voice/video rooms and watch parties — no server in the middle.

[![Release](https://img.shields.io/github/v/release/hackerslash/colloquium?style=flat-square)](https://github.com/hackerslash/colloquium/releases/latest)
[![CI](https://img.shields.io/github/actions/workflow/status/hackerslash/colloquium/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/hackerslash/colloquium/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/github/license/hackerslash/colloquium?style=flat-square)](LICENSE)
![Tauri](https://img.shields.io/badge/Tauri-React_+_Rust-24C8DB?style=flat-square&logo=tauri&logoColor=white)
![Platforms](https://img.shields.io/badge/platforms-macOS%20%7C%20Windows-lightgrey?style=flat-square)

[Download](https://github.com/hackerslash/colloquium/releases/latest) · [How it works](#how-it-works) · [Development](#development) · [Contributing](CONTRIBUTING.md)

<img src="docs/screenshot.png" alt="Colloquium's home screen: a sidebar of spaces and connections beside an invite panel reading “Welcome home. Connect with the people you trust. No servers in the middle, just you and them.”" width="900">

</div>

---

Colloquium works like Discord — spaces, rooms, calls, screen sharing — but has no backend to trust, pay for or run. Messages, calls and files go directly between peers over WebRTC, and history lives in an encrypted SQLite database on your machine. No account, no sign-up.

## Features

- **Chat** — DMs and group rooms with replies, edits, reactions, typing indicators, Markdown, @-mentions and animated emoji.
- **Voice messages and files** — recorded clips with waveforms; attachments up to 25 MB, fetchable later if they arrived while you were offline.
- **Calls** — 1:1 and room voice/video, push-to-talk, noise suppression and a floating always-on-top call window.
- **Screen sharing** — selectable quality tiers, with native system-audio capture on macOS.
- **Watch party** — play a local video in sync with a room; a bundled ffmpeg remuxes HEVC, AC3/E-AC3/DTS/TrueHD and multi-track files on the fly, and viewers elect a new controller if the current one drops.
- **Desktop niceties** — ⌘K quick switcher, notifications with per-room mutes, drafts that survive quitting, Markdown export, interface scaling, system tray.

## How it works

There is no application server. The public [PeerJS](https://peerjs.com/) broker only introduces peers, and a TURN relay covers networks that block direct connections; after that all traffic flows peer-to-peer over WebRTC (DTLS/SRTP, so the relay only sees ciphertext).

- **Identity** — an Ed25519 keypair created on first launch, seed stored in the OS keychain. Every message is signed.
- **Storage** — local SQLite encrypted with SQLCipher, key held in the same keychain.
- **Sync** — each member tracks the highest contiguous message sequence per author, so a reconnecting peer backfills gaps.

A room is only as available as its members: if nobody holding a message is online, it can't be fetched.

## Install

Download from the [latest release](https://github.com/hackerslash/colloquium/releases/latest).

**macOS** — universal `.dmg` (Apple Silicon + Intel). Move `Colloquium.app` to `/Applications`, then run this once — the build isn't notarized, so otherwise macOS re-prompts for Screen Recording / Camera / Mic on every launch:

```sh
curl -fsSL https://raw.githubusercontent.com/hackerslash/colloquium/main/scripts/fix-macos-permissions.sh | bash
```

**Windows** — run the `.exe` (NSIS) or `.msi` installer.

## Development

Needs [Node.js](https://nodejs.org/) 22+ with [pnpm](https://pnpm.io/), [Rust](https://www.rust-lang.org/tools/install) and the [Tauri prerequisites](https://tauri.app/start/prerequisites/).

```sh
pnpm install
pnpm tauri:dev        # macOS (Windows: pnpm tauri:dev:win)

pnpm typecheck
pnpm test             # vitest
cargo test --manifest-path src-tauri/Cargo.toml
pnpm tauri build      # installers for the current platform
```

The ffmpeg/ffprobe sidecars are downloaded and checksum-verified automatically (`pnpm ffmpeg` to fetch ahead of time). CI builds them from source to stay LGPL-2.1 and small; see [THIRD-PARTY.md](THIRD-PARTY.md).

If `pnpm install` fails with `ERR_PNPM_MINIMUM_RELEASE_AGE_VIOLATION`, a global pnpm policy is blocking recent packages; the lockfile pins vetted versions, so run `pnpm install --config.minimum-release-age=0` once.

```
src/            React UI (components), domain services (peer, room, call, watchparty, db), Zustand stores
src-tauri/src/  Rust: SQLCipher database, Ed25519 identity, OS keychain, macOS system audio, tray
```

UI follows the design system in [design.md](design.md).

## Contributing

Issues and PRs are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Changes are recorded in [CHANGELOG.md](CHANGELOG.md).

## License

[MIT](LICENSE) © Md Afridi Sk. Bundled third-party components, including the LGPL-2.1 ffmpeg sidecars, are listed in [THIRD-PARTY.md](THIRD-PARTY.md).
