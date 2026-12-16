---
type: spell
element: Basalt
role: Offensive
tier: Master
mana_cost: 78
cast_time: "1.40s"
cooldown: "28.0s"
posture_damage: Very High (Physical)
status: design
vfx_palette: "Luminous Ochre / Dark Slate Gray"
tags:
  - spell
  - basalt
  - offensive
  - master
  - anti-barrier
---

# Monolith Cataclysm

> [!info] Concept
> Suspends a colossal dark-slate obelisk veined with molten ochre above the battlefield before slamming it down to obliterate arcane barriers and shatter enemy posture.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Basalt]] ([[Elements Master List]])
- **Tactical Role:** Offensive / Siege & Anti-Barrier Finisher
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground-targeted AoE (`15 studs` radius impact, `22 studs` barrier-shatter shockwave, up to `55 studs` range)
- **Mana Cost:** `78`
- **Startup Time:** `1.40s` (`25%` walk speed)
- **Recovery Time:** `0.50s`
- **Cooldown:** `28.0s`
- **Barrier / Posture Damage:** Very High (`2.5x` vs [[Prismatic Aegis]] & [[Octagonal Bastion]]—instant shatter within `22 studs`)

---

## 2. Mechanics & Variants
- **Standard Cast:** Summons a giant hovering monolith `26 studs` above the target zone. After `1.40s`, it slams down violently, dealing massive physical-mass damage in `15 studs` and instantly shattering all Aether barriers within `22 studs`.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Sprint/dash (`Q`) outside the `15-stud` ground crack before the `1.40s` drop; heavy Weapon Arts can brace against the outer shockwave.
  - *Vs Mage:* Do **not** rely on [[Prismatic Aegis]] or [[Octagonal Bastion]]—evacuate the zone immediately with [[Thunderhead Step]] or [[Draft Step]].

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses a **colossal chiseled dark-slate obelisk** veined with **luminous ochre**—never a generic meteor or sphere.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `1.40s`, a `15-stud` **polygonal ochre crack ring** etches into the terrain while a `16-stud`-tall **dark-slate obelisk** (`MeshPart`, faceted pyramid-top, glowing ochre fissures) materializes `26 studs` overhead, shedding falling gravel dust and illuminated by a `PointLight` (`#F59E0B`, `Range: 24`, `Brightness: 2.8`).
2. **Active & Hit (Release VFX):** At `1.40s`, the obelisk plunges down in `0.18s` with a vertical slate-dust `Trail`, smashing into the ground and unleashing a `22-stud` **flat ochre-and-dust shockwave ring** (`MeshPart` + `ParticleEmitter`), `20` tumbling rubble chunks, a permanent-looking `15-stud` crater `Decal` (`4.0s` fade), and a heavy `0.30s` camera shake (`0.7` amplitude) within `35 studs`.
3. **End (Decay):** The embedded obelisk remains as temporary terrain cover for `2.5s` before sinking into the crater over `0.6s`.

### Sound Design (SFX)
- **Cast:** Groaning tectonic uplift and falling pebble rattle.
- **Travel / Channel:** Heavy whistling stone plummet.
- **Hit / Block:** Earth-shattering seismic slam + echoing canyon rumble.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `GetPartBoundsInRadius` (`15 studs` damage, `22 studs` barrier-shatter check) at `1.58s`.
- **Replication:** `RemoteEvent` triggers obelisk drop; rubble chunks are non-colliding client-side physics debris.

---

## Related
- [[Basalt]]
- [[Basalt Ram]]
- [[Prismatic Aegis]]
- [[Spells Catalog.base]]
