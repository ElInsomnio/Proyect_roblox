---
type: spell
element: Storm
role: Control
tier: Intermediate
mana_cost: 30
cast_time: "0.55s"
cooldown: "9.0s"
posture_damage: Medium
status: design
vfx_palette: "Electric Amber / Violet-White"
tags:
  - spell
  - storm
  - control
---

# Triadic Cage

> [!info] Concept
> Drives three inverted-triangle lightning pylons into the terrain, linking them with crackling static tripwires that punish aggressive dashes.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Storm]] ([[Elements Master List]])
- **Tactical Role:** Control / Anti-Rush Perimeter
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground AoE (`10-stud` equilateral triangle, up to `40 studs` range, `6.0s` duration)
- **Mana Cost:** `30`
- **Startup Time:** `0.55s` (`70%` walk speed)
- **Recovery Time:** `0.25s`
- **Cooldown:** `9.0s`
- **Barrier / Posture Damage:** Medium per wire-cross (`+15%` vs Frosted foes)

---

## 2. Mechanics & Variants
- **Standard Cast:** Drops 3 pylons in an inverted triangle formation around the target point. Any enemy crossing a perimeter wire triggers a `0.6s` micro-stagger, posture shock, and `25%` slow for `1.5s`.
- **Alternate / Charged Cast:** Cast at self-feet (`Shift + Cast`) to immediately fence off melee rushers.
- **Counterplay:**
  - *Vs Melee:* Jump over the waist-high wires or destroy one pylon (`30 HP`) with a heavy weapon swing to collapse the cage.
  - *Vs Mage:* Use [[Zephyr Ascent]] or [[Gale]] leaps to clear the perimeter cleanly.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **three inverted-triangle amber pylons** linked by **fractal violet-white tripwires**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.55s`, a `10-stud` **electric-amber triangle outline** projects onto the target ground while `3` corner `PointLight` nodes (`#A855F7`, `Range: 7`, `Brightness: 1.6`) pulse twice as a warning telegraph.
2. **Active & Hit (Release VFX):** At `0.55s`, `3` sleek `4-stud`-tall **inverted-triangle pylons** (`MeshPart`, dark metallic frame with glowing amber cores) slam into the corners, linked by `2` tiers of crackling violet-white `Beam` wires (`1.5 studs` and `3.0 studs` high). Crossing a wire flashes the touched `Beam` to `Width: 0.9 studs` for `0.15s`, bursting `14` amber sparks and a brief screen-edge violet vignette (`0.12s`) on the shocked player.
3. **End (Decay):** At `6.0s` (or pylon destruction), pylons sink into the ground over `0.25s` while wires snap into rising static motes.

### Sound Design (SFX)
- **Cast:** Rising electrical hum ending in three metallic ground-stakes.
- **Travel / Channel:** Low, steady `60 Hz` transformer buzz from the active wires.
- **Hit / Block:** Loud arc-snap zap when a wire is tripped.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `3` segment distance checks (`PointToSegmentDistance`) every `0.1s` + pylon `Health` attribute.
- **Replication:** `RemoteEvent` registers pylon positions; clients render `Beam` connections and spark bursts.

---

## Related
- [[Storm]]
- [[Stormburst]]
- [[Elements Master List]]
- [[Spells Catalog.base]]
