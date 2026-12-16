---
type: spell
element: Ember
role: Offensive
tier: Master
mana_cost: 85
cast_time: "1.50s"
cooldown: "32.0s"
posture_damage: High
status: design
vfx_palette: "Magma Orange / White Core / Charcoal Ash"
tags:
  - spell
  - ember
  - offensive
  - master
---

# Caldera Coronation

> [!info] Concept
> Ignites five concentric burning rings beneath a target zone before erupting a towering magma-white geyser that leaves glowing slag fissures in its wake.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Ember]] ([[Elements Master List]])
- **Tactical Role:** Offensive / Heavy Area Execution
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground-targeted AoE (`13 studs` radius, up to `55 studs` range)
- **Mana Cost:** `85`
- **Startup Time:** `1.50s` (`25%` walk speed, loud ground-rumble telegraph)
- **Recovery Time:** `0.50s`
- **Cooldown:** `32.0s`
- **Barrier / Posture Damage:** High (launches targets upward and applies heavy `4.0s` Burn)

---

## 2. Mechanics & Variants
- **Standard Cast:** Etches a `13-stud` volcanic ring on the ground. At `1.50s`, a massive magma pillar erupts upward (`22 studs` high), dealing heavy burst damage and leaving a `3.5s` glowing slag hazard inside the core (`7 studs`).
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* The `1.50s` rising ring telegraph gives clear time to sprint/dash (`Q`) outside the `13-stud` perimeter.
  - *Vs Mage:* Interrupt the `1.50s` startup with [[Aether Snap]] or [[Parallax Flick]] if the caster lacks hyperarmor.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **five concentric double-spiral magma rings** and a **churning volcanic slag geyser**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `1.50s`, `5` concentric **magma-orange burning rings** (`4` to `13 studs` wide) ignite sequentially from center outward on the ground, linked by glowing spiral fissures. Heat-shimmer particles and dark charcoal smoke rise steadily as a `PointLight` (`#F97316`, `Range: 24`, `Brightness: 3.2`) intensifies beneath the zone.
2. **Active & Hit (Release VFX):** At `1.50s`, a `9-stud`-wide **white-core magma geyser** (`MeshPart` cylinder with scrolling molten lava `Texture` + `2` spiraling orange flame `Beams`) blasts `22 studs` skyward for `0.65s`, ejecting `30` glowing slag chunks and thick charcoal plumes. Impact triggers a `0.25s` camera shake (`0.6` amplitude) within `30 studs` and leaves a `7-stud` cracked slag `Decal` (`3.5s` duration).
3. **End (Decay):** Geyser collapses at `0.65s` into drifting ash rain while the ground fissures cool from bright orange to dark charcoal over `1.0s`.

### Sound Design (SFX)
- **Cast:** Deep subterranean rumble layered with five ascending ignition *whoomphs*.
- **Travel / Channel:** Deafening volcanic eruption roar.
- **Hit / Block:** Heavy molten boom followed by lingering sizzling rock crackles.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `GetPartBoundsInRadius` (`13 studs` cylinder check) at `1.50s` + `7-stud` hazard tick every `0.5s` for `3.5s`.
- **Replication:** Server broadcasts zone `Vector3`; clients handle rising ring sequence and geyser `TweenService` animation.

---

## Related
- [[Ember]]
- [[Crucible Wave]]
- [[Magic & Grimoire System]]
- [[Spells Catalog.base]]
