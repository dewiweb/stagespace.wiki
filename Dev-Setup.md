# Setup développeur — installer l'environnement et les commandes utiles

Environnement requis pour contribuer à STAGESPACE : **Rust stable ≥ 1.88**,
**Node.js ≥ 22.12** (puppeteer l'exige pour les e2e ; le strict minimum CI
est 20), la toolchain **wasm32** pour les plugins, et les libs système
WebKitGTK/ALSA pour Tauri.

## 1. Dépendances système

### Linux (Debian/Ubuntu/Mint)

```bash
sudo apt update
sudo apt install -y rustup \
  libwebkit2gtk-4.1-dev libgtk-3-dev libayatana-appindicator3-dev \
  librsvg2-dev libasound2-dev patchelf build-essential pkg-config libssl-dev
```

- `libwebkit2gtk-4.1-dev` + `libgtk-3-dev` + appindicator + rsvg : Tauri/WebKitGTK
- `libasound2-dev` : capture audio native (`cpal`/`alsa-sys`)
- `patchelf` : bundling AppImage

### macOS / Windows

- macOS : Xcode CLT suffit (`xcode-select --install`) — pas de deps système
  supplémentaires
- Windows : MSVC Build Tools + WebView2 (préinstallé sur Windows 10/11)

## 2. Rust

```bash
# via le paquet apt (recommandé sur Mint/Ubuntu) — ou https://rustup.rs
rustup toolchain install stable
rustup default stable
rustup target add wasm32-unknown-unknown   # requis pour builder les plugins
```

## 3. Node.js

L'`apt` ne fournit que Node 18 — trop vieux. Via **nvm** :

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
nvm install 22 && nvm alias default 22
```

## 4. Dépendances npm

```bash
cd tauri-app/frontend && npm install   # app (React/Vite)
cd .. && npm install                 # @tauri-apps/cli local (3 paquets)
```

---

## 5. Lancer l'app

```bash
# Frontend seul (navigateur, IPC mocké)
cd tauri-app/frontend && npm run dev          # → http://localhost:5173

# App complète (webview + backend Rust + vraie IPC)
cd tauri-app && npm run dev                   # = tauri dev (auto-lance vite)
```

`cargo tauri dev` fonctionne aussi si `tauri-cli` est installé globalement,
mais le npm local est le chemin supporté (`tauri-app/package.json`).

## 6. Build & test par composant

### rust-engines (lib cœur : engines, runtime, compiler, plugins WASM)

```bash
cd rust-engines
cargo build
cargo test --lib                              # suite complète (~520 tests)
cargo test --lib plugin                       # host plugins WASM uniquement
cargo clippy --all-targets -- -D warnings
cargo fmt -- --check
```

### Backend Tauri

```bash
cd tauri-app/src-tauri
cargo build && cargo test --lib
cargo clippy --all-targets -- -D warnings
cargo fmt -- --check

# CLI de test des workflows
cargo build --bin stagespace-cli
bash tests/e2e_cli_test.sh                    # tests E2E (~125)
```

### Frontend

```bash
cd tauri-app/frontend
npm run dev            # serveur Vite
npm test               # vitest (~400 tests)
npm run lint
npx tsc -b             # typecheck (le --noEmit est vacuous sur ce tsconfig)
npm run build          # tsc -b && vite build
npm run contracts      # régénère les types TS depuis Rust (ts-rs)
```

### Plugins (SDK + exemples)

```bash
# SDK + CLI stagespace-pack
cd plugin-sdk && cargo build --features packer

# Builder un plugin exemple
cd plugin-examples/lemniscate
cargo build --release --target wasm32-unknown-unknown
../../plugin-sdk/target/debug/stagespace-pack manifest.json \
    target/wasm32-unknown-unknown/release/lemniscate.wasm -o lemniscate.ssx
```

Détails complets : page **[Plugins](Plugins)**.

## 7. Vérification complète avant commit

```bash
cd rust-engines && cargo test --lib && cargo clippy --all-targets -- -D warnings && cargo fmt -- --check
cd ../tauri-app/src-tauri && cargo test --lib && cargo clippy --all-targets -- -D warnings && cargo fmt -- --check
cd ../frontend && npm run lint && npm test && npx tsc -b && npm run build
```

La CI (`.github/workflows/ci.yml`) rejoue exactement ces trois blocs + les
tests E2E CLI, et vérifie que les contrats ts-rs commités ne dérivent pas —
après toute modif d'un type `#[derive(TS)]`, lancer `npm run contracts`.

## 8. Conventions à connaître

- Rust : `Result<T, StagespaceError>`, pas de `unwrap()` hors tests,
  locks via `unwrap_or_else(|e| e.into_inner())`
- Frontend : `safeInvoke` (pas `invoke` brut), slices Zustand, pas de
  `console.log` — voir `AGENTS.md` à la racine du repo
- Contrats TS générés dans `frontend/src/types/generated/` — jamais édités
  à la main

## Références

- [`AGENTS.md`](https://github.com/dewiweb/stagespace/blob/main/AGENTS.md) —
  conventions, layout, sécurité live
- [`CONTRIBUTING.md`](https://github.com/dewiweb/stagespace/blob/main/CONTRIBUTING.md)
- Page **[Plugins](Plugins)** — développer des nodes custom `.ssx`
