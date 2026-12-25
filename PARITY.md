# Parity Manifest: `eatinganimation`

- **Upstream:** `https://github.com/Theoness1/EatingAnimation` (branch `1.21`, `v1.9.72`, commit `8dc8b78b2d7a73fa1895ca1d6bdb0c10eea5aca3`, MIT)
- **Target:** Standalone Marrow (`sdk: "^0.3.7"`, Blood `0.0.22`) on unmodified vanilla Minecraft `26.4.1`
- **Tested snapshot:** `snap-238b8dd1` (`SDK_SCHEMA_HASH = 0x5A1A4FFEB926E0A9`, includes `MarrowMC/marrow#665`)
- **Resource namespace:** `eatinganimationid` (preserved verbatim; vanilla overrides in `assets/minecraft/`)
- **Release status:** **`100%` complete (`v0.0.1`)** - `43/43` vanilla items, `13/13` behavior/resource-pack rows, and `82/82` verified-MIT `supporteatinganimation` compat items are `done` (`0` pending, `0` open blockers).

## Surface Summary (All 16 Playbook Surfaces)

| Surface | Upstream Count | Ported Count | Status | Notes |
| --- | --- | --- | --- | --- |
| Blocks | 0 | 0 | `done` | Client-only visual mod |
| New items | 0 | 0 | `done` | Overrides vanilla/compat client item definitions only |
| Creative tabs | 0 | 0 | `done` | None upstream |
| Recipes | 0 | 0 | `done` | None upstream |
| Data and worldgen | 0 | 0 | `done` | No `data/` directory upstream |
| Entities, effects, fluids, particles | 0 | 0 | `done` | Uses vanilla eating/drinking particles |
| GUIs, HUDs, tooltips | 0 | 0 | `done` | GUI/hotbar icons kept unbitten (see `BEH-05`) |
| Keybinds | 0 | 0 | `done` | None upstream |
| Commands | 0 | 0 | `done` | None upstream |
| Config | 0 | 0 | `done` | None upstream |
| Networking | 0 | 0 | `done` | Client-only; uses vanilla `DATA_LIVING_ENTITY_FLAGS` |
| Vanilla animated items (`items/*.json`) | 43 | 43 | `done` | 100% of MC `26.4.1` player-consumable items |
| Vanilla stage models (`models/item/*.json`) | 126 | 126 | `done` | `42 * 3` (`enchanted_golden_apple` shares `golden_apple_eating_*`) |
| Vanilla textures + icon | 127 + 1 | 127 + 1 | `done` | 127 `16x16` PNGs + `64x64` `eatinganimationicon.png` |
| Audio / sounds | 0 | 0 | `done` | Uses vanilla munch/drink/burp SFX (verified via silent WAV) |
| Localization (`lang/*.json`) | 0 | 0 | `done` | None upstream |
| Built-in resource pack (`supporteatinganimation`) | 1 (15 mods) | 1 (3 MIT mods, 82 items) | `done` | 12 non-permissive/copyleft/unverified mods excluded; 3 MIT mods packed and mounted via `MarrowMC/marrow#665` (`default_enabled`, `only_loaded_namespaces: true`) |
| Security and conservation | `caps: []` | `caps: []` | `done` | Zero capabilities, zero network/inventory mutation, zero per-tick hooks |

## Behavior and Predicate Parity

