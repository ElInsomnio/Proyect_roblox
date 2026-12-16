---
type: spell
element: Astral
role: Control
tier: Basic
mana_cost: 18
cast_time: "0.35s"
cooldown: "4.5s"
posture_damage: Low
status: design
vfx_palette: "Deep Indigo / Starlight Cyan"
tags:
  - spell
  - astral
  - control
---

# Parallax Flick

> [!info] Concept
> Places a tiny indigo lens-distortion orb at range that pops after a brief beat, nudging foes off-balance and interrupting unarmored casts.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Astral]] ([[Elements Master List]])
- **Tactical Role:** Control / Ranged Micro-Disruption
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Cursor-placed point (`40 studs` range, `6-stud` pop radius)
- **Mana Cost:** `18`
- **Startup Time:** `0.35s` (full walk speed)
- **Recovery Time:** `0.20s`
- **Cooldown:** `4.5s`
- **Barrier / Posture Damage:** Low (nudges targets `4 studs` toward or away from center; interrupts `Basic` startups)

---

## 2. Mechanics & Variants
- **Standard Cast:** Spawns a miniature gravity node at the cursor point that implodes after `0.40s`, pulling foes inside `6 studs` inward `4 studs` and breaking light concentration.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Step outside the `6-stud` cyan ring during the `0.40s` delay or brace with a hyperarmor Weapon Art.
  - *Vs Mage:* Ignore with [[Prismatic Aegis]] or [[Octagonal Bastion]].

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **tilted starlight-cyan orbiting rings** and a **deep-indigo refraction sphere**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.35s`, a `1.2-stud` **starlight-cyan orbiting ring** (`MeshPart`) spins briskly around the caster's fingertips while a `PointLight` (`#4338CA`, `Range: 7`, `Brightness: 1.5`) pulses deep indigo.
2. **Active & Hit (Release VFX):** At `0.35s`, a `1.4-stud` **deep-indigo glass refraction orb** (`Glass` material, `Transparency: 0.35`) encircled by `2` tilted cyan rings appears at the target point for `0.40s`, drawing `8` tiny starlight motes inward. At `0.75s`, it implodes into a `6-stud` **starlight-cyan ring flash** (`0.15s`) with a crisp `0.08s` camera FOV micro-pinch (`-2°`) on victims.
3. **End (Decay):** Ring fades to `Transparency = 1` over `0.15s`.

### Sound Design (SFX)
- **Cast:** Soft cosmic glass-bell tap.
- **Travel / Channel:** Brief `0.40s` reverse-reverb vacuum hum.
- **Hit / Block:** Crisp, muted sub-bass spatial *pop*.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `GetPartBoundsInRadius` (`6 studs`) at `0.75s` applying inward `4-stud` nudge.
- **Replication:** `UnreliableRemoteEvent` spawns orb and `0.40s` implosion tween on clients.

---

## Related
- [[Astral]]
- [[Eventide Well]]
- [[Aether Snap]]
- [[Spells Catalog.base]]
