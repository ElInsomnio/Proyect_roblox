---
type: index
category: changelog
status: active
priority: high
tags:
  - changelog
  - github
  - history
---

# Project Changelog

> [!info] Repository Sync Log
> Tracks every milestone pulled from and synced with `https://github.com/ElInsomnio/Proyect_roblox` (`main`).

---

## [2026-12-25] — Magic Weapons Visual Redesign (Classical European-Fantasy Vibe)
Refined the visual silhouettes of **14 Magic Weapons** to match a slender, classical European medieval-anime traveler aesthetic (delicate open-work brass/silver frames, negative space, single faceted jewels, ribbons, and stitched leather—without copy-pasting any canonical anime staff):
- **Updated 3D Model Silhouettes:** [[Cinderforge Hammer-Staff]], [[Tempest Spire Archstaff]], [[Stormvane Copper Staff]], [[Hearthstone Ember Rod]], [[Quarryman's Basalt Baton]], [[Ironclad Battle Staff]], [[Lunar Ringed Archstaff]], [[Crownwood Sovereign Staff]], [[Prism-Core Celestial Orb]], [[Frostbitten Pine Staff]], [[Glacial Heart Orb]], [[Onyx Eclipse Dual Wands]], [[World-Root Elder Grimoire]], and [[Short Conduit Rod]].
- **Regenerated Blender Reference Renders (`v2`):** Updated `cinderforge_hammer_staff.jpg`, `stormvane_copper_staff.jpg`, `tempest_spire_archstaff.jpg`, and `glacial_heart_orb.jpg` in `Assets/Weapon Prototypes/Magic/` (remaining redesigned renders paused due to image generation quota reset).

---

## [2026-12-23] — 5 Initial Areas Overhaul & Visual Concept Sheets
Replaced the previous broad macro-regions (*Central Lands*, *Granat Frontier*, *Frostpeaks*, *Ausserst*, *Deep North*) with **5 focused Initial Areas (Levels `1–18`)**, each featuring a dedicated note, top-down Mermaid zone layout, Roblox lighting/terrain direction, detailed enemy roster, and generated environment concept art in `Assets/Areas/`:
- **[[Area 1 - Meadowvale Haven]]** (`Lv. 1–3`) — Safe village hub & tutorial grounds (*Wooden Sparring Automaton*, *Stray Briar Boar*) + `area_1_meadowvale_haven.jpg`.
- **[[Area 2 - Whispering Birchwood]]** (`Lv. 3–7`) — Silver birch forest (*Shadow-Mane Wolf*, *Rogue Hedge-Mage*, *Thorny Treant Sapling*, *Alpha Gale-Wolf*) + `area_2_whispering_birchwood.jpg`.
- **[[Area 3 - Mossbound Sunken Ruins]]** (`Lv. 7–11`) — Overgrown ruins & crypt (*Ruin Stone Sentinel*, *Animated Knight Husk*, *Mimic Chest*, Mini-Boss *Vault Overseer Construct*) + `area_3_mossbound_ruins.jpg`.
- **[[Area 4 - Amberleaf Gorge & Watchtower]]** (`Lv. 11–15`) — Autumn canyon & outpost (*Crag Sky-Stalker*, *Gorge Mercenary Vanguard*, *Cliffside Storm-Caller*, *Basalt Gargoyle*) + `area_4_amberleaf_gorge.jpg`.
- **[[Area 5 - Seal of the Forgotten Sage]]** (`Lv. 15–18`) — Twilight boss plateau (*Sealed Acolyte Wisp*, *Sanctum Guardian Armor*, Major Boss *Vaelen, the Sealed Sage*) + `area_5_forgotten_sage_seal.jpg`.
- Added **[[Areas Catalog.base]]** and updated [[World Map & Regions]], [[Enemies, Bosses & Dungeons]], [[Progression, Economy & Quests]], [[Development Roadmap (Step by Step)]], and [[00 - Project Index (GDD)]].

---

## [2026-12-23] — Synced Vault & Weapon Prototype Completion (`652c50e` → `42a9cb1`)

Pulled **5 commits** from `origin/main` into the local Obsidian vault and resolved a minor `graph.json` scale conflict cleanly. The design vault now stands at **25 Magic Weapons**, **25 Melee Weapons** (**50/50** with Blender reference sheets), and **50 Spells** across all 10 elements.

### 1. New Magic Weapons Added (+17 Sheets — Total: 25)
- **Staves & Battle Staves:** [[Cinderforge Hammer-Staff]], [[Frostbitten Pine Staff]], [[Stormvane Copper Staff]], [[Tempest Spire Archstaff]]
- **Wands, Batons & Talismans:** [[Gale-Weave Twin Talismans]], [[Hearthstone Ember Rod]], [[Onyx Eclipse Dual Wands]], [[Quarryman's Basalt Baton]], [[Wayfarer's Ash Wand]]
- **Croziers:** [[Monastery Birch Crozier]], [[Sun-Crest Martyr's Crozier]]
- **Grimoire Foci:** [[Herb-Lore Satchel Grimoire]], [[Twilight Veil Grimoire]], [[World-Root Elder Grimoire]]
- **Orb Foci *(New Subtype)*:** [[Glacial Heart Orb]], [[Prism-Core Celestial Orb]], [[Sunken Astrolabe Orb]]

### 2. New Melee Weapons Added (+14 Sheets — Total: 25)
- **Swords & Claymores:** [[Ashwood Shortsword]], [[Duskweaver Longsword]], [[Silvercrest Rapier]], [[Starfall Claymore]], [[Voidglass Sovereign Blade]]
- **Polearms, Axes & Blunt:** [[Aetherium Sun-Lance]], [[Frostbite Executioner]], [[Militia Pike]], [[Quarryman's Pick-Hammer]], [[Stoneguard Buckler & Flanged Mace]]
- **Daggers, Scythes, Whips & Cestus:** [[Coppervine Whip-Blade]], [[Emberveil Twin Kris]], [[Tempest Chain-Cestus]], [[Thornbound Reaper]]

### 3. New Spells Added (+40 Sheets — Total: 50)
Expanded the spell roster across all 10 elemental schools (each with balance specs, counterplay, and original Roblox VFX/SFX plans):
- **[[Aether]]:** [[Aether Snap]], [[Octagonal Bastion]], [[Parallax Flick]], [[Rhombic Volley]]
- **[[Storm]]:** [[Fulmen Spark]], [[Skybreaker Judgment]], [[Tempest Vane]], [[Thunderhead Step]]
- **[[Ember]]:** [[Ashfall Mantle]], [[Caldera Coronation]], [[Cinder Skim]], [[Pyre Spiral]]
- **[[Basalt]]:** [[Monolith Cataclysm]], [[Ochre Bulwark]], [[Slate Buckler]], [[Tectonic Surge]]
- **[[Frost]]:** [[Glacial Spire]], [[Permafrost Ring]], [[Rime Touch]], [[Whiteout Horizon]]
- **[[Gale]]:** [[Draft Step]], [[Shear Gust]], [[Tailwind Chorus]], [[Triadic Cage]] *(multi-school/gale)*
- **[[Radiance]]:** [[Aureole Sanctuary]], [[Mote of Grace]], [[Sanctified Chime]], [[Sunlit Halo]]
- **[[Umbra]]:** [[Bloodmoon Loom]], [[Crimson Barb]], [[Mimicry Thread]], [[Phantom Silhouette]], [[Threadweaver Snare]]
- **[[Astral]]:** [[Eventide Well]], [[Orbiting Ward]], [[Singularity Collapse]], [[Sovereign Convergence]]
- **[[Folklore]]:** [[Hearthstitch]], [[Lantern Wisp]], [[Memory Blossom]]

### 4. Blender 3D Modeling Reference Sheets (+41 Turnarounds — 50/50 Complete)
Synced `Assets/Weapon Prototypes/Magic/` (`18` images) and `Assets/Weapon Prototypes/Melee/` (`23` images) across commits `897f20a`, `ddf30b8`, `9ea08b0`, and `42a9cb1`, completing Blender modeling reference links for all 50 weapons:
- `897f20a` — Added initial 12 weapon prototype turnaround sheets and linked them in notes.
- `ddf30b8` — Added 15 more weapon prototypes (completed `25/25` magic weapons + `6` melee weapons).
- `9ea08b0` — Added 13 melee weapon prototypes (`49/50` complete).
- `42a9cb1` — Added final melee prototype (`stoneguard_buckler_flanged_mace.jpg`, `50/50` complete).

---

## [2026-12-15] — Cleanup & Initial GitHub Sync (`f6f97df` → `652c50e`)
- `5d9e6c5` — Initialized Git repository and pushed the English Obsidian GDD vault (10 elements, 10 core spells, 19 initial weapons, 9 Blender reference sheets in `Assets/Weapons/`, `.base` catalogs, and roadmap) to `origin/main`.
- `3ca7846` & `652c50e` — Removed default empty placeholder bases (`Sin título.base`, `Sin título 1.base`).

---

## Related
- [[00 - Project Index (GDD)]]
- [[Design Dashboard.base]]
- [[Spells Catalog.base]]
- [[Magic Weapons Catalog.base]]
- [[Melee Weapons Catalog.base]]
