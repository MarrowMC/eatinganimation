# Eating Animation (Unofficial Marrow Port)

![Eating Animation on standalone Minecraft 26.4.1](docs/cover.webp)

An **unofficial, clean-room Marrow port** of [Theoness1/EatingAnimation](https://github.com/Theoness1/EatingAnimation) (`v1.9.72`, MIT) for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with `theone_ss` or the upstream contributors.

## What it does

- **43 animated vanilla consumables:** Every player-edible food and drink in Minecraft `26.4.1` plays 3 sequential bite or sip stages (`0 -> 1 -> 2`) while you use it, including all 40 foods, `milk_bucket`, `potion`, and `ominous_bottle`.
- **Built-in mod support pack (`eatinganimation:supporteatinganimation`):** Enabled by default above `Marrow Virtual Pack` in **Options -> Resource Packs** as **Eating Animation: Mod Support** (with `only_loaded_namespaces: true`, so absent mods produce zero missing-model warnings). Covers 82 verified-MIT modded consumables: 75 `farmersdelight` items (including `hamburger`, `apple_pie_slice`, `bacon`, `kelp_roll`, and `hot_cocoa`), 4 `adorn` drinks, and 3 `winterly` candy canes. Disable it any time in **Options -> Resource Packs** to revert modded items to static sprites; your choice persists across relaunches.
- **Full hotbar and GUI icons:** Hotbar slots, the offhand HUD slot, inventory screens, dropped items, item frames, and shelves always keep the full, unbitten sprite.
- **Tints, corks, and glint preserved:** Potions drop their cork and keep their `minecraft:potion` tint (`default: -13083194`) on every stage. Enchanted golden apples keep their enchantment glint across all 3 bite stages.
- **Fast and slow durations:** Matches `dried_kelp` and fast `farmersdelight` snacks (16 ticks), standard foods and drinks (32 ticks), `honey_bottle` (40 ticks), and `farmersdelight:kelp_roll` (48 ticks).
- **Hands, views, and early release:** Works in first-person, offhand, and third-person (`F5`). Duplicate stacks in the opposite hand stay full. Releasing right-click early returns to the full sprite immediately.
- **Multiplayer wrap-around:** Remote players wrap cleanly across back-to-back eats using `minecraft:use_cycle` with signed-remainder thresholds.
- **Zero runtime capabilities:** Client-only (`side: .Client`, `caps: []`, `hooks: [.Init, .Shutdown]`). All item model dispatch runs natively inside Minecraft `26.4.1`'s `ItemModelResolver` with zero per-tick or per-frame hooks.

See [`PARITY.md`](PARITY.md) for the complete 100% item-by-item inventory and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for the full license audit (including the 12 excluded non-permissive, copyleft, or unverified third-party compat namespaces).

## Requirements

- Minecraft Java Edition `26.4.1` (unmodified vanilla)
- Standalone Marrow `v0.3.8+` (post-`v0.3.7` `main` `238b8dd1+`, including built-in `resourcepacks/` support from `MarrowMC/marrow#665`)

## Build and test

```powershell
marrow check . --strict-wiring
marrow test . --sdk <marrow-sdk-dir> --db <temp-db-dir>
marrow fuse --compile . -o eatinganimation.clot --mc 26.4.1 --sdk <marrow-sdk-dir> --db <temp-fuse-db> --release
```

## License and credits

- Clean-room Blood code and `26.4.1` item definitions: MIT ([`LICENSE`](LICENSE)).
- Original Eating Animation textures and design: MIT, `Copyright <2024> <theone_ss>` ([`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)), with upstream contributions by `spusik_`, `PinkGoosik`, and `DoctorNight1`.
- Upstream mod-support derivative credits and exclusions: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
