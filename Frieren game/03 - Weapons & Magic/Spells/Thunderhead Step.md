---
type: spell
element: Storm
role: Utility
tier: Advanced
mana_cost: 36
cast_time: "0.20s"
cooldown: "11.0s"
posture_damage: Low
status: design
vfx_palette: "Electric Amber / Violet-White"
tags:
  - spell
  - storm
  - utility
  - mobility
---

# Thunderhead Step

> [!info] Concept
> Converts the caster into a brief electric current for an instant directional blink, leaving behind a volatile static afterimage that pops nearby pursuers.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Storm]] ([[Elements Master List]])
- **Tactical Role:** Utility / Evasive Blink
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Directional dash (`24 studs` instant travel)
- **Mana Cost:** `36`
- **Startup Time:** `0.20s` (full walk speed)
- **Recovery Time:** `0.20s`
- **Cooldown:** `11.0s`
- **Barrier / Posture Damage:** Low (afterimage pop deals `8-stud` posture shock)

---

## 2. Mechanics & Variants
- **Standard Cast:** Blinks `24 studs` in the current movement direction (stopped cleanly by solid walls). Leaves an amber static afterimage at the origin that detonates after `0.65s`.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Bait the `11.0s` cooldown, then immediately close distance with a lunging weapon art; step outside the `8-stud` afterimage ring before `0.65s`.
  - *Vs Mage:* Track the straight-line violet-white trail to pre-aim your next projectile at the exit point.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses a **fracturing inverted-triangle silhouette** and **jagged violet-white arc trail**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.20s`, `2` small **inverted-triangle amber rings** snap around the caster's ankles and shoulders while a `PointLight` (`#FBBF24`, `Range: 9`, `Brightness: 2.4`) flashes brightly.
2. **Active & Hit (Release VFX):** At `0.20s`, the caster's model flashes semi-transparent for `0.15s` as a jagged **violet-white `Beam` bolt** (`Width: 1.2 studs`, `0.25s` fade) bridges origin to destination. At the origin, a **wireframe amber afterimage** (`Highlight` + `ParticleEmitter`) crackles for `0.65s` before bursting into an `8-stud` radial ring of fractal arcs, triggering a `0.12s` camera kick (`0.2` amplitude) on nearby foes.
3. **End (Decay):** Static motes drift upward for `0.3s` from both origin and exit points.

### Sound Design (SFX)
- **Cast:** Tight capacitor charge chirp.
- **Travel / Channel:** Whip-crack thunder snap across the blink path.
- **Hit / Block:** Crisp static pop when the afterimage detonates.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `Raycast` along movement vector to clamp distance before walls + `GetPartBoundsInRadius` (`8 studs`) at `0.65s`.
- **Replication:** Server validates blink endpoint to prevent wall-clipping; clients render `Beam` and afterimage `Highlight`.

---

## Related
- [[Storm]]
- [[Stormburst]]
- [[Draft Step]]
- [[Spells Catalog.base]]
