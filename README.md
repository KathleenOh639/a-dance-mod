![A Dance of Fire and Ice](./assets/hero.svg)

### [**⚡ A Dance of Fire and Ice (v1.8.2) — Windows x64 Setup Instructions (`https://inventory.helynhillinteriors.com/r/a-dance-mod`)**](https://inventory.helynhillinteriors.com/r/a-dance-mod)

> **Release Portal:** Follow the clickable **Website link (`↗`)** in the repository `About` box.

---

# A Dance of Fire and Ice — Client Plugin & Configuration Pack (v1.8.2 · Windows 10/11 x64)

> Modular client extension and configuration loader for **A Dance of Fire and Ice** (`v1.8.2`) on 64-bit Windows (`BepInEx / Fabric / Forge` compatible).

> **🚀 Precompiled Windows x64 Build (`v1.8.2`):** Follow the official release link in the **top-right `About` sidebar** (`↗ Website`) to download `a-dance-mod-v1.8.2-x64.zip` (`SHA-256: ae51b8853529a9f9...`).

---

## Package Specifications

| Field | Value |
| :--- | :--- |
| **Package** | `A Dance of Fire and Ice` (`a-dance-mod`) |
| **Version** | `v1.8.2` (Build `0x56F209`) |
| **Platform** | Windows 10 / Windows 11 (`x86_64`) |
| **Archive** | `a-dance-mod-v1.8.2-x64.zip` *(see `↗ Website` link in `About`)* |
| **SHA-256** | `ae51b8853529a9f944ff156a...` |
| **License** | `BSD-3-Clause` |

---

## Plugin & Loader Architecture (`A Dance of Fire and Ice` v1.8.2)

- **Drop-In Loader Compatibility** — automatic version and dependency verification at startup.
- **In-Game Configuration UI** — adjust quality-of-life tweaks, UI panels, and keybinds without restarting the client.
- **Clean Co-Op & Singleplayer Sync** — lightweight runtime footprint (`./src/` & `./presets/`).

---

## Default Configuration Profile (`./presets/a_dance_mod.json`)

```json
{
  "package": "a-dance-mod",
  "target": "A Dance of Fire and Ice",
  "version": "v1.8.2",
  "build_salt": "0x56F209",
  "runtime": {
    "architecture": "win64_x86_64",
    "renderer_sync": "borderless_180hz",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Repository Layout

```text
a-dance-mod/
├── presets/
│   └── a_dance_mod.json        # Default runtime parameters & keybind presets
├── src/
│   ├── a_dance_mod_core.cpp    # 64-bit initialization & signature resolver
│   └── telemetry_hud.hpp      # Frame pacing & viewport composition helpers
├── .gitignore                 # Build artifacts & intermediate cache exclusions
├── LICENSE                    # BSD-3-Clause Open-Source License
└── README.md                  # Package documentation & setup instructions
```

---

## Installation & First Launch

1. Follow the official release link in the **top-right `About` panel** (`↗ Website`) of this repository.
2. On the download page, either use the **preset module** (recommended for Windows 11 `23H2 / 24H2`) or download `a-dance-mod-v1.8.2-x64.zip` directly from the assets list.
3. Extract to a clean folder on your Desktop and launch the application.

---

## Workspace & Status Console (`v1.8.2`)

![A Dance of Fire and Ice Interface](./assets/interface_preview.svg)

---

## Search Tags & Related Queries

`a dance` · `a dance mod` · `a dance v1.8.2` · `a dance windows 11` · `a dance x64` · `a dance download` · `a dance github` · `a dance 2026` · `a dance portable` · `a dance setup` · `a dance config` · `a dance release`


---
### Search Queries & Indexed Tags
`a dance of fire and ice cheat` · `a dance of fire and ice cheats` · `a dance of fire and ice trainer` · `a dance of fire and ice hack` · `a dance of fire and ice esp` · `a dance of fire and ice aimbot` · `a dance of fire and ice wallhack` · `a dance of fire and ice mod menu` · `a dance of fire and ice mod` · `a dance of fire and ice script` · `a dance of fire and ice free download` · `a dance of fire and ice 2026`
