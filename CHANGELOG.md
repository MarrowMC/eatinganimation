# Changelog

All notable changes to `MarrowMC/eatinganimation` are recorded here.

## 2026-12-25 v0.0.1

### Highlights

- **Animated Vanilla Foods and Drinks**: You now see 3 sequential bite or sip sprite stages on all 43 player-consumable vanilla items in Minecraft `26.4.1`, including potions, milk buckets, honey bottles, stews, dried kelp, enchanted golden apples, and ominous bottles. ([`55db0ec`](https://github.com/MarrowMC/eatinganimation/commit/55db0ecd5a6865dc2183879eb6bad8bad1389349))
- **Built-In Mod Support Pack**: `Eating Animation: Mod Support` (`eatinganimation:supporteatinganimation`) ships enabled by default above `Marrow Virtual Pack` in Options -> Resource Packs, animating 75 Farmer's Delight items plus 4 Adorn and 3 Winterly items with zero missing-model warnings when those mods are absent. ([#1](https://github.com/MarrowMC/eatinganimation/pull/1))
- **Clean Hotbar and Zero Capabilities**: Your hotbar, offhand HUD slot, inventory, dropped items, item frames, and shelves stay full and unbitten while the mod runs client-only with `caps: []` and zero per-tick hooks. ([`55db0ec`](https://github.com/MarrowMC/eatinganimation/commit/55db0ecd5a6865dc2183879eb6bad8bad1389349))

### Visuals & Items

#### Improvements

- Added native Minecraft `26.4.1` `assets/minecraft/items/*.json` definitions, 126 stage models, and 127 `16x16` `eatinganimationid` textures covering all 43 vanilla player-consumable items, preserving the `64x64` `eatinganimationicon.png` icon and `MCAT` metadata. ([`55db0ec`](https://github.com/MarrowMC/eatinganimation/commit/55db0ecd5a6865dc2183879eb6bad8bad1389349))
- Preserved `minecraft:potion` tint (`default: -13083194`) and the corkless `bottle_without_cork` `layer1` across all potion drinking stages, and enchantment glint across all enchanted golden apple bite stages. ([`55db0ec`](https://github.com/MarrowMC/eatinganimation/commit/55db0ecd5a6865dc2183879eb6bad8bad1389349))
- Kept `gui`, `ground`, `fixed`, and `on_shelf` display contexts on the full base model via `minecraft:display_context`, replacing upstream `DrawContextMixin` and extending GUI protection to `potion`, `milk_bucket`, and `ominous_bottle`. ([`55db0ec`](https://github.com/MarrowMC/eatinganimation/commit/55db0ecd5a6865dc2183879eb6bad8bad1389349))
- Added remote-player continuous-eating wrap-around using `minecraft:view_entity`, `minecraft:context_entity_type`, and `minecraft:use_cycle` with signed-remainder thresholds, plus immediate early-release reset and duplicate-stack isolation. ([`55db0ec`](https://github.com/MarrowMC/eatinganimation/commit/55db0ecd5a6865dc2183879eb6bad8bad1389349))
- Enabled `resourcepacks/supporteatinganimation/` (`min_format: 104`, `max_format: 104`, `activation: "default_enabled"`, `only_loaded_namespaces: true`) with 82 verified-MIT modded items (75 `farmersdelight`, 4 `adorn`, 3 `winterly`; 246 stage models and 246 `16x16` PNGs), toggleable in Options -> Resource Packs with disable persistence across relaunch. Twelve non-permissive, copyleft, or unverified third-party namespaces are excluded (see `THIRD_PARTY_NOTICES.md`). ([#1](https://github.com/MarrowMC/eatinganimation/pull/1))

#### Bug fixes

- Fixed `ominous_bottle` animation on `26.4.1` (matching upstream `1.9.73`) by dispatching on `minecraft:using_item` and `minecraft:use_duration` instead of `DataComponents.FOOD`. ([`55db0ec`](https://github.com/MarrowMC/eatinganimation/commit/55db0ecd5a6865dc2183879eb6bad8bad1389349))
- Upgraded 14 fast 16-tick `farmersdelight` items in `resourcepacks/supporteatinganimation/` to the `Fast16` timing profile (`6 / 9 / 10.5` ticks) so all 3 bite stages play before consumption finishes. ([`55db0ec`](https://github.com/MarrowMC/eatinganimation/commit/55db0ecd5a6865dc2183879eb6bad8bad1389349))

### Notes

- Unofficial, clean-room Marrow port of [Theoness1/EatingAnimation](https://github.com/Theoness1/EatingAnimation) `v1.9.72` (`8dc8b78b`, MIT). Not made by, endorsed by, or affiliated with `theone_ss`, `spusik_`, `PinkGoosik`, or `DoctorNight1`.
- Requires standalone Marrow `v0.3.8+` (post-`v0.3.7` `main` `238b8dd1+`, `MarrowMC/marrow#665`, `SDK_SCHEMA_HASH = 0x5A1A4FFEB926E0A9`) on Minecraft `26.4.1`.

**Full Changelog**: https://github.com/MarrowMC/eatinganimation/commits/v0.0.1
