---
type: spell
element: Gale
role: Control
tier: Intermediate
mana_cost: 26
cast_time: "0.40s"
cooldown: "7.0s"
posture_damage: Medium
status: design
vfx_palette: "Mint Green / Silver-White"
tags:
  - spell
  - gale
  - control
---

# Shear Gust

> [!info] Concept
> Fires a wide, razor-thin crescent of pressurized wind that shoves rushing fighters back, deflects light arrows, and fans Ember sparks wider.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Gale]] ([[Elements Master List]])
- **Tactical Role:** Control / Repulsion & Deflection
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Wide linear wave (`9 studs` wide, `38 studs` range, `140 studs/s`)
- **Mana Cost:** `26`
- **Startup Time:** `0.40s` (`80%` walk speed)
- **Recovery Time:** `0.25s`
- **Cooldown:** `7.0s`
- **Barrier / Posture Damage:** Medium (pushes foes back `12 studs`; widens *Searing Draft* sparks on burning targets)

---

## 2. Mechanics & Variants
- **Standard Cast:** Sends a `9-stud`-wide wind crescent forward. Deals low HP damage, shoves enemies back `12 studs`, and knocks aside `Basic` physical/light projectiles in its path. Hitting a burning target triggers *Searing Draft* for bonus knockback (`+5 studs`) and wider ember sparks.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* **Block** or **Parry (`F`)** to halve the `12-stud` knockback and keep pressure on the mage.
  - *Vs Mage:* Heavy [[Basalt]] projectiles like [[Basalt Ram]] plow straight through the wind crescent without deflection.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **layered silver-white airflow crescents** and **mint-green spiral wisps**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.40s`, `2` **concentric mint-green airflow rings** spin vertically in front of the caster's staff/hands, drawing `8` silver-white feather wisps inward while a `PointLight` (`#34D399`, `Range: 9`, `Brightness: 1.6`) pulses softly.
2. **Active & Hit (Release VFX):** At `0.40s`, a `9-stud`-wide curved **silver-white wind crescent** (`MeshPart` arc, `Transparency: 0.35`, scrolling wind `Texture`) slices forward with `3` mint-green `Trail` ribbons along its tips. On hit, it bursts into a swirling `6-stud` vortex of white air-streaks and pushes the target back; if *Searing Draft* triggers, `12` bright magma sparks fan outward in a `90°` cone.
3. **End (Decay):** At `38 studs`, the crescent thins to `Transparency = 1` over `0.25s`.

### Sound Design (SFX)
- **Cast:** Rapidly drawn bowstring-like air compression.
- **Travel / Channel:** Resonant rushing gale whistle.
- **Hit / Block:** Heavy *thump-whoosh* gust impact.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Stepped `GetPartBoundsInBox` (`9 x 4 x 2 studs`) + projectile intercept check for `Basic` bolts.
- **Replication:** `UnreliableRemoteEvent` syncs crescent trajectory; knockback impulse applied server-side.

---

## Related
- [[Gale]]
- [[Zephyr Ascent]]
- [[Cinder Skim]]
- [[Spells Catalog.base]]
