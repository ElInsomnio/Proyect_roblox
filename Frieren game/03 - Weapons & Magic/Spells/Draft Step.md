---
type: spell
element: Gale
role: Utility
tier: Basic
mana_cost: 12
cast_time: "0.18s"
cooldown: "4.5s"
posture_damage: N/A
status: design
vfx_palette: "Mint Green / Silver-White"
tags:
  - spell
  - gale
  - utility
  - mobility
---

# Draft Step

> [!info] Concept
> Snaps a crisp ring of compressed mint-green air beneath the caster's heels, propelling them swiftly across the battlefield to create spacing or dodge linear bolts.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Gale]] ([[Elements Master List]])
- **Tactical Role:** Utility / Micro-Spacing Dash
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Directional horizontal burst (`14 studs` impulse)
- **Mana Cost:** `12`
- **Startup Time:** `0.18s` (usable mid-walk or mid-air)
- **Recovery Time:** `0.15s`
- **Cooldown:** `4.5s`
- **Barrier / Posture Damage:** N/A (`0.18s` projectile-grazing dodge grace during burst)

---

## 2. Mechanics & Variants
- **Standard Cast:** Propels the caster `14 studs` in their movement direction (or backward if no movement key is held), granting brief `0.18s` evasion against linear projectiles.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Track the `14-stud` wind trail and intercept the landing point with a lunging slash.
  - *Vs Mage:* Wide AoE cones like [[Rime Touch]] or [[Cinder Skim]] still catch the dash path.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **concentric mint-green airflow rings** and **silver-white feather wisps**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.18s`, a `3-stud` **concentric mint-green airflow ring** (`MeshPart` + scrolling wind `Texture`) tightens around the caster's ankles with a soft `PointLight` (`#6EE7B7`, `Range: 7`, `Brightness: 1.4`).
2. **Active & Hit (Release VFX):** At `0.18s`, the ring snaps outward to `6 studs` as the caster surges forward, trailing `2` **silver-white `Trail` ribbons** (`Lifetime: 0.25s`) from the shoulders and `8` drifting **feather-wisp particles** (`ParticleEmitter`). Field of view briefly widens by `+4°` for `0.2s` to convey crisp wind acceleration.
3. **End (Decay):** Airflow ring and feather wisps dissolve smoothly into transparent air over `0.25s`.

### Sound Design (SFX)
- **Cast:** Crisp bamboo-flute air snap.
- **Travel / Channel:** Clean silk-whip wind whoosh.
- **Hit / Block:** N/A (light footstep scuff on landing).

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Movement impulse only (`LinearVelocity` for `0.18s`) + brief `EvadingProjectile` server tag.
- **Replication:** Client-predicted dash impulse validated by server speed-check tolerances; `UnreliableRemoteEvent` plays wind trail.

---

## Related
- [[Gale]]
- [[Zephyr Ascent]]
- [[Thunderhead Step]]
- [[Spells Catalog.base]]
