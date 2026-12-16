---
type: spell
element: Basalt
role: Defensive
tier: Basic
mana_cost: 16
cast_time: "0.30s"
cooldown: "4.0s"
posture_damage: Medium
status: design
vfx_palette: "Luminous Ochre / Dark Slate Gray"
tags:
  - spell
  - basalt
  - defensive
---

# Slate Buckler

> [!info] Concept
> Raises a compact, faceted slab of dark-slate stone directly before the caster's forearm to absorb a single heavy blow or deflect light projectiles.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Basalt]] ([[Elements Master List]])
- **Tactical Role:** Defensive / Quick Guard
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Directional self-shield (`1.2s` active window, `110°` frontal arc)
- **Mana Cost:** `16`
- **Startup Time:** `0.30s` (`75%` walk speed)
- **Recovery Time:** `0.20s`
- **Cooldown:** `4.0s`
- **Barrier / Posture Damage:** Medium (reflects `Basic` projectiles if timed within first `0.35s`)

---

## 2. Mechanics & Variants
- **Standard Cast:** Summons a physical stone buckler (`55` durability) for `1.2s`. Absorbs incoming physical or magical hits; unlike [[Prismatic Aegis]], it does **not** suffer `2.5x` shatter penalty against other [[Basalt]] spells.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Circle around the `110°` frontal arc or bait the `1.2s` window before committing a heavy Weapon Art.
  - *Vs Mage:* Use curved/flanking spells like [[Crimson Barb]] or AoE ground spells like [[Pyre Spiral]].

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses a **chiseled dark-slate polygonal slab** veined with **luminous ochre cracks**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.30s`, `4` jagged **dark-slate stone fragments** (`MeshPart`, `Slate` material) snap together `2 studs` in front of the caster's off-hand, sealed by glowing **luminous ochre fissures** (`Neon` trim) and a brief `PointLight` (`#D97706`, `Range: 7`, `Brightness: 1.6`).
2. **Active & Hit (Release VFX):** The `3.5 x 4.0 stud` asymmetric polygonal buckler hovers locked to the caster's torso yaw for `1.2s`, shedding fine gray dust motes. When struck, `10` ochre mineral sparks and `6` tiny slate chips spray off the face while the ochre veins flare brightly for `0.15s` with a crisp `0.08s` camera thud (`0.15` amplitude).
3. **End (Decay):** At `1.2s` (or on break), the slab fractures into `6` non-colliding stone chunks that drop and fade over `0.45s`.

### Sound Design (SFX)
- **Cast:** Crisp stone-on-stone lock clack.
- **Travel / Channel:** Faint mineral hum.
- **Hit / Block:** Heavy granite thud on block; sharp rock-crack if shattered.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server directional dot-product check (`cos(55°)`) + `ShieldHP` attribute on caster.
- **Replication:** `RemoteEvent` welds client-side visual buckler `Model` to `UpperTorso` for `1.2s`.

---

## Related
- [[Basalt]]
- [[Basalt Ram]]
- [[Prismatic Aegis]]
- [[Spells Catalog.base]]
