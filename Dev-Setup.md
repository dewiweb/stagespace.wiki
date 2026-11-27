# Developer setup — installing the environment and useful commands

Environment required to contribute to STAGESPACE: **stable Rust ≥ 1.88**,
**Node.js ≥ 24** (`.nvmrc`; identical to the CI `setup-node` version), the
**wasm32** toolchain for plugins, and the WebKitGTK/ALSA system libs for
Tauri.

## 1. System dependencies

### Linux (Debian/Ubuntu/Mint)

```bash
sudo apt update
sudo apt install -y rustup \
  libwebkit2gtk-4.1-dev libgtk-3-dev libayatana-appindicator3-dev \
  librsvg2-dev libasound2-dev patchelf build-essential pkg-config libssl-dev
```

- `libwebkit2gtk-4.1-dev` + `libgtk-3-dev` + appindicator + rsvg: Tauri/WebKitGTK
- `libasound2-dev`: native audio capture (`cpal`/`alsa-sys`)
- `patchelf`: AppImage bundling

### macOS / Windows

- macOS: Xcode CLT is enough (`xcode-select --install`) — no additional
  system deps
- Windows: MSVC Build Tools + WebView2 (preinstalled on Windows 10/11)

## 2. Rust

```bash
# via the apt package (recommended on Mint/Ubuntu) — or https://rustup.rs
rustup toolchain install stable
rustup default stable
rustup target add wasm32-unknown-unknown   # required to build plugins
```

## 3. Node.js

`apt` only ships Node 18 — too old. Via **nvm**:

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
nvm install 24 && nvm alias default 24
```

## 4. npm dependencies

```bash
cd tauri-app/frontend && npm install   # app (React/Vite)
cd .. && npm install                 # local @tauri-apps/cli (3 packages)
```

---

## 5. Launching the app

```bash
# Frontend only (browser, mocked IPC)
cd tauri-app/frontend && npm run dev          # → http://localhost:5173

# Full app (webview + Rust backend + real IPC)
cd tauri-app && npm run dev                   # = tauri dev (auto-launches vite)
```

`cargo tauri dev` also works if `tauri-cli` is installed globally,
but the local npm is the supported path (`tauri-app/package.json`).

## 6. Build & test per component

### rust-engines (core lib: engines, runtime, compiler, WASM plugins)

```bash
cd rust-engines
cargo build
cargo test --lib                              # full suite (606 tests)
cargo test --lib plugin                       # WASM plugin host only
cargo clippy --all-targets -- -D warnings
cargo fmt -- --check
```

### Tauri backend

```bash
cd tauri-app/src-tauri
cargo build && cargo test --lib
cargo clippy --all-targets -- -D warnings
cargo fmt -- --check

# Workflow testing CLI
cargo build --bin stagespace-cli
cargo clippy --bin stagespace-cli -- -D warnings
bash tests/e2e_cli_test.sh                    # E2E tests (~100 assertions)
```

### Frontend

```bash
cd tauri-app/frontend
npm run dev            # Vite server
npm test               # vitest (633 tests)
npm run lint
npx tsc -b             # typecheck (--noEmit is vacuous on this tsconfig)
npm run build          # tsc -b && vite build
npm run contracts      # regenerates TS types from Rust (ts-rs)
```

### Plugins (SDK + examples)

```bash
# SDK + stagespace-pack CLI
cd plugin-sdk && cargo build --features packer

# Build an example plugin
cd plugin-examples/lemniscate
cargo build --release --target wasm32-unknown-unknown
../../plugin-sdk/target/debug/stagespace-pack manifest.json \
    target/wasm32-unknown-unknown/release/lemniscate.wasm -o lemniscate.ssx
```

Full details: **[Plugins](Plugins)** page.

## 7. Full pre-commit verification

```bash
cd rust-engines && cargo test --lib && cargo clippy --all-targets -- -D warnings && cargo fmt -- --check
cd ../tauri-app/src-tauri && cargo test --lib && cargo clippy --all-targets -- -D warnings && cargo fmt -- --check
cd ../frontend && npm run lint && npm test && npx tsc -b && npm run build
```

The CI (`.github/workflows/ci.yml`) replays exactly these three blocks + the
CLI E2E tests, and checks that the committed ts-rs contracts haven't
drifted — after any edit to a `#[derive(TS)]` type, run `npm run contracts`.

## 8. Conventions to know

- Rust: `Result<T, StagespaceError>`, no `unwrap()` outside tests,
  locks via `unwrap_or_else(|e| e.into_inner())`
- Frontend: `safeInvoke` (not raw `invoke`), Zustand slices, no
  `console.log` — see `AGENTS.md` at the repo root
- Generated TS contracts in `frontend/src/types/generated/` — never
  edited by hand

## References

- [`AGENTS.md`](https://github.com/dewiweb/stagespace/blob/main/AGENTS.md) —
  conventions, layout, live safety
- [`CONTRIBUTING.md`](https://github.com/dewiweb/stagespace/blob/main/CONTRIBUTING.md)
- **[Plugins](Plugins)** page — developing custom `.ssx` nodes
