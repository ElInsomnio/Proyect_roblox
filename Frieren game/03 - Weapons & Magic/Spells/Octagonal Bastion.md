---
type: spell
element: Aether
role: Defensive
tier: Advanced
mana_cost: 42
cast_time: "0.45s"
cooldown: "14.0s"
posture_damage: N/A
status: design
vfx_palette: "Cobalt Blue / Aquamarine / Pale Gold"
tags:
  - spell
  - aether
  - defensive
---

# Octagonal Bastion

> [!info] Concept
> Anchors a stationary, translucent octagonal sanctuary dome on the battlefield that dampens incoming arcane fire and steadies allied spellcasting.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Aether]] ([[Elements Master List]])
- **Tactical Role:** Defensive / Zone Anchor
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground AoE centered on caster (`11 studs` radius, `5.5s` duration)
- **Mana Cost:** `42`
- **Startup Time:** `0.45s` (`50%` walk speed)
- **Recovery Time:** `0.30s`
- **Cooldown:** `14.0s`
- **Barrier / Posture Damage:** N/A (absorbs up to `160` incoming magic damage; breaks instantly to [[Basalt]] `Master` or heavy melee)

---

## 2. Mechanics & Variants
- **Standard Cast:** Raises a `5.5s` semi-translucent octagonal dome. Enemy projectiles entering from outside lose `60%` damage; allies inside gain `+15%` cast speed.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Warriors can walk straight through the perimeter—the dome does not block physical bodies or melee swings.
  - *Vs Mage:* [[Basalt Ram]] and other [[Basalt]] physical-mass spells deal `2.5x` structural damage to the dome, shattering it prematurely.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses a **faceted octagonal dome** with **interlocking rhombus ribs**—never hexagons.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Caster plants their staff/hand downward; over `0.45s`, an `11-stud` **pale-gold octagonal ground trace** (`SurfaceGui` / flat `MeshPart`) expands outward from the caster's feet while `8` aquamarine corner pillars rise `1.5 studs` with a `PointLight` (`#38BDF8`, `Range: 14`, `Brightness: 2.2`).
2. **Active & Hit (Release VFX):** At `0.45s`, translucent **cobalt-blue octagonal wall panels** (`Transparency: 0.72`, `Glass` material) snap upward into a `9-stud`-tall faceted dome framed by glowing pale-gold rhombus ribs. When an enemy spell hits the dome, a localized `3-stud` aquamarine ripple `Decal` blooms at the impact point for `0.25s` and sheds `12` gold sparks.
3. **End (Decay):** At `5.5s` (or upon shatter), panels dissolve upward into rising aquamarine dust motes over `0.35s`; if shattered by [[Basalt]], panels crack into `16` falling glass-like shards.

### Sound Design (SFX)
- **Cast:** Deep resonant bell chord followed by a low harmonic hum.
- **Travel / Channel:** Soft, steady crystalline resonance while standing inside.
- **Hit / Block:** Heavy muffled chime on projectile dampen; loud glass-dome shatter if broken by Basalt.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server-tracked sphere/cylinder volume (`GetPartBoundsInRadius`) + projectile intercept check in `MagicService`.
- **Replication:** `RemoteEvent` spawns dome state and HP; `UnreliableRemoteEvent` triggers impact ripple coordinates.

---

## Related
- [[Aether]]
- [[Prismatic Aegis]]
- [[Basalt Ram]]
- [[Spells Catalog.base]]
