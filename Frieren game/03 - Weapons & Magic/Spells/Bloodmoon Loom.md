---
type: spell
element: Umbra
role: Offensive
tier: Master
mana_cost: 78
cast_time: "1.35s"
cooldown: "30.0s"
posture_damage: High
status: design
vfx_palette: "Deep Crimson / Charcoal / Plum"
tags:
  - spell
  - umbra
  - offensive
  - master
---

# Bloodmoon Loom

> [!info] Concept
> Weaves a dense lattice of crimson-and-plum filaments across an entire arena zone before snapping every thread taut at once, slicing through passive guards.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Umbra]] ([[Elements Master List]])
- **Tactical Role:** Offensive / Guard-Piercing Zone Execution
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground-targeted AoE (`18 studs` radius, up to `50 studs` range)
- **Mana Cost:** `78`
- **Startup Time:** `1.35s` (`30%` walk speed)
- **Recovery Time:** `0.50s`
- **Cooldown:** `30.0s`
- **Barrier / Posture Damage:** High (pierces `60%` of passive weapon block; applies heavy `5.0s` Bleed)

---

## 2. Mechanics & Variants
- **Standard Cast:** Projects an `18-stud` woven thread cage over the target area. At `1.35s`, all filaments snap inward simultaneously, dealing heavy slashing damage, piercing `60%` of passive weapon guard, and applying `5.0s` Bleed.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Dash (`Q`) out of the `18-stud` crimson lattice during `1.35s`, or time a precise **Parry (`F`)** on the `1.35s` snap cue to mitigate the burst.
  - *Vs Mage:* Use [[Aureole Sanctuary]] to halve the Umbra damage and prevent the Bleed, or blink clear with [[Draft Step]].

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **criss-crossing crimson-plum `Beam` lattices** and **orbiting jagged crescent anchors**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `1.35s`, `8` **jagged plum crescent anchors** (`MeshPart`) rise `10 studs` high around the `18-stud` perimeter, stringing `16` criss-crossing **charcoal-and-crimson `Beam` threads** (`Width: 0.18 studs`) across the air space while a `PointLight` (`#B91C1C`, `Range: 22`, `Brightness: 2.2`) tints the zone deep red.
2. **Active & Hit (Release VFX):** At `1.35s`, all `16` threads flash bright **crimson-white** (`Width: 0.45 studs`) for `0.15s` and snap taut across the arena, unleashing `30` razor-thin crimson slash sparks (`ParticleEmitter`), a brief `0.2s` dark-plum edge vignette on victims, and a sharp `0.2s` camera shake (`0.45` amplitude).
3. **End (Decay):** Perimeter crescents shatter into drifting charcoal ash threads over `0.45s`.

### Sound Design (SFX)
- **Cast:** Eerie, tightening violin-string harmonic drone over `1.35s`.
- **Travel / Channel:** Instantaneous, deafening multi-wire *zing-snap*.
- **Hit / Block:** Crisp metallic-blade-through-silk slice.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `GetPartBoundsInRadius` (`18 studs`, height `12 studs`) checked at `1.35s`.
- **Replication:** `RemoteEvent` spawns perimeter anchors and `Beam` lattice; clients flash beam widths at `1.35s`.

---

## Related
- [[Umbra]]
- [[Crimson Barb]]
- [[Aureole Sanctuary]]
- [[Spells Catalog.base]]
