# Effortless Building (Hub)

A native mod for [Horizon](https://playhorizon.dev) (Minecraft: Java Edition 26.3 in Rust), built for Horizon Nightly 2026-12-06 (`11cd443`), mod API 0.2. Mod id: `effortless_hub`, version 0.2.1-hub.1.

A fork of [Effortless Building](https://playhorizon.dev/mods/effortless) 0.2.1 by **gbmungunshagai-png** ([source](https://github.com/gbmungunshagai-png/horizon-effortless-building)), itself a port of [Effortless Building](https://github.com/Requios/effortless-building) by **Requios** (LGPL). All credit for the design, behaviour and textures goes to them; if you don't play on the Hub server, install the original.

Changes from 0.2.1:
- id and asset namespace `effortless` → `effortless_hub` (the registry id belongs to the original);
- pinned to Horizon 11cd443.

No behaviour changes. On the Hub server the separate mod `perkgate_effortless` opens its build modes with a progression perk.

Build modes from the radial menu (hold **Left Alt**), Mirror, Array and Radial Mirror modifiers (**keypad +**), quick replace, undo/redo (**Ctrl+Z / Ctrl+Y**).

## What it does and doesn't do
- **Network:** no connections of its own. Where you may run `/setblock`, it places blocks with commands, as the original does.
- **Files:** none besides the game's own settings.
- No telemetry, no downloads, nothing started.

LGPL-2.1-only, as the original; the original's licence and the textures' licence note travel inside the archive (`LICENSE`, `LICENSE-EffortlessBuilding.txt`, `NOTICE.md`, `FORK.md`).

## Layout

- `mod/`: the package's source. `cargo horizon-mod build` in `mod/` makes `target/horizon-mod/effortless_hub.hmod`, byte for byte the file in the release.
- `FORK.md`: what this fork changes, and the original's credits.

## Install

From the release page: put `effortless_hub-0.2.1-hub.1.hmod` in your instance's `horizon-native-mods` folder, enable it in `horizon-mods.txt` (`mod.effortless_hub:true`) and build with the Horizon Launcher:

```sh
horizon-launcher native-build --instance <instance> --version nightly-2026-12-06-11cd443 --trust-native-code
```

Native mods run unsandboxed, with your account's permissions: read the source first.

## Build

```sh
cd mod
horizon-launcher native-lock .   # only if Cargo.lock is missing
cargo horizon-mod build
```

## Licence

LGPL-2.1-only, see `LICENSE`.
