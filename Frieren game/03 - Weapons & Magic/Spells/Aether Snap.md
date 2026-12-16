---
type: spell
element: Aether
role: Control
tier: Basic
mana_cost: 12
cast_time: "0.25s"
cooldown: "3.0s"
posture_damage: Low
status: design
vfx_palette: "Cobalt Blue / Aquamarine / Pale Gold"
tags:
  - spell
  - aether
  - control
---

# Aether Snap

> [!info] Concept
> A crisp, low-commitment telekinetic pulse designed to interrupt greedy spell startups and nudge rushing duelists out of rhythm.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Aether]] ([[Elements Master List]])
- **Tactical Role:** Control / Interrupt
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Instant narrow forward ray (`22 studs`)
- **Mana Cost:** `12`
- **Startup Time:** `0.25s` (full walk speed)
- **Recovery Time:** `0.20s`
- **Cooldown:** `3.0s`
- **Barrier / Posture Damage:** Low (cancels unarmored `Basic` casts on direct hit)

---

## 2. Mechanics & Variants
- **Standard Cast:** Snaps a compressed arcane pulse at the cursor, dealing minimal HP damage while knocking light targets back `5 studs` and interrupting non-hyperarmor startups.
- **Alternate / Charged Cast:** None (prioritizes speed).
- **Counterplay:**
  - *Vs Melee:* Can be **Blocked** or **Parried (`F`)** during the `0.25s` hand-flick telegraph to negate knockback.
  - *Vs Mage:* Blocked effortlessly by [[Prismatic Aegis]] or countered by hyperarmor `Advanced` casts.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses a single **snapping pale-gold rhombus** and **aquamarine pressure rings**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** At `0.00s`, a `1.4-stud` flat **pale-gold rhombus** (`Neon` `MeshPart`) snaps open `1 stud` ahead of the caster's off-hand while a `PointLight` (`Color: #4CA6FF`, `Range: 7`, `Brightness: 1.8`) flashes for `0.25s`. A compact `ParticleEmitter` pulls `6–8` aquamarine dust motes inward toward the palm.
2. **Active & Hit (Release VFX):** At `0.25s`, the rhombus collapses to `0.1` scale and fires `3` nested **aquamarine octagonal shock-rings** (`Beam`/ring `MeshParts`) expanding from `0.5` to `3.2 studs` along the `22-stud` ray over `0.14s`. On hit, a `0.12s` crisp radial burst of `10` pale-gold diamond sparks scatters perpendicular to the target's torso with a subtle `0.08s` camera micro-jolt (`0.15` amplitude).
3. **End (Decay):** Rings fade to `Transparency = 1` over `0.15s` and the `PointLight` dims smoothly.

### Sound Design (SFX)
- **Cast:** Sharp finger-snap layered with a tight crystalline chime.
- **Travel / Channel:** Brief `0.1s` pressurized air-pop.
- **Hit / Block:** Hollow arcane thump on hit; metallic glass click on block/parry.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Single server `Workspace:Spherecast()` (`radius 1.2 studs`, `22 studs` range).
- **Replication:** `UnreliableRemoteEvent` (`PlaySpellVFX`) for client ring tweening + server validation in `MagicService`.

---

## Related
- [[Aether]]
- [[Aether Lance]]
- [[Magic vs Melee Balance]]
- [[Spells Catalog.base]]
