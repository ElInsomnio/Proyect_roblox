---
type: spell
element: Aether
role: Offensive
tier: Master
mana_cost: 75
cast_time: "1.35s"
cooldown: "28.0s"
posture_damage: High
status: design
vfx_palette: "Cobalt Blue / Aquamarine / Pale Gold"
tags:
  - spell
  - aether
  - offensive
  - master
---

# Sovereign Convergence

> [!info] Concept
> A high-tier dueling execution spell that cages a target zone in counter-rotating octagonal rings before collapsing seven cobalt-gold lances inward simultaneously.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Aether]] ([[Elements Master List]])
- **Tactical Role:** Offensive / Zone Finisher
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground-targeted AoE (`12 studs` radius, up to `55 studs` range)
- **Mana Cost:** `75`
- **Startup Time:** `1.35s` (`35%` walk speed, clear audio-visual telegraph)
- **Recovery Time:** `0.45s`
- **Cooldown:** `28.0s`
- **Barrier / Posture Damage:** High (breaks standard weapon guards; heavy drain on [[Prismatic Aegis]])

---

## 2. Mechanics & Variants
- **Standard Cast:** Marks a `12-stud` ground zone. After `1.35s`, seven arcane lances materialize around the upper perimeter and converge on the center point simultaneously.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* The `1.35s` telegraph gives ample time to sprint/dash (`Q`) out of the `12-stud` ring or pressure the slowed caster with a gap-closer.
  - *Vs Mage:* Use [[Draft Step]] or [[Thunderhead Step]] to blink clear of the convergence point.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **stacked counter-rotating octagons** and **seven faceted cobalt-gold lances**—never plain white beams.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `1.35s`, `3` stacked **cobalt-and-gold octagonal rings** (`12 studs` wide) materialize `14 studs` above the target zone, spinning in alternating directions while a ground warning rhombus pulses beneath. `7` aquamarine star-points ignite around the upper ring, each feeding a thin `Beam` thread toward the center; a `PointLight` (`#2563EB`, `Range: 18`, `Brightness: 2.5`) ramps up smoothly.
2. **Active & Hit (Release VFX):** At `1.35s`, `7` faceted **cobalt-blue lances** (`MeshPart`, `9 studs` long) with pale-gold helical `Trails` plunge inward at `45°` angles, colliding at the center in a `0.25s` **aquamarine-and-gold octahedral shockwave**. Impact triggers `24` directional crystal shards, a temporary glowing ground rhombus scar (`2.5s`), and a crisp `0.2s` camera shake (`0.45` amplitude) within `25 studs`.
3. **End (Decay):** Upper octagonal rings snap outward and dissolve into falling gold dust over `0.45s`.

### Sound Design (SFX)
- **Cast:** Ascending multi-layered glass organ chord building tension over `1.35s`.
- **Travel / Channel:** Seven-note synchronized crystalline whoosh as the lances descend.
- **Hit / Block:** Massive resonant bell-thunder impact with lingering harmonic shimmer.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `Workspace:GetPartBoundsInRadius()` (`12 studs` sphere at convergence center) checked at `1.35s`.
- **Replication:** Server sends target `Vector3` and cast timestamp; clients render ring rotation and lance convergence locally.

---

## Related
- [[Aether]]
- [[Aether Lance]]
- [[Magic & Grimoire System]]
- [[Spells Catalog.base]]
