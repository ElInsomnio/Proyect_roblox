---
type: spell
element: Basalt
role: Control
tier: Intermediate
mana_cost: 30
cast_time: "0.65s"
cooldown: "8.0s"
posture_damage: High
status: design
vfx_palette: "Luminous Ochre / Dark Slate Gray"
tags:
  - spell
  - basalt
  - control
---

# Tectonic Surge

> [!info] Concept
> Stamps the earth to drive a forward line of four erupting polygonal monoliths, popping grounded opponents upward and cracking their guard.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Basalt]] ([[Elements Master List]])
- **Tactical Role:** Control / Line Knockup
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground-bound line (`32 studs` length, `5 studs` wide, `4` sequential pillars)
- **Mana Cost:** `30`
- **Startup Time:** `0.65s` (requires solid ground; `50%` walk speed)
- **Recovery Time:** `0.30s`
- **Cooldown:** `8.0s`
- **Barrier / Posture Damage:** High (`2.2x` vs [[Prismatic Aegis]])

---

## 2. Mechanics & Variants
- **Standard Cast:** Erupts 4 stone monoliths sequentially every `0.12s` along a `32-stud` forward line. Enemies hit are popped `7 studs` upward, interrupting grounded actions and draining heavy posture.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Side-dash (`Q`) perpendicular to the glowing ochre ground crack during the `0.65s` stamp telegraph.
  - *Vs Mage:* Airborne casters using [[Zephyr Ascent]] or [[Gale]] leaps avoid the ground-bound pillars completely.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **asymmetrical dark-slate polygonal monoliths** erupting from **luminous ochre ground cracks**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.65s`, the caster raises and stamps one foot; a `32-stud` jagged **luminous ochre fissure** (`Decal` / flat `Neon` strip) races forward along the terrain while pebbles rattle upward and a `PointLight` (`#CA8A04`, `Range: 10`, `Brightness: 1.8`) tracks the stamp.
2. **Active & Hit (Release VFX):** Every `0.12s`, a `6-stud`-tall **dark-slate polygonal monolith** (`MeshPart`, tapered chiseled sides with glowing ochre veins) bursts `0.15s` upward out of the fissure, kicking up a ring of gray dust (`ParticleEmitter`, `12` puffs) and `10` ochre sparks. Targets hit receive an upward velocity impulse and a `0.14s` camera jolt (`0.3` amplitude).
3. **End (Decay):** Each pillar lingers for `1.4s` (briefly blocking low bolts) before sinking smoothly back into the ground over `0.4s`.

### Sound Design (SFX)
- **Cast:** Heavy boot-stomp followed by a tearing stone-crack.
- **Travel / Channel:** Four rhythmic tectonic thuds (`0.12s` apart).
- **Hit / Block:** Blunt rock uppercut slam.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** `4` sequential server `GetPartBoundsInBox` (`5 x 6 x 5 studs`) checks along terrain raycasts.
- **Replication:** Server sends line origin and yaw; clients animate sequential `TweenService` pillar rises.

---

## Related
- [[Basalt]]
- [[Basalt Ram]]
- [[Magic vs Melee Balance]]
- [[Spells Catalog.base]]
