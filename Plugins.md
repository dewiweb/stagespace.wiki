# WASM Plugins — extend STAGESPACE without recompiling

STAGESPACE supports **custom nodes** written in Rust (or any language
compiling to `wasm32-unknown-unknown`), packaged as `.ssx` bundles and
hot-loaded — the graph, cues and `.hfg` format are unchanged. The shipped
host (`stagespace-engines` **0.5.2**) implements **ABI v2**.

```
Rust code → wasm32 → stagespace-pack → my_plugin.ssx → plugins folder → Plugin node
```

## Concepts

A plugin is a **sandboxed** WebAssembly module (wasmtime, no WASI,
zero imports) implementing the same pure `f(t)` function as the
native engines. It appears in the palette under the **Plugins** category and
is used via the `Plugin` node (`params.plugin_id` = the manifest `id`).

Three **kinds**, depending on the node's role in the graph:

| `kind` | Inputs | Role | Native equivalent |
|--------|---------|------|------------------|
| `engine` | `input` (Objects) + `duration` | `f(t)` trajectory source | `Circular`, `Spiral`… |
| `modifier` | 1 trajectory (`input`) | wraps the upstream | `Scale`, `Offset`… |
| `composite` | 2 trajectories (`input_a`/`input_b`) | combines two upstreams | `Mix`… |

Upstreams are passed to the guest via a memory buffer
(`plugin_inputs_ptr`, ABI v2) — no host-callback, the plugin stays
import-free.

### Security / real time

The plugin runs in the 60 FPS loop — host-side guardrails:

- **Fuel**: ~100k instructions per call — an infinite loop traps
  instead of freezing the runtime
- **Trap** (panic, OOB, fuel exhausted) → `(0,0,0)` position for the frame,
  error logged once — never propagates to the worker
- **Bounded memory**: 32 MiB max, limited `memory.grow`,
  memory64/shared modules rejected at load
- **No system access**: any module declaring an import is refused
- **Zip caps**: `.ssx` ≤ 64 MB, `manifest.json` ≤ 256 KB,
  `module.wasm` ≤ 16 MB
- **Bounded params**: params JSON ≤ 64 KB per call; 256 files
  max per folder scan

---

## Installing a plugin

Two paths:

- **+ Import .ssx…** in the Node Editor palette — file dialog →
  bundle validation **before** copying to the plugins folder + rescan
  (`import_plugin`); invalid bundle or already-installed `id` → refused,
  no residue in the folder
- **Manual**: drop the `.ssx` into the plugins folder then **↻ Rescan**
  in the palette (`reload_plugins`)

| OS | Path |
|----|--------|
| Linux | `~/.local/share/com.stagespace.studio/plugins/` |
| macOS | `~/Library/Application Support/com.stagespace.studio/plugins/` |
| Windows | `%APPDATA%/com.stagespace.studio/plugins/` |

The scan is non-destructive: a deleted `.ssx`
unregisters its plugin; two files with the same `id` → reported
error (alphabetical first-wins). Already-compiled moves keep
their plugin version — a rescan only affects future
compilations.

---

## Developing a plugin

The repo ships the **`plugin-sdk/`** crate (guest SDK +
`stagespace-pack` CLI) and three examples in **`plugin-examples/`**.

### 1. Create the crate

```toml
# Cargo.toml
[lib]
crate-type = ["cdylib"]

[dependencies]
stagespace-plugin-sdk = { path = "../plugin-sdk" }
serde_json = "1.0"

[profile.release]
lto = true
opt-level = "s"
panic = "abort"
```

### 2. Write the function

**Engine** (`f(t)` source) — `stagespace_plugin!` macro:

```rust
use stagespace_plugin_sdk::{get_f64, stagespace_plugin};

/// t = time (s), i = object index, n = n_objects, d = graph duration.
/// params = the node's params JSON (manifest params + plugin_id).
fn position(t: f64, i: usize, n: usize, d: f64, params: &serde_json::Value) -> (f64, f64, f64) {
    let radius = get_f64(params, "radius", 1.0);
    let phase = 2.0 * std::f64::consts::PI * (t / d.max(f64::EPSILON) + i as f64 / n.max(1) as f64);
    (radius * phase.cos(), 0.0, radius * phase.sin())
}

stagespace_plugin!(position);
```

