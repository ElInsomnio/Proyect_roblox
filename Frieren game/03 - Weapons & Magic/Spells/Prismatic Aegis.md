---
type: spell
element: Aether
role: Defensive
tier: Basic
mana_cost: "8/s + impact"
cast_time: "0.12s"
cooldown: "0.8s (3.5s on break)"
posture_damage: N/A
status: prototype_ready
vfx_palette: "Aquamarine / Pale Gold"
tags:
  - spell
  - aether
  - defensive
  - prototype
---

# Prismatic Aegis

> [!info] Concept
> The standard defensive spell against ranged energy attacks. Projects interlocking plates of solidified mana that absorb incoming spells efficiently, at the cost of high vulnerability to heavy physical strikes.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Aether]] ([[Elements Master List]])
- **Tactical Role:** Defensive / Projectile Mitigation
- **Primary Stat:** Mind / Arcane Mastery
- **Targeting Mode:** Directional (`110°` front arc) or Full Dome (`360°` holding `Shift`)
- **Mana Cost:**
  - *Directional:* `8/s` sustained + mana cost scaled to absorbed spell strength.
  - *Full Dome:* `24/s` sustained (emergency only).
- **Startup Time:** `0.12s` (fast reactive deployment)
- **Recovery Time:** `0.15s` on release
- **Cooldown:** `0.8s` normal | `3.5s` if shattered
- **Critical Weakness:** Suffers **`2.5x` structural/mana drain** against heavy melee weapons and physical earth spells ([[Basalt Ram]]).

---

## 2. Mechanics & Variants
- **Arcane Shield Parry:** Deploying Prismatic Aegis within `0.20s` before a magic projectile hits cuts the impact mana cost in half.
- **Angle Mind-Games:** Directional mode protects your camera front while leaving your flanks open to fast dash angles.
- **Counterplay:**
  - *Vs Melee:* Close distance and land an M2 or leaping Weapon Art (e.g., *Thunderfall Cleave*) to shatter the barrier and stun the caster for `0.8s`.
  - *Vs Mage:* Break it with [[Basalt Ram]] physical mass or flank around the `110°` arc.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Design
> Avoids flat glowing hexagons. Uses **layered 3D beveled rhombus and pentagon scales** in aquamarine with pale gold filigree edges.

### Visual Phases (Roblox VFX)
1. **Startup:** Three central rhombus plates fan outward from the caster's palm/staff into a sleek curved shield (`ForceField` material + custom geometric trim).
2. **Active:** Edges pulse softly; when hit, a **ripple ring radiates from the exact impact coordinate** while nearby scales shudder slightly.
3. **Hit / Break:** On shatter, plates fracture outward into translucent triangles that dissolve into light dust.
4. **End:** Plates fold neatly back into the caster's focus over `0.18s`.

### Sound Design (SFX)
- **Cast:** Clean crystalline lock-in chime + subtle low hum.
- **Magic Block:** Crisp quartz tuning-fork ring.
- **Physical Shatter:** Heavy glass fracture burst.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Virtual shield collider welded/updated relative to `HumanoidRootPart` horizontal look vector, placed in a dedicated `CollisionGroup` to intercept enemy projectile `Raycast` checks.

---

## Related
- [[Aether Lance]]
- [[Mana, Suppression & Defensive Magic]]
- [[Magic vs Melee Balance]]
- [[Spells Catalog.base]]
