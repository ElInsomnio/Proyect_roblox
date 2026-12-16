---
type: spell
element: Storm
role: Offensive
tier: Basic
mana_cost: 14
cast_time: "0.30s"
cooldown: "1.6s"
posture_damage: Medium
status: design
vfx_palette: "Electric Amber / Violet-White"
tags:
  - spell
  - storm
  - offensive
---

# Fulmen Spark

> [!info] Concept
> A snappy mid-range lightning arc that punishes wet or frosted foes with bonus posture shock and chains once to a nearby enemy.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Storm]] ([[Elements Master List]])
- **Tactical Role:** Offensive / Skirmish Poke
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Instant short-mid ray (`34 studs`) with `1` chain (`12 studs`)
- **Mana Cost:** `14`
- **Startup Time:** `0.30s` (full walk speed)
- **Recovery Time:** `0.20s`
- **Cooldown:** `1.6s`
- **Barrier / Posture Damage:** Medium (`+15%` Posture damage vs [[Frost]]-chilled targets via *Conductive Shatter*)

---

## 2. Mechanics & Variants
- **Standard Cast:** Fires a jagged amber bolt at the cursor. If it hits an enemy, a secondary violet-white arc jumps to the closest enemy within `12 studs` for `55%` damage.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Can be **Parried (`F`)** at the `0.30s` hand-raise cue to ground the charge with zero chain.
  - *Vs Mage:* Spread out beyond `12 studs` in group fights; blocked cleanly by [[Prismatic Aegis]].

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **inverted electric-amber triangles** and **jagged fractal violet-white arcs**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.30s`, a `1.5-stud` **inverted electric-amber triangle** (`Neon` `MeshPart`) snaps into existence at the caster's fingertips while `2` crackling violet-white `Beam` filaments dance between its vertices. A `PointLight` (`#F59E0B`, `Range: 8`, `Brightness: 2.2`) flickers rapidly at `20 Hz`.
2. **Active & Hit (Release VFX):** At `0.30s`, a multi-segmented jagged `Beam` (electric amber core with violet-white outer glow, `Width: 0.45 studs`, `0.16s` lifetime) bridges caster to target, followed by a thinner `0.25-stud` chain arc to any secondary target. On hit, `12` sharp angular spark particles burst outward with a `0.1s` camera micro-jitter (`0.12` amplitude) on the victim.
3. **End (Decay):** Both beams shrink width to `0` over `0.12s`, leaving `4–5` fading static motes.

### Sound Design (SFX)
- **Cast:** Crisp static snap and high-pitched coil whine.
- **Travel / Channel:** Instantaneous electric crack.
- **Hit / Block:** Sharp thunderclap pop; dull grounded buzz if parried.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `Raycast` (`34 studs`) + `GetPartBoundsInRadius` (`12 studs`) for chain selection.
- **Replication:** `UnreliableRemoteEvent` sends start, hit, and chain `Vector3` points for segmented `Beam` jittering.

---

## Related
- [[Storm]]
- [[Stormburst]]
- [[Frost Shards]]
- [[Spells Catalog.base]]
