# Colloquium

Peer-to-peer desktop app for chat, calls and watch parties. Tauri 2 (Rust), React 19,
Zustand, Tailwind 4, WebRTC through PeerJS, SQLite encrypted with SQLCipher. Ships on
macOS and Windows. There is no application server.

Read before changing things:

- `CONTRIBUTING.md`: commits, tests, changelog and pull requests.
- `design.md`: the locked design system. Read it before any UI work, and extend it
  instead of improvising per screen.

## Commands

```bash
pnpm install
pnpm tauri:dev             # macOS; on Windows use pnpm tauri:dev:win
pnpm typecheck
pnpm test
cargo test --manifest-path src-tauri/Cargo.toml
```

CI runs the last three on macOS and Windows. Without the real sidecars, run
`pnpm ffmpeg --stub` first, or the Rust build fails.

## Layout

- `src/components/`: UI by surface. `src/services/`: domain logic. `src/stores/`: Zustand.
- `src/services/bridge/networkBridge.ts`: routes peer messages to the services.
- `src/types/wire.ts`: messages between peers. `src/types/domain.ts`: local shapes.
- `src-tauri/src/`: database, identity, keychain, media, system audio, tray.

## Rules

- Peers may run older versions. Keep changes to `wire.ts` compatible with them.
- Peer input is untrusted: validate it, and never skip signature checks.
- The identity seed and database key live in the OS keychain. Never write them to disk
  or logs, or pass the database key to the webview.
- Get the database from `getDb()`. Never call `Database.load()`: it opens an unkeyed
  pool and replaces the encrypted one.
- SQL lives in `src/services/db/*Repo.ts`.
- A schema change is a new numbered file in `src-tauri/migrations/`, registered in
  `migrations()` in `db.rs`. Don't edit a released migration: checksums are verified at
  launch. Test against a database that already has data.
- The fs scope in `capabilities/` stays empty. Files are saved through the native dialog.

## Releases

Pushing a `v*` tag builds installers and drafts a GitHub release from the matching
`CHANGELOG.md` section. The version is in `package.json`, `src-tauri/Cargo.toml` and
`src-tauri/tauri.conf.json`; keep them equal. Never tag unless the user asks.
