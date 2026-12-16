---
type: spell
element: Storm
role: Offensive
tier: Master
mana_cost: 80
cast_time: "1.45s"
cooldown: "30.0s"
posture_damage: Very High
status: design
vfx_palette: "Electric Amber / Violet-White"
tags:
  - spell
  - storm
  - offensive
  - master
---

# Skybreaker Judgment

> [!info] Concept
> Calls down a massive, three-stage stepped lightning pillar onto a telegraphed zone, devastating enemy posture and shattering wet or frosted formations.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Storm]] ([[Elements Master List]])
- **Tactical Role:** Offensive / Heavy AoE Posture Break
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground-targeted AoE (`14 studs` radius, up to `60 studs` range)
- **Mana Cost:** `80`
- **Startup Time:** `1.45s` (`30%` walk speed)
- **Recovery Time:** `0.50s`
- **Cooldown:** `30.0s`
- **Barrier / Posture Damage:** Very High (`+15%` bonus vs Frosted targets via *Conductive Shatter*)

---

## 2. Mechanics & Variants
- **Standard Cast:** Marks a `14-stud` ground zone. After `1.45s`, three rapid stepped strikes (`0.0s`, `0.22s`, `0.44s`) slam the center, dealing heavy posture damage on strike 1 and peak HP damage on strike 3.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Clear `1.45s` sky-crackling warning allows players to sprint or dash (`Q`) out of the `14-stud` zone.
  - *Vs Mage:* [[Prismatic Aegis]] blocks the first strike but will likely posture-break by strike 3—reposition instead of tanking.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **concentric inverted triangles** and **fractal amber-violet lightning columns**—never plain white beams.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `1.45s`, `2` counter-rotating **electric-amber inverted triangles** (`14 studs` wide) etch onto the ground while a `14-stud` **violet-white storm vortex** (`ParticleEmitter` + `MeshPart` ring) forms `35 studs` overhead. Rising static sparks lift from the ground zone as a `PointLight` (`#F59E0B`, `Range: 22`, `Brightness: 3.0`) pulses in accelerating beats.
2. **Active & Hit (Release VFX):** At `1.45s`, `3` successive **stepped fractal lightning pillars** (`3.5-stud` core `Beam` wrapped in `4` jagged outer `Beam` arcs, alternating **Electric Amber** and **Violet-White**) slam down at `0.22s` intervals. Each strike spawns a `14-stud` expanding ground shock-ring, `25` bouncing spark particles, a scorched fractal `Decal` (`3.0s`), and a sharp `0.22s` camera shake (`0.55` amplitude) within `30 studs`.
3. **End (Decay):** Overhead vortex dissipates into drifting violet static motes over `0.5s`.

### Sound Design (SFX)
- **Cast:** Deep atmospheric thunder roll paired with ascending electric whine.
- **Travel / Channel:** Three deafening, distinct crack-booms (`0.22s` apart).
- **Hit / Block:** Sub-bass ground tremor and sizzling ozone hiss.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `Workspace:GetPartBoundsInRadius()` (`14 studs`) triggered at `1.45s`, `1.67s`, and `1.89s`.
- **Replication:** Server broadcasts target `Vector3`; clients render stepped `Beam` pillars and ground scorch `Decal`.

---

## Related
- [[Storm]]
- [[Stormburst]]
- [[Fulmen Spark]]
- [[Spells Catalog.base]]
