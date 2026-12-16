---
type: spell
element: Ember
role: Control
tier: Intermediate
mana_cost: 32
cast_time: "0.60s"
cooldown: "8.5s"
posture_damage: Medium
status: design
vfx_palette: "Magma Orange / White Core / Charcoal Ash"
tags:
  - spell
  - ember
  - control
---

# Pyre Spiral

> [!info] Concept
> Launches a spinning double-spiral firebrand that blooms on impact into a sustained burning perimeter, forcing enemies out of choke points.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Ember]] ([[Elements Master List]])
- **Tactical Role:** Control / Area Denial
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Lobbed projectile (`95 studs/s`, `48 studs` range) expanding into a `10-stud` radius ring (`5.0s` duration)
- **Mana Cost:** `32`
- **Startup Time:** `0.60s` (`65%` walk speed)
- **Recovery Time:** `0.30s`
- **Cooldown:** `8.5s`
- **Barrier / Posture Damage:** Medium on direct impact; Low per burn tick inside perimeter

---

## 2. Mechanics & Variants
- **Standard Cast:** Fires a spinning ember ring that detonates on terrain or target hit, leaving a `10-stud` burning ring for `5.0s`. Enemies standing inside take steady Burn damage and suffer `-15%` stamina regen.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Dash (`Q`) out of the `10-stud` ring immediately or use [[Gale]] / [[Basalt]] to fight from outside.
  - *Vs Mage:* Extinguish or obscure the zone by clashing with [[Frost]] to trigger *Flash Steam*, or blow sparks aside with [[Shear Gust]].

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **interlocking double-spiral fire rings** and **charcoal ash plumes**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.60s`, two **white-core magma spirals** (`MeshPart` + `Neon` trim) coil tightly around the caster's forearm, feeding a `2.2-stud` spinning ring hovering `2 studs` ahead. A `PointLight` (`#EA580C`, `Range: 11`, `Brightness: 2.2`) illuminates nearby surfaces with flickering orange light.
2. **Active & Hit (Release VFX):** The spinning ring sails forward with a corkscrew `Trail` of magma-orange ribbon and dark charcoal smoke. On impact, it expands in `0.22s` into a `10-stud` **double-spiral ground perimeter** ringed by `12` dancing flame tongues (`ParticleEmitter`, `Lifetime: 0.6s`, magma orange to charcoal ash) and a charred `Decal` (`5.0s` duration).
3. **End (Decay):** At `5.0s`, the flame tongues shrink inward and release a final puff of rising gray ash motes over `0.4s`.

### Sound Design (SFX)
- **Cast:** Deep furnace draft spinning into a tight flame whistle.
- **Travel / Channel:** Whirring torch-spin through the air.
- **Hit / Block:** Heavy *whoomph* ignition followed by a steady campfire crackle for `5.0s`.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** `Spherecast` (`1.5 studs`) for projectile + server `GetPartBoundsInRadius` (`10 studs`) ticked every `0.5s` for `5.0s`.
- **Replication:** `RemoteEvent` creates the `5.0s` hazard ring; Low GFX mode hides secondary ash particles while keeping the glowing perimeter ring clear.

---

## Related
- [[Ember]]
- [[Crucible Wave]]
- [[Shear Gust]]
- [[Spells Catalog.base]]
