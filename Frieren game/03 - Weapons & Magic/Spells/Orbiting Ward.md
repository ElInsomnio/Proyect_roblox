---
type: spell
element: Astral
role: Defensive
tier: Intermediate
mana_cost: 32
cast_time: "0.50s"
cooldown: "11.0s"
posture_damage: N/A
status: design
vfx_palette: "Deep Indigo / Starlight Cyan"
tags:
  - spell
  - astral
  - defensive
---

# Orbiting Ward

> [!info] Concept
> Sets three starlight-cyan orbital rings circling the caster; each ring intercepts one incoming linear projectile by warping its path harmlessly aside.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Astral]] ([[Elements Master List]])
- **Tactical Role:** Defensive / Anti-Projectile Orbit
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Self-orbit (`3` charges, `10.0s` max duration)
- **Mana Cost:** `32`
- **Startup Time:** `0.50s` (`80%` walk speed)
- **Recovery Time:** `0.20s`
- **Cooldown:** `11.0s`
- **Barrier / Posture Damage:** N/A (each charge bends `1` non-Master linear projectile harmlessly past the caster; does not block melee)

---

## 2. Mechanics & Variants
- **Standard Cast:** Grants `3` orbiting spatial rings for `10.0s`. Whenever a linear projectile (such as [[Aether Lance]], [[Rhombic Volley]], or arrows) enters `4 studs` of the caster, `1` ring flashes and warps the projectile `45°` off-course.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Walk in and strike freely—the ward provides **zero** protection against melee swings or AoE ground spells.
  - *Vs Mage:* Strip charges quickly with rapid multi-hit spells like [[Rhombic Volley]] or bypass with AoE zones like [[Skybreaker Judgment]].

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **three tilted starlight-cyan orbital rings**—never a dome or hexagonal barrier.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.50s`, `3` **starlight-cyan orbital rings** (`2.2 studs` diameter, `Neon` core with deep-indigo outer bevel) unfurl around the caster's torso at intersecting `35°` orbital tilts while a `PointLight` (`#38BDF8`, `Range: 9`, `Brightness: 1.7`) glows softly.
2. **Active & Hit (Release VFX):** The `3` rings orbit smoothly at `90°/s`, shedding `3–4` tiny starlight dust motes. When a projectile is intercepted, `1` ring snaps outward to `4 studs`, flashes a `0.15s` **deep-indigo lens-warp bubble** (`Glass` sphere) at the intercept point, and scatters `10` cyan sparks as the deflected bolt bends harmlessly away.
3. **End (Decay):** Unused rings shrink inward and vanish over `0.3s` at `10.0s`.

### Sound Design (SFX)
- **Cast:** Three ascending crystal-chime tones as each ring locks into orbit.
- **Travel / Channel:** Faint, serene cosmic hum.
- **Hit / Block:** Distinct *vworp-ping* spatial deflection sound per ring consumed.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `AstralWardCharges = 3` attribute checked inside `MagicService` projectile hit validation (`4-stud` intercept radius).
- **Replication:** `RemoteEvent` attaches `3` client-animated orbital `MeshParts` to `HumanoidRootPart`.

---

## Related
- [[Astral]]
- [[Prismatic Aegis]]
- [[Rhombic Volley]]
- [[Spells Catalog.base]]
