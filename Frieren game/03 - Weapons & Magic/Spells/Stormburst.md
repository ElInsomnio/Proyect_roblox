---
type: spell
element: Storm
role: Offensive
tier: Basic-Advanced
mana_cost: 42
cast_time: "0.95s"
cooldown: "9.0s"
posture_damage: High
status: design
vfx_palette: "Electric Amber / Violet-White"
tags:
  - spell
  - storm
  - lightning
  - offensive
---

# Stormburst

> [!info] Concept
> Elemental storm conjuration that charges static over a target zone and drops a rapid trio of fractal lightning bolts. Punishes static guarding, clustered enemies, and frosted targets.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Storm]] ([[Elements Master List]])
- **Tactical Role:** Ground AoE / Posture Shock
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground AoE (`~45 studs` range, `12 studs` radius)
- **Mana Cost:** `42`
- **Startup Time:** `0.95s` (clear ground telegraph)
- **Recovery Time:** `0.40s`
- **Cooldown:** `9.0s`
- **Barrier / Posture Damage:** **High** (each strike shocks posture).

---

## 2. Mechanics & Variants
- **Triple Strike:** Fires `3` sequential bolts inside the marked ring (`0.15s` apart). Rewards predicting enemy movement rather than instant unavoidable hits.
- **Elemental Reaction:** Deals `+15%` bonus **Posture** damage to targets chilled by [[Frost Shards]] or standing in water.
- **Counterplay:**
  - *Vs Melee:* Seeing the `0.95s` warning triangle gives ample time to Dash (`Q`) clear or interrupt the caster at close range. **Cannot be parried.**
  - *Vs Mage:* Requires emergency Full Dome [[Prismatic Aegis]] (expensive) or dashing out.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Design
> Avoids plain vertical blue beams or black orbs. Uses an **inverted electric-amber rune triangle** on the terrain and jagged **violet-white fractal arcs**.

### Visual Phases (Roblox VFX)
1. **Startup:** An inverted amber rune triangle traces onto the ground beneath the target area while small static sparks rise upward (`0.95s` fair warning).
2. **Active:** Three segmented `Beam` bolts with angular jitter snap down from `35 studs` overhead.
3. **Hit:** Tight ground shock ring + bouncing spark particles + `2.0s` faint ozone scorch decal.
4. **End:** Thin bluish static wisps curl upward over `0.6s`.

### Sound Design (SFX)
- **Cast:** Rising electric capacitor whine.
- **Impact:** Three sharp snaps capped by a tight, punchy thunder crack.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `Workspace:GetPartBoundsInRadius()` checked on each of the `3` pulses using the locked ground coordinate from cast start.

---

## Related
- [[Storm]]
- [[Frost Shards]]
- [[Spells Catalog.base]]
