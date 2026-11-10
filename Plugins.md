# Plugins WASM — étendre STAGESPACE sans recompiler

STAGESPACE supporte des **nodes custom** écrits en Rust (ou tout langage
compilant vers `wasm32-unknown-unknown`), packagés en bundles `.ssx` et
chargés à chaud — le graphe, les cues et le format `.hfg` restent inchangés.

```
code Rust → wasm32 → stagespace-pack → mon_plugin.ssx → dossier plugins → node Plugin
```

## Concepts

Un plugin est un module WebAssembly **sandboxé** (wasmtime, pas de WASI,
zéro import) qui implémente la même fonction pure `f(t)` que les moteurs
natifs. Il apparaît dans la palette sous la catégorie **Plugins** et
s'utilise via le node `Plugin` (`params.plugin_id` = l'`id` du manifeste).

Trois **kinds**, selon le rôle du node dans le graphe :

| `kind` | Entrées | Rôle | Équivalent natif |
|--------|---------|------|------------------|
| `engine` | `input` (Objects) + `duration` | source de trajectoire `f(t)` | `Circular`, `Spiral`… |
| `modifier` | 1 trajectoire (`input`) | wrap l'upstream | `Scale`, `Offset`… |
| `composite` | 2 trajectoires (`input_a`/`input_b`) | combine deux upstreams | `Mix`… |

Les upstreams sont passés au guest via un buffer mémoire
(`plugin_inputs_ptr`, ABI v2) — aucun host-callback, le plugin reste sans
imports.

### Sécurité / temps réel

Le plugin tourne dans la boucle 60 FPS — garde-fous côté host :

- **Fuel** : ~100k instructions par appel — une boucle infinie trap au
  lieu de geler le runtime
- **Trap** (panic, OOB, fuel épuisé) → position `(0,0,0)` pour la frame,
  erreur loguée une fois — jamais de propagation au worker
- **Mémoire bornée** : 32 MiB max, `memory.grow` limité, modules
  memory64/shared rejetés au load
- **Aucun accès système** : tout module déclarant un import est refusé
- **Caps zip** : `.ssx` ≤ 64 MB, `manifest.json` ≤ 256 KB,
  `module.wasm` ≤ 16 MB
- **Params bornés** : JSON de params ≤ 64 KB par appel ; 256 fichiers
  max par scan du dossier

---

## Installer un plugin

Deux chemins :

- **+ Import .ssx…** dans la palette du Node Editor — file dialog →
  validation du bundle **avant** copie dans le dossier plugins + rescan
  (`import_plugin`) ; bundle invalide ou `id` déjà installé → refus, aucun
  reliquat dans le dossier
- **Manuel** : déposer le `.ssx` dans le dossier plugins puis **↻ Rescan**
  dans la palette (`reload_plugins`)

| OS | Chemin |
|----|--------|
| Linux | `~/.local/share/com.stagespace.studio/plugins/` |
| macOS | `~/Library/Application Support/com.stagespace.studio/plugins/` |
| Windows | `%APPDATA%/com.stagespace.studio/plugins/` |

Le scan est non destructif : un `.ssx` supprimé
désenregistre son plugin, deux fichiers avec le même `id` → erreur
rapportée (first-wins alphabétique). Les moves déjà compilés gardent
leur version du plugin — un rescan n'affecte que les compilations
futures.

---

## Développer un plugin

Le repo fournit le crate **`plugin-sdk/`** (SDK invité + CLI
`stagespace-pack`) et trois exemples dans **`plugin-examples/`**.

### 1. Créer le crate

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

### 2. Écrire la fonction

**Engine** (source `f(t)`) — macro `stagespace_plugin!` :

```rust
use stagespace_plugin_sdk::{get_f64, stagespace_plugin};

/// t = temps (s), i = index objet, n = n_objects, d = duration du graphe.
/// params = JSON des params du node (ceux du manifeste + plugin_id).
fn position(t: f64, i: usize, n: usize, d: f64, params: &serde_json::Value) -> (f64, f64, f64) {
    let radius = get_f64(params, "radius", 1.0);
    let phase = 2.0 * std::f64::consts::PI * (t / d.max(f64::EPSILON) + i as f64 / n.max(1) as f64);
    (radius * phase.cos(), 0.0, radius * phase.sin())
}

stagespace_plugin!(position);
```

