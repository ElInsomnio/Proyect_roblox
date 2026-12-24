---
type: area
area_order: 1
level_range: "1 – 3"
biome: Meadow Valley & Village
zone_type: Safe Hub / Tutorial
boss_or_elite: Wooden Sparring Automaton
status: complete
tags:
  - area
  - starter
  - hub
---

# Area 1: Meadowvale Haven

> [!info] Zone Overview
> A peaceful emerald wildflower valley and cobblestone village serving as the player's starting hub. Introduces core movement, **Parry (`F`)**, **[[Prismatic Aegis]]**, **[[Stillness Veil]]**, and everyday village errands without throwing players into chaotic combat.

---

## 1. Visual Representation & Atmosphere

![Area 1 Concept](../../Assets/Areas/area_1_meadowvale_haven.jpg)

### Zone Layout (Top-Down Flow)
```mermaid
flowchart TD
    S["Spawn: Village Inn & Hearth"] --> SQ["Cobblestone Square\n(Errand Board & Smithy)"]
    SQ --> ST["Overgrown Hero Statue\n(Folklore Secret)"]
    SQ --> TY["Timber Training Yard\n(Sparring Automaton)"]
    SQ --> BR["Stone Arch Bridge\n(Clear Stream)"]
    BR --> OUT["Meadow Outskirts\n(Stray Briar Boars)"]
    OUT --> A2["Path to Area 2:\nWhispering Birchwood"]
```

### Roblox Visual Direction
- **Palette & Lighting:** Warm morning sunlight (`ClockTime = 9.5`), soft sky-blue `Atmosphere`, gentle `Bloom` on wildflowers and forge embers.
- **Terrain & Props:** Lush grass terrain blended with cobblestone paths, timber-and-slate cottages, a glowing blacksmith anvil, clear shallow water under a moss-trimmed stone bridge, and a weathered hero statue waiting to be cleaned.

---

## 2. Detailed Enemy & Training Roster

| Enemy / Target | Level | HP / Posture | Combat Role | Attacks & Telegraphs | Counterplay & Drops |
| :--- | :-: | :-: | :--- | :--- | :--- |
| **Wooden Sparring Automaton** | 1 | `120 HP` / `80 Pos` | Tutorial Construct (Non-lethal) | Cycles between **passive block**, a slow **overhead wooden swing** (amber flash `0.6s`), and a light **practice Aether bolt** every `5s`. | Teaches **M2 Guard Break**, **Timed Parry (`F`)**, and **Spell Parry**. Resets HP automatically; drops `0` gold. |
| **Stray Briar Boar** | 2–3 | `65 HP` / `45 Pos` | Outskirts Beast | Paws the ground (`0.7s` dust telegraph) before a straight **tusk charge**; follows with a short head-butt. | **Parry (`F`)** staggers it instantly; **Dash (`Q`)** sideways to punish its recovery. Drops *Tough Hide*, *Boar Fang*, `4–6` Silver. |

---

## 3. Quests & Secrets
- **Guild Orientation:** Speak with the Training Mentor to unlock [[Vanguard Longsword]], [[Apprentice Oak Staff]], [[Aether Lance]], and [[Prismatic Aegis]].
- **Folklore Errand — *The Forgotten Statue*:** Clear vines from the Hero Statue and cast [[Ephemeral Garden]] (or polish it) to earn a lore entry and early **[[Folklore]]** mastery.

---

## Connections
- **Next Area:** [[Area 2 - Whispering Birchwood]]
- **Hubs:** [[World Map & Regions]] | [[Areas Catalog.base]]
