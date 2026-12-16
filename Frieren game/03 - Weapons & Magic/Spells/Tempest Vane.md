---
type: spell
element: Gale
role: Control
tier: Master
mana_cost: 72
cast_time: "1.20s"
cooldown: "26.0s"
posture_damage: High
status: design
vfx_palette: "Mint Green / Silver-White"
tags:
  - spell
  - gale
  - control
  - master
---

# Tempest Vane

> [!info] Concept
> Summons an ascending silver-and-mint cyclone column that draws nearby foes inward, suspends them briefly in turbulent air, and flings them outward at its climax.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Gale]] ([[Elements Master List]])
- **Tactical Role:** Control / Group Displacement
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground-targeted AoE (`16 studs` radius, `2.2s` active cyclone, up to `50 studs` range)
- **Mana Cost:** `72`
- **Startup Time:** `1.20s` (`35%` walk speed)
- **Recovery Time:** `0.40s`
- **Cooldown:** `26.0s`
- **Barrier / Posture Damage:** High (at final outward fling; interrupts casts during suspension)

---

## 2. Mechanics & Variants
- **Standard Cast:** Marks a `16-stud` wind-vane ring. At `1.20s`, a `22-stud`-tall cyclone erupts for `2.2s`, pulling enemies toward the center and lifting them `8 studs` off the ground before blasting them outward `18 studs` at the end.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Dash (`Q`) out of the `16-stud` ground ring during `1.20s`, or brace with [[Ochre Bulwark]]'s posture stability.
  - *Vs Mage:* Use [[Thunderhead Step]] or [[Draft Step]] to escape the outer pull before lifting begins.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **stacked concentric airflow rings** and **spiraling silver-white feather wisps**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `1.20s`, `3` **mint-green concentric airflow rings** (`16 studs` wide) spin rapidly across the target ground while leaves/dust spiral inward and a `PointLight` (`#34D399`, `Range: 20`, `Brightness: 2.2`) illuminates the eye of the wind.
2. **Active & Hit (Release VFX):** At `1.20s`, a `22-stud`-tall **conical silver-white cyclone** (`3` nested rotating `MeshPart` wind-ribbons + `ParticleEmitter` of `25` swirling feather wisps) roars upward for `2.2s`. At `3.40s`, the cyclone violently snaps outward into a `16-stud` **mint-green pressure ring**, flinging suspended foes away with a crisp `0.2s` camera shake (`0.4` amplitude).
3. **End (Decay):** Residual wind ribbons unwind skyward and fade over `0.45s`.

### Sound Design (SFX)
- **Cast:** Rising gale-whistle building pressure over `1.20s`.
- **Travel / Channel:** Roaring tornado wind-tunnel loop (`2.2s`).
- **Hit / Block:** Explosive air-cannon boom on the final outward fling.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `GetPartBoundsInRadius` (`16 studs`) ticked every `0.15s` for inward pull + final radial impulse at `2.2s`.
- **Replication:** `RemoteEvent` spawns cyclone `Model`; client smoothly rotates nested `MeshPart` ribbons on `RenderStepped`.

---

## Related
- [[Gale]]
- [[Zephyr Ascent]]
- [[Shear Gust]]
- [[Spells Catalog.base]]
