---
type: spell
element: Gale
role: Support
tier: Advanced
mana_cost: 38
cast_time: "0.55s"
cooldown: "16.0s"
posture_damage: N/A
status: design
vfx_palette: "Mint Green / Silver-White"
tags:
  - spell
  - gale
  - support
---

# Tailwind Chorus

> [!info] Concept
> Surrounds the caster and nearby allies with concentric mint-green airflow rings, granting swift footing and feather-light leaps for eight seconds.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Gale]] ([[Elements Master List]])
- **Tactical Role:** Support / Party Mobility
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Radial ally buff (`16 studs` radius around caster, `8.0s` duration)
- **Mana Cost:** `38`
- **Startup Time:** `0.55s` (`90%` walk speed)
- **Recovery Time:** `0.20s`
- **Cooldown:** `16.0s`
- **Barrier / Posture Damage:** N/A (grants `+20%` Sprint Speed and `-25%` Jump Gravity to allies)

---

## 2. Mechanics & Variants
- **Standard Cast:** Pulses an inspiring wind aura out to `16 studs`. All allies inside gain `+20%` sprint speed, `+10%` dash distance, and reduced jump gravity for `8.0s`.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Use [[Frost]] slows like [[Rime Touch]] or [[Permafrost Ring]] to strip the speed advantage.
  - *Vs Mage:* Heavy aerial punishers or [[Astral]] gravity wells ([[Eventide Well]]) ground low-gravity jumpers.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **ascending mint-green airflow rings** and **silver-white ankle wisps**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.55s`, `3` **concentric mint-green rings** expand outward from the caster's chest while a `PointLight` (`#A7F3D0`, `Range: 14`, `Brightness: 1.8`) pulses gently.
2. **Active & Hit (Release VFX):** At `0.55s`, a `16-stud` silver-white wind ripple sweeps across the ground; every buffed ally receives a subtle `2-stud` **mint-green airflow ring** orbiting their ankles and `2` trailing silver-white feather wisps (`ParticleEmitter`, `Rate: 6`) for `8.0s`.
3. **End (Decay):** At `8.0s`, the ankle rings spin upward and fade out over `0.3s`.

### Sound Design (SFX)
- **Cast:** Uplifting harmonic wind-chime chord.
- **Travel / Channel:** Faint, airy breeze rustle on buffed players.
- **Hit / Block:** N/A.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `GetPartBoundsInRadius` (`16 studs`) ally filter at `0.55s` applying `TailwindBuff` (`8.0s`).
- **Replication:** `RemoteEvent` attaches/detaches client ankle ring VFX to affected players.

---

## Related
- [[Gale]]
- [[Zephyr Ascent]]
- [[Draft Step]]
- [[Spells Catalog.base]]
