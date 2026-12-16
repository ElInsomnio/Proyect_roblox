---
type: spell
element: Frost
role: Control
tier: Advanced
mana_cost: 42
cast_time: "0.65s"
cooldown: "14.0s"
posture_damage: Medium
status: design
vfx_palette: "Glacial Turquoise / Snow White"
tags:
  - spell
  - frost
  - control
---

# Permafrost Ring

> [!info] Concept
> Sweeps an expanding ring of jagged asymmetric ice crystals outward from the caster, chilling nearby foes and priming an entire skirmish for Storm combos.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Frost]] ([[Elements Master List]])
- **Tactical Role:** Control / Radial Crowd Slow
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Expanding radial wave around caster (`18 studs` max radius)
- **Mana Cost:** `42`
- **Startup Time:** `0.65s` (`60%` walk speed)
- **Recovery Time:** `0.30s`
- **Cooldown:** `14.0s`
- **Barrier / Posture Damage:** Medium (applies `40%` Movement Slow for `3.0s` + *Conductive Shatter* primer)

---

## 2. Mechanics & Variants
- **Standard Cast:** Unleashes an expanding ring of ice spikes (`45 studs/s` expansion) out to `18 studs`. Targets hit suffer heavy Chill (`-40%` speed for `3.0s`) and take `+15%` Posture damage from follow-up [[Storm]] hits.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Jump cleanly over the knee-high crystal wave (`3 studs` tall) with precise timing or **Parry (`F`)** the leading edge.
  - *Vs Mage:* Counter-cast [[Cinder Skim]] or [[Crucible Wave]] to melt the frost ring into a *Flash Steam* screen.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **asymmetric jagged crystal clusters** erupting in a **snow-white mist ring**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.65s`, `6` floating **asymmetric turquoise crystal shards** orbit the caster's waist at `3 studs` radius while snow-white frost creeps outward across `4 studs` of ground and a `PointLight` (`#38BDF8`, `Range: 12`, `Brightness: 2.1`) chills the caster's silhouette.
2. **Active & Hit (Release VFX):** At `0.65s`, the `6` shards slam down, driving an expanding `18-stud` **radial ring of jagged turquoise ice spikes** (`MeshParts` popping up in `3` staggered waves) wrapped in a low `3-stud`-tall **snow-white mist torus** (`ParticleEmitter`). Enemies hit are briefly encased in frost-sheen (`Highlight`, `FillTransparency: 0.65`) for `3.0s` with `12` glittering ice motes bursting off their armor.
3. **End (Decay):** Ground spikes melt downward over `0.45s`, leaving a faint sparkling snow `Decal` that fades by `2.0s`.

### Sound Design (SFX)
- **Cast:** Deep crystalline chime gathering pitch.
- **Travel / Channel:** Rapidly expanding *crunch-crunch-crunch* of freezing earth.
- **Hit / Block:** Brittle glass-ice impact + cold wind gust.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server expanding ring check (`innerRadius <= dist <= outerRadius`, `height <= 3.5 studs`) stepped over `0.40s`.
- **Replication:** `UnreliableRemoteEvent` triggers client spike-wave `TweenService` sequence.

---

## Related
- [[Frost]]
- [[Frost Shards]]
- [[Stormburst]]
- [[Spells Catalog.base]]
