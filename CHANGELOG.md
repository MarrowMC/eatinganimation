# Changelog

All notable changes to `MarrowMC/eatinganimation` are recorded here.

## Unreleased

### Highlights

- Initial clean-room unofficial Marrow port of `Theoness1/EatingAnimation` `v1.9.72` (MIT) for standalone vanilla Minecraft `26.4.1`. Held untagged pending Marrow built-in `resourcepacks/<id>/` support (`GAP-EA-01`) for `supporteatinganimation`.

### Visuals and items

#### Improvements

- Added native Minecraft `26.4.1` `assets/minecraft/items/*.json` definitions, 126 stage models, and 127 `16x16` `eatinganimationid` textures covering all 43 vanilla player-consumable items (including `ominous_bottle`, `milk_bucket`, `honey_bottle`, `dried_kelp`, `enchanted_golden_apple`, and `potion`).
- Preserved `minecraft:potion` tint (`default: -13083194`) and corkless bottle `layer1` across all potion drinking stages, and enchantment glint across all enchanted golden apple stages.
- Kept `gui`, `ground`, `fixed`, and `on_shelf` display contexts on the full base model via `minecraft:display_context`, replacing upstream `DrawContextMixin` and extending GUI protection to `potion`, `milk_bucket`, and `ominous_bottle`.
- Added remote-player continuous-eating wrap-around using `minecraft:view_entity`, `minecraft:context_entity_type`, and `minecraft:use_cycle` with signed-remainder thresholds.
- Migrated the 82 verified-MIT `resourcepacks/supporteatinganimation/` items (`75` `farmersdelight`, `4` `adorn`, `3` `winterly`) to Minecraft `26.4.1` (`min_format: 104`, `max_format: 104`), excluding 12 non-permissive, copyleft, or unverified third-party namespaces.

#### Bug fixes

- Fixed `ominous_bottle` animation on `26.4.1` (matching upstream `1.9.73`) by dispatching on `minecraft:using_item` and `minecraft:use_duration` instead of `DataComponents.FOOD`.
- Upgraded 14 fast 16-tick `farmersdelight` items in `resourcepacks/supporteatinganimation/` to the `Fast16` timing profile so all 3 bite stages are reachable before consumption finishes.
