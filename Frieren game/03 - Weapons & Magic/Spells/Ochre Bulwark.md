---
type: spell
element: Basalt
role: Support
tier: Advanced
mana_cost: 44
cast_time: "0.70s"
cooldown: "16.0s"
posture_damage: N/A
status: design
vfx_palette: "Luminous Ochre / Dark Slate Gray"
tags:
  - spell
  - basalt
  - support
---

# Ochre Bulwark

> [!info] Concept
> Raises a curved, fortified stone crescent wall veined with glowing ochre mortar that shields allies from ranged fire and bolsters their posture stability.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Basalt]] ([[Elements Master List]])
- **Tactical Role:** Support / Fortified Cover
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground-placed curved wall (`12 studs` wide, `5.5 studs` tall, `8.0s` duration)
- **Mana Cost:** `44`
- **Startup Time:** `0.70s` (`45%` walk speed, requires solid ground)
- **Recovery Time:** `0.30s`
- **Cooldown:** `16.0s`
- **Barrier / Posture Damage:** N/A (physical wall with `240 HP`; grants `+25%` posture stability to allies within `10 studs` behind it)

---

## 2. Mechanics & Variants
- **Standard Cast:** Summons a curved dark-slate breastwork `6 studs` ahead of the caster. Blocks all linear projectiles (physical and magical) and grants allies within `10 studs` `+25%` posture stability against knockback and guard breaks.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Vault over the `5.5-stud` wall with a jump-dash or flank around its `12-stud` width.
  - *Vs Mage:* Lob ground-targeted AoEs like [[Sovereign Convergence]] or [[Caldera Coronation]] behind the cover.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **interlocking polygonal slate blocks** bound by **luminous ochre mortar seams**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.70s`, a `12-stud` curved **ochre ground seam** glows beneath the target line while `5` polygonal stone outlines shimmer upward and a `PointLight` (`#D97706`, `Range: 12`, `Brightness: 2.0`) illuminates the rise.
2. **Active & Hit (Release VFX):** At `0.70s`, a `5.5-stud`-tall curved **dark-slate crescent wall** (`Model` of `5` chiseled `MeshParts`) rises with a heavy dust plume (`ParticleEmitter`). Glowing ochre veins pulse gently along the joints, projecting a subtle `10-stud` ochre-gold ground aura behind the wall to mark the posture-buff zone. Projectiles hitting the wall chip off `8` stone sparks and leave temporary impact dust.
3. **End (Decay):** At `8.0s` (or `0 HP`), the wall fractures into `12` crumbling slate blocks that sink and fade over `0.5s`.

### Sound Design (SFX)
- **Cast:** Deep grinding granite-slab shift.
- **Travel / Channel:** Faint, steady earth-hum inside the `10-stud` buff zone.
- **Hit / Block:** Solid stone-impact thud on blocked bolts; heavy masonry collapse on break.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server-spawned collidable `Model` (`CanCollide = true`, `Health = 240`) + `10-stud` ally proximity buff check.
- **Replication:** Replicated `Model` via `Workspace` folder; aura decal rendered client-side.

---

## Related
- [[Basalt]]
- [[Basalt Ram]]
- [[Octagonal Bastion]]
- [[Spells Catalog.base]]