| ID | Feature | Upstream Source | 26.4.1 Marrow Implementation | Status |
| --- | --- | --- | --- | --- |
| `BEH-01` | Local `eat` / `eating` predicate | `EatingAnimationClientMod.java:27-48` | `minecraft:using_item` + `minecraft:use_duration` (`elapsed / 30.0f` exact tick thresholds) | `done` |
| `BEH-02` | `drink` / `drinking` predicate (`potion`) | `DrinkingAnimationClientMod.java:18-32` | `minecraft:using_item` + `minecraft:use_duration` (`10.5 / 21 / 27`) | `done` |
| `BEH-03` | `ominous_bottle` without `FOOD` component | Upstream `1.9.73` fix | `minecraft:using_item` + `minecraft:use_duration` (works on `DataComponents.CONSUMABLE`) | `done` |
| `BEH-04` | Remote player (`OtherClientPlayerEntity`) continuous-eat wrap | `EatingAnimationClientMod.java:32-39` | `minecraft:view_entity` + `minecraft:context_entity_type` (`minecraft:player`) + `minecraft:use_cycle` signed-remainder thresholds | `done` |
| `BEH-05` | GUI / hotbar / offhand HUD stays unbitten | `DrawContextMixin.java` | `minecraft:select` on `minecraft:display_context` (`gui`, `ground`, `fixed`, `on_shelf` -> base model); also covers `potion`, `milk_bucket`, `ominous_bottle` | `done` |
| `BEH-06` | First-person main-hand animation | `ModelPredicateProviderRegistry` | `firstperson_righthand` / `firstperson_lefthand` fallback; live-verified | `done` |
| `BEH-07` | Offhand eating animation | `ModelPredicateProviderRegistry` | `firstperson_lefthand` fallback; live-verified with `bread` | `done` |
| `BEH-08` | Duplicate stack in opposite hand stays full | `getActiveItem() == itemStack` | `IsUsingItem` reference equality; live-verified with dual-wield `cooked_beef` | `done` |
| `BEH-09` | Third-person (`F5`) eating animation | `ModelPredicateProviderRegistry` | `thirdperson_righthand` / `thirdperson_lefthand`; live-verified front and top-down | `done` |
| `BEH-10` | Early release resets immediately to full item | `isUsingItem()` | `minecraft:using_item` `on_false` -> base model; live-verified (`apple` stack unchanged) | `done` |
| `BEH-11` | `F3+T` reload and save/quit/relaunch persistence | `ResourceManager` | `MarrowPackResources` (`marrow:virtual`); live-verified (`pumpkin_pie` after `F3+T`, `melon_slice` after relaunch) | `done` |
| `BEH-12` | Non-player `LivingEntity` item use | `EatingAnimationClientMod.java:40` | `context_entity_type` fallback -> `use_duration` (note: vanilla `Fox`, `Panda`, `Witch`, `WanderingTrader` do not call `startUsingItem` in `26.4.1`) | `done` |
| `RP-01` | Built-in `supporteatinganimation` (`DEFAULT_ENABLED`) | `EatingAnimationClientMod.java:50-51` | `resourcepacks/supporteatinganimation/pack.mcmeta` (`activation: "default_enabled"`, `only_loaded_namespaces: true`); enabled above `marrow:virtual`, toggleable, disable persists across relaunch | `done` |

### Notes on `26.4.1` Format Changes

- **Legacy `models/item/*.json` `overrides` removed in `1.21.4`:** Mojang replaced `ModelPredicateProviderRegistry` (`eat`/`eating`/`drink`/`drinking`) with data-driven `assets/<ns>/items/<id>.json`. Vanilla base `models/item/<id>.json` files are left untouched so user resource packs can keep replacing base textures, and user packs adding `custom_model_data` override `assets/minecraft/items/<id>.json` directly above `marrow:virtual`.
- **Non-consumable fish buckets (`N/A`):** In `26.4.1`, `cod_bucket`, `salmon_bucket`, `pufferfish_bucket`, and `tropical_fish_bucket` carry `DataComponents.FOOD` (for mob feeding) without `DataComponents.CONSUMABLE`. Players cannot eat them and upstream does not animate them.
- **Exact rational `honey_bottle` remote wrap:** Upstream `((float)elapsed / 40.0f) % 1.0f` loses 1 ULP on later cycles (e.g. `94/40 % 1 = 0.3499999f`). `minecraft:use_cycle(period: 40)` hits the exact rational `14/40 = 0.35`, `28/40 = 0.70`, `36/40 = 0.90` on every cycle with zero drift.

## Vanilla Animated Consumables (43 / 43 `done`)

