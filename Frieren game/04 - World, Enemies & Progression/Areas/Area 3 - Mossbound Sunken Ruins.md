---
type: area
area_order: 3
level_range: "7 – 11"
biome: Sunken Limestone Ruins & Crypt
zone_type: Ruins / Mini-Dungeon
boss_or_elite: Vault Overseer Construct
status: complete
tags:
  - area
  - ruins
  - dungeon
---

# Area 3: Mossbound Sunken Ruins

> [!info] Zone Overview
> Ancient overgrown limestone colonnades half-sunken into a quiet forest basin. Introduces **armor vs. posture mechanics**, **treasure Mimic Chests**, and a compact **two-room puzzle crypt** guarded by a Mini-Boss.

---

## 1. Visual Representation & Atmosphere

![Area 3 Concept](../../Assets/Areas/area_3_mossbound_ruins.jpg)

### Zone Layout (Top-Down Flow)
```mermaid
flowchart TD
    A2["From Area 2: Whispering Birchwood"] --> OC["Overgrown Courtyard\n(Shattered Colonnades)"]
    OC --> CH["Side Alcove\n(Real Chests & Mimic Chests)"]
    OC --> OB["Rune Obelisk Gate\n(Aether/Melee Switch)"]
    OB --> CR["Sunken Crypt Hall\n(Blue Braziers & Knights)"]
    CR --> MB["Mini-Boss Chamber:\nVault Overseer Construct"]
    MB --> A4["Ascent to Area 4:\nAmberleaf Gorge"]
```

### Roblox Visual Direction
- **Palette & Lighting:** Cool shaded emerald-and-slate stone (`ClockTime = 16.0` outside; dim blue-cyan `PointLight` braziers inside the crypt).
- **Terrain & Props:** Sunken limestone pillars draped in hanging ivy, cracked flagstone plazas, faintly humming cyan rune obelisks, ornate wooden chests tucked in alcoves, and sealed stone archways.

---

## 2. Detailed Enemy Roster

| Enemy | Level | HP / Posture | Combat Role | Attacks & Telegraphs | Counterplay & Drops |
| :--- | :-: | :-: | :--- | :--- | :--- |
| **Ruin Stone Sentinel** | 7–9 | `170 HP` / `120 Pos` | Armored Golem | Resistant (`-35%`) to light energy darts; delivers wide **stone-fist sweep** (`0.85s`) and **overhead crush** (`1.1s`). | Weak to **Heavy Strength weapons** (Greataxe/Maul) and **[[Basalt Ram]]**; dodge behind overhead crush. Drops *Runic Stone Core*, `15–20` Silver. |
| **Animated Knight Husk** | 8–10 | `115 HP` / `85 Pos` | Technical Duelist | Wields sword & shield in a **3-hit combo** (`M1-M1-M2`), raises shield to block between chains, and punishes reckless M1 spam. | Bait its M2 finisher and **Parry (`F`)** or break its guard with your own **M2**. Drops *Tarnished Steel Shard*, `16–22` Silver. |
| **Mimic Chest *(Iconic)*** | 9 | `130 HP` / `60 Pos` | Ambush Trap (`30%` of chests) | Disguised as a normal chest (gives away a faint breathing creak or can be spotted with **Folklore** inspection). Opening triggers a **bite grapple**! | Mash escape QTE or have a teammate strike it to pull you free; weak to **[[Ember]]** and heavy hits. Drops *Funny Cosmetic Hat / Rare Grimoire Scrap*, `35` Silver. |
| **Vault Overseer Construct *(Mini-Boss)*** | 11 | `380 HP` / `160 Pos` | Crypt Guardian | **Phase 1:** Shield-arm slam + sweeping **cyan Aether beam** (`1.0s` charge, crouch/dash behind pillar). **Phase 2 (`<50%` HP):** Activates **Prismatic Aegis** while summoning 2 stone pillars. | Use stone pillars as cover against its beam, then shatter its barrier with heavy melee or [[Basalt Ram]] for a **Riposte** window. Drops *Overseer Core*, *Rare Weapon Upgrade Stone*, `65` Silver. |

---

## Connections
- **Previous:** [[Area 2 - Whispering Birchwood]]
- **Next:** [[Area 4 - Amberleaf Gorge & Watchtower]]
- **Hubs:** [[World Map & Regions]] | [[Areas Catalog.base]]
