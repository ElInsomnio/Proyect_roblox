---
type: spell
element: Ember
role: Offensive
tier: Basic-Advanced
mana_cost: 45
cast_time: "1.10s"
cooldown: "10.0s"
posture_damage: Medium
status: design
vfx_palette: "Magma Orange / Charcoal Ash"
tags:
  - spell
  - ember
  - fire
  - offensive
---

# Crucible Wave

> [!info] Concept
> Sweeping projection of superheated astral flame. Trades cast speed for wide frontal cone coverage, area denial, and persistent Burn pressure.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Ember]] ([[Elements Master List]])
- **Tactical Role:** Frontal Cone Burst / Area Denial
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Wide Frontal Cone (`~28 studs` reach, `60°` arc)
- **Mana Cost:** `45`
- **Startup Time:** `1.10s` (turn speed slowed during charge)
- **Recovery Time:** `0.45s`
- **Cooldown:** `10.0s`
- **Barrier / Posture Damage:** Medium + inflicts **Burn** (`4s` light DoT preventing passive regen).

---

## 2. Mechanics & Variants
- **Area Pressure:** Punishes sloppy linear charges and clears ice terrain.
- **Elemental Reaction:** Striking [[Frost Shards]] ice patches spawns a `2.5s` **Flash Steam** cloud blocking sightlines.
- **Counterplay:**
  - *Vs Melee:* During the `1.10s` spiral charge, close fighters can interrupt with M2 or dash behind/outside the `60°` cone.
  - *Vs Mage:* Stay beyond `28 studs` or block the cone with a [[Basalt Ram]] stone pillar.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Design
> Avoids generic orange fireballs. Uses **twin ascending ash-and-ember spirals** at the staff tip unleashing a **layered magma-white cone bordered by dark soot rings**.

### Visual Phases (Roblox VFX)
1. **Startup:** Two helical ribbons of orange flame and dark ash coil around the staff focus into a bright white-hot bead.
2. **Active:** Nested cone `MeshParts` with scrolling UV flame textures (white core, magma orange body) flanked by thin smoke rings that keep the caster's center view clear.
3. **Hit:** Tiny clinging ember particles stick to hit targets for `4s` to signal Burn status.
4. **End:** Slow buoyant sparks drift upward while ground glow fades.

### Sound Design (SFX)
- **Cast:** Deep forge intake whoosh.
- **Active:** Broad roaring flame burst with crackling embers.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** `GetPartBoundsInBox` filtered by `DotProduct >= cos(30°)` plus `Raycast` occlusion check so stone pillars and walls properly block the flame wave.

---

## Related
- [[Ember]]
- [[Frost Shards]]
- [[Spells Catalog.base]]
