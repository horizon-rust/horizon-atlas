# Horizon Atlas

**A crisp minimap, a persistent world map of everywhere you've been, and waypoints on both.**
A native mod for [Horizon](https://playhorizon.dev) (Minecraft: Java Edition 26.4.1 in Rust), inspired by Xaero's Minimap and World Map.

![Atlas in the game: the minimap in the corner and waypoints floating over the land](docs/images/hero.jpg)

## Features

### Minimap

Drawn at your screen's native resolution so every block stays sharp. It scrolls smoothly, rotates with you (or locks north), and scales with your window. Height steps render as subtle contour lines so cliffs and hills read at a glance.

Entities appear as diamonds — yellow for mobs, white for players, red for dropped items, and purple for everything else — fading the further they are above or below you. **Hold Tab** to show mob faces, player faces, and item icons.

<p align="center"><img src="docs/images/minimap-tab.png" width="640" alt="The minimap with dots, and with mob faces while Tab is held"></p>

### World map & map modes

Press **M** to open the full-screen world map. It records everywhere you have explored, saved per world, server, and dimension. Drag to pan, scroll to zoom, and press **B** over any spot to create a waypoint there. Use the dimension button to view another dimension's map from anywhere (the Nether is centred where you would be there), and read the cursor's converted Overworld/Nether coordinates directly on screen.

![The world map](docs/images/world-map.jpg)

Both maps share three modes, each with its own saved map:

- **Auto**: surface in the open; caves underground, under a roof, or in the Nether.
- **Cave**: always a cross-section around your current height.
- **Layer**: a horizontal slice at any height you choose.

![Cave mode on the world map](docs/images/cave-mode.jpg)

### Waypoints

Press **B** to place a waypoint where you stand, or **H** for a temporary one. Waypoints appear on both maps and in the world as a coloured square with their letter, name, and distance when you look at them.

Press **U** to open the waypoint screen with sets, search filtering, Add/Edit, Teleport (**T**, for operators), Share, Enable/Disable, Delete, and Enable All / Disable All. Dying creates a deathpoint that clears automatically when you reach it. With **Overworld Waypoints in Nether** enabled, Overworld waypoints appear in the Nether at 1/8 scale, and waypoints created in the Nether are saved to the Overworld.

![The waypoint screen](docs/images/waypoints.jpg)

### Settings & overlays

Press **Y** to open settings: over 90 options organized into searchable pages.

| | |
|---|---|
| ![The settings menu](docs/images/settings.jpg) | ![A settings page](docs/images/settings-page.jpg) |

- **View**: size, shape, zoom, opacity, lighting, frame style and colour, enlarged minimap (hold **Z**).
- **Block map**: colour mode, cave mode, slopes, transparency, grass, flowers, leaves.
- **Entity radar**: categories, dot size, icons, names, height limit, depth fade, player cross or arrow.
- **Overlays**: chunk grid, light overlay, slime chunks, portal highlights (Nether portals, End portals, gateways), server view distance, and new/old chunks (red for newly generated, green for loaded from server saves, detected from server chunk palettes).
- **Information**: coordinates, biome, time, facing, dimension, chunk, light, and weather lines.
- **Waypoints**: scales, opacity, render distance, deathpoints, and compass.

## Installing

### Via Horizon Launcher (recommended)

1. Open the **Horizon Launcher** (or browse [playhorizon.dev/mods](https://playhorizon.dev/mods)).
2. Go to the **Mods** page for your instance and search for **Atlas**.
3. Click **Install**, enable it, and let the launcher build the native mod for your instance.

### Manual `.hmod` install

1. Download the latest `.hmod` package from [Releases](https://github.com/horizon-rust/horizon-atlas/releases).
2. Place the `.hmod` file into your instance's `horizon-native-mods/` folder (open the game folder from the launcher's instance menu).
3. Enable the mod in the launcher (or add `mod.atlas:true` to `horizon-mods.txt`) and launch so the launcher compiles it against your Horizon build.

> [!NOTE]
> Disable Horizon's built-in Minimap if enabled so you don't see two minimaps at once. Because Atlas is a native mod that reads world internals directly, it targets a pinned Horizon revision (see `compatibility.json` and `mixins/atlas/horizon-mixin.toml`) and a newer Horizon build may require an updated release.

### Saved data

Atlas stores all of its data in `horizon-mods/.horizon-mod-data/atlas/` inside your game folder: `settings.txt`, per-world/server waypoints and seeds, and explored maps in `maps/<world>/<dimension>/<layer>/`.

## Usage, Controls & Commands

### Keybinds

| Key | Action |
|---|---|
| **M** | Open / close world map |
| **B** | New waypoint (under cursor on the world map) |
| **U** | Waypoint screen |
| **H** | Temporary waypoint |
| **Y** | Settings |
| **Z** | Enlarged minimap |
| **[** / **]** | Zoom minimap in / out |
| **Tab** | Show mob faces, player faces, and item icons on minimap |

All keys except **Tab** can be rebound in **Options > Mods > Atlas**.

### Chat commands

Use `/atlas <setting> <value>` to set any option directly, or `/atlas help` to list all available settings:

```text
/atlas size 30           # Minimap size (% of window height)
/atlas zoom 2            # Blocks per minimap pixel
/atlas mode layer 40     # Map mode: auto | cave | layer [height]
/atlas seed <seed>       # World seed for slime chunks (servers don't send it)
```

## Building from source

Install `cargo-horizon-mod` from the Horizon SDK if you are developing Horizon mods:

```sh
cargo install --locked --git https://github.com/horizon-rust/horizon cargo-horizon-mod
```

Atlas uses the Horizon launcher's pinned Rust toolchain and Horizon source checkout:

```sh
L=~/.local/share/horizon-launcher
export PATH=$L/rust/1.99.1-x86_64-unknown-linux-gnu/bin:$PATH CARGO_HOME=$L/cargo

cargo test --offline                # Run the pure-Rust core logic tests
tools/check.sh                      # Apply the mixin bundle to Horizon and type-check
python3 tools/package.py --install  # Package and install into the launcher's native mods folder
tools/build-game.sh && tools/play.sh # Build and run an Atlas-only offscreen test game (drive via tools/ctl.sh)
```

### Repository layout

- `mixins/atlas/core.rs` — core mod logic (`std` only) and unit tests.
- `mixins/atlas/bridge.rs` — Horizon game integration (chunk scans, map textures, entities, rendering).
- `mixins/atlas/*.rs` — hook adapters.
- `mixins/atlas/horizon-mixin.toml` — mixin injection manifest.
- `compatibility.json` — pinned Horizon and `horizon-mixins` revisions.

## Credits

- Based on [Waypoints](https://github.com/Nirokx/horizon-waypoints) by Nirokx (MIT).
- Map column scanning follows Horizon's minimap (MIT).
- Portal highlights, new/old chunks (palette check first published by etianl's Trouser-Streak), dimension switching, view distance square, Overworld waypoints in the Nether, and Disable All are inspired by [XaeroPlus](https://github.com/rfresh2/XaeroPlus) by rfresh2 (MIT), written from scratch for Atlas.
- Inspired by the look of Xaero's Minimap and World Map; Atlas contains no code or art from them and is not affiliated with them.

## License & Links

Licensed under the [MIT License](LICENSE).

- [Horizon Website](https://playhorizon.dev)
- [Horizon Mods Registry](https://playhorizon.dev/mods)
- [Horizon on GitHub](https://github.com/horizon-rust/horizon)
- [Horizon Atlas Releases](https://github.com/horizon-rust/horizon-atlas/releases)
