# Third-Party Notices: eatinganimation

This repository is an **unofficial, clean-room Marrow port** of **Eating Animation**
(`Theoness1/EatingAnimation`). It is not made by, endorsed by, or affiliated with
`theone_ss` or the upstream Eating Animation contributors.

All `.blood` source code and Minecraft `26.4.1` `items/*.json` definitions in this
repository are original clean-room work under the MIT License (`LICENSE`). Zero
upstream Java or Mixin source files are copied. The verbatim upstream MIT License
is preserved in `LICENSE-UPSTREAM`.

## Upstream Pinned Reference

- **Repository:** `https://github.com/Theoness1/EatingAnimation`
- **Branch:** `1.21` (default and newest branch; upstream has no Git tags or GitHub Releases)
- **Version:** `1.9.72` (`gradle.properties`: `minecraft_version = 1.21`, `mod_version = 1.9.72`)
- **Commit SHA:** `8dc8b78b2d7a73fa1895ca1d6bdb0c10eea5aca3` (`2024-06-25T17:45:28Z`)
- **License:** MIT License (`Copyright <2024> <theone_ss>`)
- **License file git blob SHA:** `dbdda9179e0c703cef3f71cd5301161172e73f4c`
- **Upstream authors and credits (`fabric.mod.json`):** `theone_ss`, `spusik_`, `PinkGoosik`, `DoctorNight1`
- **Upstream resource namespace:** `eatinganimationid` (preserved verbatim)

## Separate Non-Permissive Resource Pack (Not Used)

The separate Modrinth resource pack `theones-eating-animation-pack` (for Minecraft
`1.21.4+`) is licensed `LicenseRef-All-Rights-Reserved` with no public source
repository. It was **never** downloaded, inspected, or used in this port.

## Core Asset Audit

A recursive scan of the pinned upstream tree found only `LICENSE`, `README.md`,
and `src/main/resources/resourcepacks/supporteatinganimation/pack.mcmeta` among
license, notice, credit, readme, and metadata files. There is no `LICENSE.ASSETS`,
no bundled font, and no bundled `.ogg` audio.

Included verbatim from upstream `src/main/resources/assets/eatinganimationid/`:

- `eatinganimationicon.png` (`64x64`, 707 bytes)
- `textures/item/*.png` (127 `16x16` PNG textures: 126 eating/drinking stages plus `bottle_without_cork.png`)

## Built-In `resourcepacks/supporteatinganimation` Audit

Upstream bundles bite-edited item textures for 15 third-party mods under
`src/main/resources/resourcepacks/supporteatinganimation/assets/`. Because those
sprites derive from each target mod's item art, every target mod's actual
repository license (not just its Modrinth badge) was audited:

| Namespace | Target Repo | Verified License | Upstream Files (PNG / JSON) | Decision |
| --- | --- | --- | --- | --- |
| `farmersdelight` | `vectorwing/FarmersDelight` | MIT (`Copyright (c) 2020 vectorwing`, code and assets) | 240 / 300 | **Included** (75 items, 225 stage models, 225 used PNGs; 15 unused PNGs omitted) |
| `adorn` | `Juuxel/Adorn` | MIT (`Copyright (c) 2019-2021 Juuz`; only `sounds/credit.txt` for sounds, none copied) | 12 / 16 | **Included** (4 items, 12 stage models, 12 PNGs) |
| `winterly` | `tyap-lyap/winterly` | MIT (`Copyright (c) 2021 Tyap-Lyap Modding Club!`) | 9 / 12 | **Included** (3 items, 9 stage models, 9 PNGs) |
| `additionaladditions` | `Additional-Mods/additionaladditions` | LGPL-3.0 (Modrinth badge listed MIT; repo is LGPL-3.0) | 12 / 16 | **Excluded** (copyleft) |
| `betterend` | `quiqueck/BetterEnd` | MIT code; `LICENSE.ASSETS` excludes assets from MIT | 42 / 56 | **Excluded** (non-permissive assets) |
| `betternether` | `quiqueck/BetterNether` | MIT code; `LICENSE.ASSETS` excludes assets from MIT | 21 / 28 | **Excluded** (non-permissive assets) |
| `botania` | `VazkiiMods/Botania` | `LicenseRef-Botania-License` | 6 / 8 | **Excluded** (non-permissive) |
| `create` | `Creators-of-Create/Create` | MIT code; `LICENSE.md` marks `assets/` All Rights Reserved | 15 / 20 | **Excluded** (ARR assets) |
| `duckling` | `ThatGravyBoat/Duckling` | `LicenseRef-All-Rights-Reserved` | 3 / 4 | **Excluded** (ARR) |
| `expandeddelight` | `ianm1647/expandeddelight` | `NOASSERTION` (only NeoForged `TEMPLATE_LICENSE.txt`) | 99 / 132 | **Excluded** (unverified license) |
| `foodplusid` | `Theoness1/Food-plus` | All Rights Reserved (`LICENSE` and `fabric.mod.json`; Modrinth badge listed MIT) | 279 / 372 | **Excluded** (ARR) |
| `hybrid-aquatic` | `hybridlabs/hybrid-aquatic` | `LicenseRef-All-Rights-Reserved` | 36 / 48 | **Excluded** (ARR) |
| `naturalist` | (no public source repo) | `LicenseRef-Custom` | 33 / 44 | **Excluded** (non-permissive / no source) |
| `snowpig` | `Uraneptus/SnowPig-fabric` | LGPL-3.0 | 6 / 8 | **Excluded** (copyleft) |
| `the_bumblezone` | `TelepathicGrunt/Bumblezone` | `LicenseRef-All-Rights-Reserved` | 15 / 20 | **Excluded** (ARR) |

### Omitted Unused `farmersdelight` Textures (15 PNGs)

Upstream contained 15 unreferenced PNGs for placeable feast/pie blocks with no
matching model JSON (they are placed in-world, not eaten from hand):

- `honey_glazed_ham_block_eating_{0,1,2}.png`
- `roast_chicken_block_eating_{0,1,2}.png`
- `shepherds_pie_block_eating_{0,1,2}.png`
- `stuffed_pumpkin_block_eating_{0,1,2}.png`
- `sweet_berry_cheesecake_eating_{0,1,2}.png`

### Included Third-Party MIT Notices

- **Farmer's Delight:** `Copyright (c) 2020 vectorwing` (MIT, `https://github.com/vectorwing/FarmersDelight`).
- **Adorn:** `Copyright (c) 2019-2021 Juuz` (MIT, `https://github.com/Juuxel/Adorn`).
- **Winterly:** `Copyright (c) 2021 Tyap-Lyap Modding Club!` (MIT, `https://github.com/tyap-lyap/winterly`).