| # | Item ID | Duration | Profile | Local `use_duration` | Remote `use_cycle` | Stage Models (`_0/_1/_2`) | Notes | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | `minecraft:apple` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/apple_eating_{0,1,2}` | Food | `done` |
| 2 | `minecraft:baked_potato` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/baked_potato_eating_{0,1,2}` | Food | `done` |
| 3 | `minecraft:beef` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/beef_eating_{0,1,2}` | Food | `done` |
| 4 | `minecraft:beetroot` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/beetroot_eating_{0,1,2}` | Food | `done` |
| 5 | `minecraft:beetroot_soup` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/beetroot_soup_eating_{0,1,2}` | Returns `bowl` | `done` |
| 6 | `minecraft:bread` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/bread_eating_{0,1,2}` | Food | `done` |
| 7 | `minecraft:carrot` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/carrot_eating_{0,1,2}` | Food | `done` |
| 8 | `minecraft:chicken` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/chicken_eating_{0,1,2}` | Food | `done` |
| 9 | `minecraft:chorus_fruit` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/chorus_fruit_eating_{0,1,2}` | Teleports on finish (vanilla `Consumables.CHORUS_FRUIT`) | `done` |
| 10 | `minecraft:cod` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/cod_eating_{0,1,2}` | Food | `done` |
| 11 | `minecraft:cooked_beef` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/cooked_beef_eating_{0,1,2}` | Food | `done` |
| 12 | `minecraft:cooked_chicken` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/cooked_chicken_eating_{0,1,2}` | Food | `done` |
| 13 | `minecraft:cooked_cod` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/cooked_cod_eating_{0,1,2}` | Food | `done` |
| 14 | `minecraft:cooked_mutton` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/cooked_mutton_eating_{0,1,2}` | Food | `done` |
| 15 | `minecraft:cooked_porkchop` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/cooked_porkchop_eating_{0,1,2}` | Food | `done` |
| 16 | `minecraft:cooked_rabbit` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/cooked_rabbit_eating_{0,1,2}` | Food | `done` |
| 17 | `minecraft:cooked_salmon` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/cooked_salmon_eating_{0,1,2}` | Food | `done` |
| 18 | `minecraft:cookie` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/cookie_eating_{0,1,2}` | Food | `done` |
| 19 | `minecraft:dried_kelp` | 16 (0.8 s) | `fast16` | 6 / 9 / 10.5 (ticks 6, 9, 11) | period 16 (k = 7, 10, 12) | `minecraft:item/dried_kelp_eating_{0,1,2}` | Fast 16-tick food (`0.2 / 0.3 / 0.35` of 30 ticks) | `done` |
| 20 | `minecraft:enchanted_golden_apple` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/golden_apple_eating_{0,1,2}` | Shares `golden_apple_eating_{0,1,2}`; preserves `ENCHANTMENT_GLINT_OVERRIDE` | `done` |
| 21 | `minecraft:glow_berries` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/glow_berries_eating_{0,1,2}` | Food | `done` |
| 22 | `minecraft:golden_apple` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/golden_apple_eating_{0,1,2}` | `alwaysEdible` | `done` |
| 23 | `minecraft:golden_carrot` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/golden_carrot_eating_{0,1,2}` | Food | `done` |
| 24 | `minecraft:honey_bottle` | 40 (2.0 s) | `honey40` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 40 (k = 14, 28, 36) | `minecraft:item/honey_bottle_drinking_{0,1,2}` | Slow 40-tick drink (`alwaysEdible`); corkless stage sprites; returns `glass_bottle` | `done` |
| 25 | `minecraft:melon_slice` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/melon_slice_eating_{0,1,2}` | Food | `done` |
| 26 | `minecraft:milk_bucket` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/milk_bucket_drinking_{0,1,2}` | `CONSUMABLE` without `FOOD`; returns `bucket` | `done` |
| 27 | `minecraft:mushroom_stew` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/mushroom_stew_eating_{0,1,2}` | Returns `bowl` | `done` |
| 28 | `minecraft:mutton` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/mutton_eating_{0,1,2}` | Food | `done` |
| 29 | `minecraft:ominous_bottle` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/ominous_bottle_drinking_{0,1,2}` | `CONSUMABLE` without `FOOD` (matches upstream `1.9.73` fix); consumed | `done` |
| 30 | `minecraft:poisonous_potato` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/poisonous_potato_eating_{0,1,2}` | Food | `done` |
| 31 | `minecraft:porkchop` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/porkchop_eating_{0,1,2}` | Food | `done` |
| 32 | `minecraft:potato` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/potato_eating_{0,1,2}` | Food | `done` |
| 33 | `minecraft:potion` | 32 (1.6 s) | `potion32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | use_duration (stack size 1) | `minecraft:item/potion_overlay_drinking_{0,1,2}` | Preserves `minecraft:potion` tint (`-13083194`) on all 6 model nodes; `layer1` = `bottle_without_cork`; returns `glass_bottle` | `done` |
| 34 | `minecraft:pufferfish` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/pufferfish_eating_{0,1,2}` | Food | `done` |
| 35 | `minecraft:pumpkin_pie` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/pumpkin_pie_eating_{0,1,2}` | Food | `done` |
| 36 | `minecraft:rabbit` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/rabbit_eating_{0,1,2}` | Food | `done` |
| 37 | `minecraft:rabbit_stew` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/rabbit_stew_eating_{0,1,2}` | Returns `bowl` | `done` |
| 38 | `minecraft:rotten_flesh` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/rotten_flesh_eating_{0,1,2}` | Food | `done` |
| 39 | `minecraft:salmon` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/salmon_eating_{0,1,2}` | Food | `done` |
| 40 | `minecraft:spider_eye` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/spider_eye_eating_{0,1,2}` | Food | `done` |
| 41 | `minecraft:suspicious_stew` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/suspicious_stew_eating_{0,1,2}` | Returns `bowl` | `done` |
| 42 | `minecraft:sweet_berries` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/sweet_berries_eating_{0,1,2}` | Food | `done` |
| 43 | `minecraft:tropical_fish` | 32 (1.6 s) | `std32` | 10.5 / 21 / 27 (ticks 11, 21, 27) | period 32 (k = 12, 23, 29) | `minecraft:item/tropical_fish_eating_{0,1,2}` | Food | `done` |

## Built-In `supporteatinganimation` Compat Pack (82 / 82 Verified-MIT Items `done`)

All 82 items, 246 stage models, and 246 `16x16` PNGs (576 files including `pack.mcmeta` and `pack.png`) are packed in `eatinganimation-assets-*.zip` (873 total entries) and mounted as `eatinganimation:supporteatinganimation` (`Eating Animation: Mod Support`) above `marrow:virtual` with `only_loaded_namespaces: true`.

| ID | Namespace | Items | Stage Models | PNGs | Status | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| `CMP-FD` | `farmersdelight` | 75 | 225 | 225 | `done` | 75/75 match `MarrowMC/farmersdelight`; 15 unused feast-block PNGs omitted; 14 fast 16-tick items upgraded to `fast16`; `kelp_roll` uses `kelproll48` (48t); `rice` kept as `std32` (non-edible unless component-patched) |
| `CMP-AD` | `adorn` | 4 | 12 | 12 | `done` | `glow_berry_tea`, `hot_chocolate`, `nether_wart_coffee`, `sweet_berry_juice` (`std32`) |
| `CMP-WI` | `winterly` | 3 | 9 | 9 | `done` | `blue_candy_cane`, `green_candy_cane`, `red_candy_cane` (`fast16`) |

### `farmersdelight` 16-Tick Items Upgraded to `fast16` (14)

Upstream left these 14 `16`-tick Farmer's Delight items on `0.35 / 0.7 / 0.9` (making stages 1 and 2 unreachable at ticks 21 and 27). They use `fast16` (`6 / 9 / 10.5`, remote period `16`) so all 3 bite stages play:

`bacon`, `beef_patty`, `cabbage_leaf`, `chicken_cuts`, `cod_slice`, `cooked_bacon`, `cooked_chicken_cuts`, `cooked_cod_slice`, `cooked_mutton_chops`, `cooked_salmon_slice`, `kelp_roll_slice`, `minced_beef`, `mutton_chops`, `salmon_slice`.

### Full `farmersdelight` Item List (75)

`apple_pie_slice` (`fast16`), `bacon` (`fast16`), `bacon_sandwich` (`std32`), `baked_cod_stew` (`std32`), `barbecue_stick` (`std32`), `beef_patty` (`fast16`), `beef_stew` (`std32`), `bone_broth` (`std32`), `cabbage` (`std32`), `cabbage_leaf` (`fast16`), `cabbage_rolls` (`std32`), `cake_slice` (`fast16`), `chicken_cuts` (`fast16`), `chicken_sandwich` (`std32`), `chicken_soup` (`std32`), `chocolate_pie_slice` (`fast16`), `cod_roll` (`std32`), `cod_slice` (`fast16`), `cooked_bacon` (`fast16`), `cooked_chicken_cuts` (`fast16`), `cooked_cod_slice` (`fast16`), `cooked_mutton_chops` (`fast16`), `cooked_rice` (`std32`), `cooked_salmon_slice` (`fast16`), `dumplings` (`std32`), `egg_sandwich` (`std32`), `fish_stew` (`std32`), `fried_egg` (`std32`), `fried_rice` (`std32`), `fruit_salad` (`std32`), `glow_berry_custard` (`std32`), `grilled_salmon` (`std32`), `ham` (`std32`), `hamburger` (`std32`), `honey_cookie` (`fast16`), `honey_glazed_ham` (`std32`), `hot_cocoa` (`std32`), `kelp_roll` (`kelproll48`), `kelp_roll_slice` (`fast16`), `melon_popsicle` (`fast16`), `milk_bottle` (`std32`), `minced_beef` (`fast16`), `mixed_salad` (`std32`), `mushroom_rice` (`std32`), `mutton_chops` (`fast16`), `mutton_wrap` (`std32`), `nether_salad` (`std32`), `noodle_soup` (`std32`), `onion` (`std32`), `pasta_with_meatballs` (`std32`), `pasta_with_mutton_chop` (`std32`), `pie_crust` (`std32`), `pumpkin_pie_slice` (`fast16`), `pumpkin_slice` (`std32`), `pumpkin_soup` (`std32`), `ratatouille` (`std32`), `raw_pasta` (`std32`), `rice` (`std32`), `roast_chicken` (`std32`), `roasted_mutton_chops` (`std32`), `salmon_roll` (`std32`), `salmon_slice` (`fast16`), `shepherds_pie` (`std32`), `smoked_ham` (`std32`), `squid_ink_pasta` (`std32`), `steak_and_potatoes` (`std32`), `stuffed_potato` (`std32`), `stuffed_pumpkin` (`std32`), `sweet_berry_cheesecake_slice` (`fast16`), `sweet_berry_cookie` (`fast16`), `tomato` (`std32`), `tomato_sauce` (`std32`), `vegetable_noodles` (`std32`), `vegetable_soup` (`std32`), `wheat_dough` (`std32`).

### Excluded Third-Party Compat Namespaces (12, License Gate)

Excluded per Marrow's permissive-license policy (see `THIRD_PARTY_NOTICES.md`): `additionaladditions` (LGPL-3.0), `betterend` (`LICENSE.ASSETS`), `betternether` (`LICENSE.ASSETS`), `botania` (Botania License), `create` (ARR assets), `duckling` (ARR), `expandeddelight` (template-only license), `foodplusid` (ARR), `hybrid-aquatic` (ARR), `naturalist` (custom, no source), `snowpig` (LGPL-3.0), and `the_bumblezone` (ARR).

## Verification Receipts (`snap-238b8dd1`)

- `marrow check . --strict-wiring`: pass (`0` violations).
- `marrow check --strict-wiring --sandbox` (clean mod dir without `.github`/`docs`/`tests`): pass (`0` violations).
- `marrow check --sandbox` on packed `eatinganimation-0.0.1.marrow` and `eatinganimation-assets-*.zip` (`873` entries, `576` under `resourcepacks/`): pass (`0` violations).
- `marrow test`: `9/9` passed (including `@budget(max_heap_allocs: 0)`, 10,000-probe property test, 2,000-tick remote `use_cycle` wrap, all 125 rendered JSONs, and `marrow.SimHost` lifecycle).
- `marrow fuse --compile --release` (standalone): `873` assets, `mmdl=126`, `MCAT=1,145 B` (`0` spurious `items/*_eating_*.json`, `0` `MCAT` namespace leak), `1,037,952 B`.
- `marrow fuse --compile --release --include-c-tags` (co-loaded with `MarrowMC/farmersdelight` `v0.0.1` `62a0ee4`): `2` mods, `3,158` assets (`314` `c:*` tags), `mcnt=365`, `mtag=716`, `mrcp2=304`, `mmdl=558`, `mloc2=14,036`, `7,345,152 B`.
- `tests/e2e/01_eating_parity_720p.json` (`1280x720`, `guiScale: 2`, `F3+T` + relaunch + standalone Options -> Resource Packs, `--strict-input --strict-logs`): `389/389` passed, exit `0`, `0` `Missing block model:` warnings.
- `tests/e2e/02_ultrawide_1440p.json` (`3440x1440`, `guiScale: 3`, `--strict-input --strict-logs`): `107/107` passed, exit `0`, `0` `Missing block model:` warnings.
- `tests/e2e/03_farmersdelight_coload_720p.json` (`1280x720`, `guiScale: 2`, co-loaded with `farmersdelight` `v0.0.1`, `hamburger` 32t / `apple_pie_slice` 16t / `bacon` 16t / `kelp_roll` 48t / `hot_cocoa` 32t, disable in Options -> Resource Packs, static revert, relaunch persistence, `--strict-input --strict-logs`): `255/255` passed, exit `0`.
- Total live E2E: `751/751` checks passed across 3 scenarios (`0` traps, `0` `VerifyError`, `0` missing models/textures).
- Silent OpenAL Soft audio + demo capture (`eatinganimation-demo.webm`, VP9 + Opus, `38.47 s`, `3,402,325 B`; `eatinganimation-demo.mp4`, H.264 `yuv420p` + AAC, `3,998,077 B`): `mean_volume: -31.7 dB`, `max_volume: -6.6 dB`, `0` log issues, exit `0`.