**Modifier** (ABI v2) — receives the upstream position,
`stagespace_plugin_modifier!` macro:

```rust
fn position(t: f64, i: usize, n: usize, d: f64, params: &serde_json::Value,
            input: (f64, f64, f64)) -> (f64, f64, f64) {
    let amp = get_f64(params, "amp", 0.2);
    (input.0 + amp * t.cos(), input.1, input.2 + amp * t.sin())
}
stagespace_plugin_modifier!(position);
```

**Composite** (ABI v2) — two upstreams `a`/`b`,
`stagespace_plugin_composite!` macro (see `plugin-examples/morph`).

SDK helpers: `get_f64` / `get_bool` / `get_str` — always provide a
default (params may be absent: old graphs, unset value).

### 3. The manifest

```json
{
  "id": "mon-plugin",
  "name": "Mon Plugin",
  "version": "1.0.0",
  "author": "...",
  "abi_version": 1,
  "kind": "engine",
  "category": "Plugins",
  "description": "…",
  "params": [
    { "key": "scale", "type": "number", "default": 1.0, "min": 0.1, "max": 10, "label": "Scale", "live": true }
  ],
  "capabilities": []
}
```

- `abi_version`: `1` for `engine`, `2` required for `modifier`/`composite`
- `params[]`: types `number`, `boolean`, `enum`, `vec3`, `text`, `string` —
  automatically rendered by the UI params panel; the `live`
  flag exists in the contract but isn't consumed by the UI currently
- The node's **ports** are derived from the `kind`, not declared in the
  manifest: `input`+`duration` (engine), `input` (modifier),
  `input_a`/`input_b` (composite). The `ports` field present in the
  repo's example manifests is ignored by the loader.
- `capabilities`: deny by default — reserved (`audio`, `osc_in` future)

### 4. Build + package

```bash
rustup target add wasm32-unknown-unknown   # once
cargo build --release --target wasm32-unknown-unknown

cargo run --release --features packer --bin stagespace-pack --manifest-path plugin-sdk/Cargo.toml -- \
    manifest.json target/wasm32-unknown-unknown/release/mon_plugin.wasm \
    -o mon_plugin.ssx
```

An `.ssx` is a zip: `manifest.json` + `module.wasm` (required),
`icon.svg` + `README.md` (optional, reserved — neither is read by the
host yet; the icon isn't displayed in the palette). `stagespace-pack
--check manifest.json` validates a manifest without packaging.

### 5. Test

Drop the `.ssx` into the plugins folder, Rescan, then in a
sub-graph:

```
Objects → Plugin { plugin_id: "mon-plugin", … } → Output
Duration ─────────────────────────────────────────┘
```

## Rules of a good plugin

- **Deterministic**: same inputs → same output (the runtime samples
  in parallel)
- **No mutable global state** beyond the ABI buffers
- **Fast**: called at 60 FPS × n_objects — > ~100k instructions = killed
  by fuel
- **Finite returns**: `NaN`/`inf` → converted to `(0,0,0)` by the host,
  but it's a bug
- **Robust params**: systematic defaults via `get_f64`/`get_bool`/`get_str`

## Provided examples

| Plugin | Kind | Demonstrates |
|--------|------|----------|
| `lemniscate` | engine | complete SDK→wasm→`.ssx` pipeline, live params |
| `wobble` | modifier | reading the upstream via `plugin_inputs_ptr` |
| `morph` | composite | blending 2 trajectories (A/B ports) |

## Current limitations

- No host functions (`log`, `audio`, `osc_in`) — `capabilities` reserved
- No hot-reload during playback (active moves keep their
  compiled snapshot)
- No marketplace or bundle signing — only install plugins
  you trust

## References

- Full spec: [`docs/PLUGINS_WASM.md`](https://github.com/dewiweb/stagespace/blob/main/docs/PLUGINS_WASM.md)
- SDK: [`plugin-sdk/`](https://github.com/dewiweb/stagespace/tree/main/plugin-sdk)
- Examples: [`plugin-examples/`](https://github.com/dewiweb/stagespace/tree/main/plugin-examples)
- Host: [`rust-engines/src/plugins/`](https://github.com/dewiweb/stagespace/tree/main/rust-engines/src/plugins)
