---
type: spell
element: Gale
role: Mobility / Utility
tier: Intermediate
mana_cost: "12 + 10/s"
cast_time: "0.35s"
cooldown: "6.0s"
posture_damage: N/A
status: design
vfx_palette: "Mint Green / Silver-White"
tags:
  - spell
  - gale
  - mobility
  - flight
---

# Zephyr Ascent

> [!info] Concept
> Aerodynamic levitation spell built for crossing chasms, vertical exploration, and brief tactical repositioning—carefully constrained so aerial casters cannot cheese melee fighters.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Gale]] ([[Elements Master List]])
- **Tactical Role:** Exploration / Short Combat Reposition
- **Primary Stat:** Mind / Arcane Mastery
- **Targeting Mode:** Self Toggle / Hold Airborne
- **Mana Cost:** `12` activation + `10/s` (`18/s` while tagged in active combat)
- **Startup Time:** `0.35s`
- **Cooldown:** `6.0s` upon landing or knockdown.

---

## 2. Balance Rules (Keeping Melee Fair)
1. **Combat Altitude Ceiling:** While tagged in combat (`8s` timer), max hover height is capped at `~18 studs` above terrain (within reach of leaping Weapon Arts and ranged disruption). Out of combat, full gliding unlocks across cliffs and ruins.
2. **Air Knockdown:** Cannot deploy Full Dome [[Prismatic Aegis]] mid-air without dropping; taking any heavy hit knocks you down (`0.6s` landing vulnerability).
3. **Rapid Combat Drain:** Sustained hovering drains mana fast, starving your offensive and defensive pool.

---

## 3. Original VFX & SFX Plan (Roblox)

### Visual Phases (Roblox VFX)
1. **Startup:** Twin mint-green airflow rings expand horizontally beneath the boots as the caster lifts smoothly.
2. **Active:** Soft silver-white wind ribbons trail behind the ankles; accelerating spawns clean burst rings.
3. **End / Knockdown:** Rings unravel into a quick downward gust swirl on touchdown.

### Sound Design (SFX)
- **Activate:** Ascending harmonic wind rush.
- **Hover:** Very subtle ambient breeze loop (non-intrusive).

---

## 4. Implementation Notes (Luau)
- **Physics:** Client `LinearVelocity` / `AlignPosition` paired with strict server altitude/speed checks (`IsFlying` + `InCombat` state validation) to block fly exploits.

---

## Related
- [[Gale]]
- [[Magic vs Melee Balance]]
- [[World Map & Regions]]
- [[Spells Catalog.base]]
