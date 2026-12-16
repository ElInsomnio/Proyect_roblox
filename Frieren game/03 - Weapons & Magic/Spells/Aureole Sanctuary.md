---
type: spell
element: Radiance
role: Support
tier: Master
mana_cost: 82
cast_time: "1.50s"
cooldown: "35.0s"
posture_damage: High (vs Fiends)
status: design
vfx_palette: "Warm Ivory / Soft Gold / Pearl"
tags:
  - spell
  - radiance
  - support
  - master
---

# Aureole Sanctuary

> [!info] Concept
> Manifests a towering cathedral-like sanctuary of ascending pearl petals and twin solar halos that steadily heals allies, halves incoming Umbra damage, and repels Fiend rushes.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Radiance]] ([[Elements Master List]]) *(Forbidden to Fiend race)*
- **Tactical Role:** Support / Sanctified Zone
- **Primary Stat:** Faith
- **Targeting Mode:** Ground-targeted AoE (`16 studs` radius, `7.0s` duration, up to `45 studs` range)
- **Mana Cost:** `82`
- **Startup Time:** `1.50s` (`25%` walk speed)
- **Recovery Time:** `0.50s`
- **Cooldown:** `35.0s`
- **Barrier / Posture Damage:** High on initial pulse vs Fiends (`+20%` posture break); continuous ally sustain

---

## 2. Mechanics & Variants
- **Standard Cast:** Establishes a `16-stud` Radiant sanctuary for `7.0s`. Allies inside regenerate HP every `1.0s`, take `50%` less [[Umbra]] damage, and are immune to Bleed/Hex application. Fiends entering the perimeter are pushed back `6 studs` on initial activation.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Interrupt the `1.50s` cast, or disengage and wait out the `7.0s` sanctuary before re-engaging.
  - *Vs Mage:* Drop non-Umbra area denial like [[Caldera Coronation]] or [[Whiteout Horizon]] onto the stationary sanctuary to force allies out.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **twin overhead solar halos** and **vertical columns of ascending pearl petals**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `1.50s`, a `16-stud` **warm-ivory & soft-gold ground ring** traces out beneath the target zone while `6` slender **pearl-gold light pillars** (`Beam`, `Transparency: 0.7`) rise at the perimeter and a `PointLight` (`#FEF3C7`, `Range: 24`, `Brightness: 2.5`) bathes the area in serene warmth.
2. **Active & Hit (Release VFX):** At `1.50s`, `2` large counter-rotating **solar halos** (`14 studs` wide) materialize `16 studs` overhead as `2` `ParticleEmitters` continuously lift **ascending pearl petals** and soft gold dust motes from the ground (`7.0s` duration). Every `1.0s`, a gentle `16-stud` ivory pulse ripples across the floor, healing allies and flashing Fiends with a `0.15s` warm glare.
3. **End (Decay):** At `7.0s`, the overhead halos and perimeter beams dissolve upward into drifting gold petals over `0.6s`.

### Sound Design (SFX)
- **Cast:** Rich choral-organ swell with soft harp glissando.
- **Travel / Channel:** Serene, warm ambient sanctuary hum (`7.0s`).
- **Hit / Block:** Gentle chime pulse every `1.0s` heal tick.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `GetPartBoundsInRadius` (`16 studs`) ticked every `1.0s` for `7.0s` + `UmbraDamageMultiplier = 0.5` zone attribute.
- **Replication:** `RemoteEvent` spawns sanctuary `Model`; Low GFX mode reduces petal count while preserving ground ring and overhead halos.

---

## Related
- [[Radiance]]
- [[Dawn Relief]]
- [[Sanctified Chime]]
- [[Spells Catalog.base]]
