---
type: spell
element: Frost
role: Control / Offensive
tier: Basic
mana_cost: 22
cast_time: "0.45s"
cooldown: "5.0s"
posture_damage: Low-Medium
status: design
vfx_palette: "Glacial Turquoise / Snow White"
tags:
  - spell
  - frost
  - ice
  - control
---

# Frost Shards

> [!info] Concept
> Condenses ambient air into a three-needle fan of crystalline ice. Moderate damage is paired with **Frost slow** and slick ground decals to check aggressive melee approaches.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Frost]] ([[Elements Master List]])
- **Tactical Role:** Movement Control / Anti-Rush
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** 3-projectile frontal fan (`-8°`, `0°`, `+8°`)
- **Mana Cost:** `22`
- **Startup Time:** `0.45s`
- **Recovery Time:** `0.25s`
- **Cooldown:** `5.0s`
- **Barrier / Posture Damage:** Low–Medium (applies `20%` slow for `2.5s` if `2+` shards land).

---

## 2. Mechanics & Variants
- **Terrain Coating:** Impact spots leave small `3.5s` frost patches applying *Chilled/Wet* status (enabling Conductive Shatter combos with [[Stormburst]]).
- **Counterplay:**
  - *Vs Melee:* Individual ice needles can be **Parried (`F`)** or dodged diagonally.
  - *Vs Mage:* [[Crucible Wave]] melts ground frost instantly into steam.

---

## 3. Original VFX & SFX Plan (Roblox)

### Visual Phases (Roblox VFX)
1. **Startup:** Swirl of glacial turquoise mist forms **three asymmetric faceted crystals** in an arc before the staff.
2. **Active:** Needles streak forward trailing white frost dust and tiny tumbling ice flecks.
3. **Hit:** Shatters into turquoise crystal splinters and leaves a flat translucent frost crack decal (`3.5s` fade).

### Sound Design (SFX)
- **Cast:** Crisp crystalline freezing chime.
- **Hit:** Sharp ice-shatter snap.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** `3` independent stepped `Raycast` lines (`-8°`, `0°`, `+8°`) evaluated in server `MagicService`.

---

## Related
- [[Frost]]
- [[Stormburst]]
- [[Crucible Wave]]
- [[Spells Catalog.base]]