**Modifier** (ABI v2) — reçoit la position upstream, macro
`stagespace_plugin_modifier!` :

```rust
fn position(t: f64, i: usize, n: usize, d: f64, params: &serde_json::Value,
            input: (f64, f64, f64)) -> (f64, f64, f64) {
    let amp = get_f64(params, "amp", 0.2);
    (input.0 + amp * t.cos(), input.1, input.2 + amp * t.sin())
}
stagespace_plugin_modifier!(position);
```

**Composite** (ABI v2) — deux upstreams `a`/`b`, macro
`stagespace_plugin_composite!` (voir `plugin-examples/morph`).

Helpers SDK : `get_f64` / `get_bool` / `get_str` — toujours fournir un
défaut (les params peuvent être absents : vieux graphes, valeur non
saisie).

### 3. Le manifeste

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

- `abi_version` : `1` pour `engine`, `2` requis pour `modifier`/`composite`
- `params[]` : types `number`, `boolean`, `enum`, `vec3`, `text`, `string` —
  rendus automatiquement par le panneau de params de l'UI ; le flag `live`
  existe dans le contrat mais n'est pas consommé par l'UI actuellement
- Les **ports** du node sont dérivés du `kind`, pas déclarés dans le
  manifeste : `input`+`duration` (engine), `input` (modifier),
  `input_a`/`input_b` (composite). Le champ `ports` présent dans les
  manifestes d'exemple du repo est ignoré par le loader.
- `capabilities` : deny par défaut — réservé (`audio`, `osc_in` futurs)

### 4. Builder + packager

```bash
rustup target add wasm32-unknown-unknown   # une fois
cargo build --release --target wasm32-unknown-unknown

cargo run --release --features packer --bin stagespace-pack --manifest-path plugin-sdk/Cargo.toml -- \
    manifest.json target/wasm32-unknown-unknown/release/mon_plugin.wasm \
    -o mon_plugin.ssx
```

Un `.ssx` est un zip : `manifest.json` + `module.wasm` (obligatoires),
`icon.svg` + `README.md` (optionnels — l'icône n'est pas encore affichée
dans la palette). `stagespace-pack --check manifest.json` valide un
manifeste sans packager.

### 5. Tester

Déposer le `.ssx` dans le dossier plugins, Rescan, puis dans un
sub-graph :

```
Objects → Plugin { plugin_id: "mon-plugin", … } → Output
Duration ─────────────────────────────────────────┘
```

## Règles d'un bon plugin

- **Déterministe** : mêmes entrées → même sortie (le runtime échantillonne
  en parallèle)
- **Pas d'état mutable global** au-delà des buffers ABI
- **Rapide** : appelé à 60 FPS × n_objects — > ~100k instructions = tué
  par le fuel
- **Retours finis** : `NaN`/`inf` → convertis en `(0,0,0)` par l'host,
  mais c'est un bug
- **Params robustes** : défauts systématiques via `get_f64`/`get_bool`/`get_str`

## Exemples fournis

| Plugin | Kind | Démontre |
|--------|------|----------|
| `lemniscate` | engine | pipeline complet SDK→wasm→`.ssx`, params live |
| `wobble` | modifier | lecture de l'upstream via `plugin_inputs_ptr` |
| `morph` | composite | blend de 2 trajectoires (ports A/B) |

## Limites actuelles

- Pas de host functions (`log`, `audio`, `osc_in`) — `capabilities` réservé
- Pas de hot-reload pendant le playback (les moves actifs gardent leur
  snapshot compilé)
- Pas de marketplace ni signature de bundles — n'installez que des
  plugins de confiance

## Références

- Spec complète : [`docs/PLUGINS_WASM.md`](https://github.com/dewiweb/stagespace/blob/main/docs/PLUGINS_WASM.md)
- SDK : [`plugin-sdk/`](https://github.com/dewiweb/stagespace/tree/main/plugin-sdk)
- Exemples : [`plugin-examples/`](https://github.com/dewiweb/stagespace/tree/main/plugin-examples)
- Host : [`rust-engines/src/plugins/`](https://github.com/dewiweb/stagespace/tree/main/rust-engines/src/plugins)
