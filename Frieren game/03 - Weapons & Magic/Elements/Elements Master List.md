---
type: system
category: magic
status: complete
priority: high
tags:
  - elements
  - vfx
  - magic
  - balance
---

# Elements Master List & VFX Rules

> [!important] Original Identity & Anti-Copyright
> Every element in this RPG has a **distinctive color palette**, **original geometric rune signature**, and **clear combat role**. This avoids copying anime spell circles or flat hexagonal shields while ensuring players can read incoming magic in under `100 ms` during fast PvP/PvE fights.

---

## 1. Complete List of Game Elements (10 Schools)

### Core Combat Elements (Available Early–Mid Game)

| # | Element | Tactical Role | VFX Color Palette | Original Rune Geometry | Key Strength | Key Weakness / Counter |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **[[Aether]]** *(Pure Arcane)* | Precision, Barriers, Aura Stealth | Cobalt Blue / Aquamarine / Pale Gold | Concentric **Octagons & Rhombuses** | Fast cast, versatile, strong anti-magic defense | Barriers shatter easily vs **Basalt** & heavy melee |
| 2 | **[[Storm]]** *(Fulmen)* | Fast AoE, Posture Shock | Electric Amber / Violet-White | **Inverted Triangles** & Fractal Arcs | Multi-hit pressure; bonus posture damage on wet/frosted foes | Shorter range than Aether; clear ground telegraphs |
| 3 | **[[Ember]]** *(Astral Flame)* | Sustained Burn, Area Denial | Magma Orange / White Core / Charcoal Ash | **Double Spirals** & Burning Rings | High cone/area damage; melts Frost surfaces | High mana cost; slower startup telegraphs |
| 4 | **[[Basalt]]** *(Lithomancy)* | Physical Mass, Terrain Cover | Luminous Ochre / Dark Slate Gray | **Polygonal Monoliths** & Ground Cracks | **2.2x–2.5x damage vs Aether barriers**; blocks projectiles | Slower projectile speed; dodgeable or deflectable by heavy melee |
| 5 | **[[Frost]]** *(Glacial)* | Crowd Control, Slows, Terrain | Glacial Turquoise / Snow White | **Asymmetric Crystals** & Cold Mist | Slows aggressive rushers; sets up Storm combos | Melted by Ember; lower raw burst damage |
| 6 | **[[Gale]]** *(Zephyr)* | Mobility, Repulsion, Deflection | Mint Green / Silver-White | **Concentric Airflow Rings** & Feather Wisps | Creates spacing vs melee; enables brief flight/glide | Low direct HP damage; heavy strikes knock flyers down |

### Specialized & Auxiliary Schools (Mid–Endgame / Role-Specific)

| # | Element | Tactical Role | VFX Color Palette | Original Rune Geometry | Key Strength | Key Weakness / Counter |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |
| 7 | **[[Radiance]]** *(Sacred Grace)* | Healing, Cleanse, Anti-Fiend | Warm Ivory / Soft Gold / Pearl | **Solar Halos** & Ascending Petals | Cleanses curses/burn/frost; `+20%` posture break vs Fiends | Longer cast times; **forbidden to Fiend race** |
| 8 | **[[Umbra]]** *(Hex & Blood-Thread)* | Precision Bleed, Decoys, Threads | Deep Crimson / Charcoal / Plum | **Jagged Crescents** & Woven Filaments | Pierces passive guard; unpredictable close-mid angles | Weak to **Radiance** purification; fragile defense |
| 9 | **[[Astral]]** *(Gravity & Void)* | Endgame Spatial Control | Deep Indigo / Starlight Cyan | **Orbiting Rings** & Lens Distortion | Controls groups with gravity wells and pull/push fields | Huge cooldown & mana cost; requires setup |
| 10 | **[[Folklore]]** *(Minor Craft)* | Camp Utility, Detection, Lore | Pastel Spring / Firefly Gold | **Floating Threads** & Soft Fireflies | Doubles camp regen, detects Mimics, preserves gear | **Zero direct combat damage**; disabled in active PvP |

---

## 2. Elemental Reactions (Clean & Readable)

To keep combat skill-based rather than a messy particle spam fest, reactions trigger cleanly without blinding effects:

1. **Frost + Storm (*Conductive Shatter*):** Hitting a frosted/wet target with **Storm** deals `+15%` bonus **Posture** damage.
2. **Ember + Frost (*Flash Steam*):** **Ember** melts **Frost** ground patches into a `2.5s` steam cloud that breaks line-of-sight (useful to counter vision-lock spells).
3. **Basalt vs Aether Barriers (*Kinetic Breach*):** All **Basalt** projectiles count as real physical mass, dealing `2.2x–2.5x` structural/mana drain against [[Prismatic Aegis]].
4. **Radiance vs Umbra (*Sanctified Purge*):** **Radiance** removes bleed/hex debuffs from allies and inflicts extra posture drain on Fiends and Umbra summons.
5. **Gale + Ember (*Searing Draft*):** Pushing a burning target with **Gale** slightly widens the ember spark burst on impact (minor bonus knockback).

---

## 3. Roblox VFX Performance Standards
- **Emitter Cap:** Max `2–3` main particle emitters per spell phase + `1` temporary `PointLight` (shadows disabled for performance).
- **Visual Clarity:** No basic spell may obscure more than `30%` of the opponent's screen; dangerous casts must be readable by **silhouette, color, and audio cue**.
- **Low GFX Setting:** Disables secondary embers, ambient petals, and residual mist while preserving hitboxes and warning decals.

---

## Related
- [[Elements Catalog.base]]
- [[Spells Catalog.base]]
- [[Magic & Grimoire System]]
- [[00 - Project Index (GDD)]]
