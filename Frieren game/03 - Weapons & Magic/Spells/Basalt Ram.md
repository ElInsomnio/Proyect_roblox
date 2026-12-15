---
type: spell
element: Basalt
role: Offensive / Anti-Barrier
tier: Basic
mana_cost: 26
cast_time: "0.55s"
cooldown: "5.5s"
posture_damage: Very High (Physical)
status: design
vfx_palette: "Luminous Ochre / Dark Slate"
tags:
  - spell
  - basalt
  - physical
  - anti-barrier
---

# Basalt Ram

> [!info] Concept
> Lithomancy spell that rips a dense polygonal stone monolith from the ground and launches it with **true physical mass**. It is the signature mage counter to shatter arcane barriers without stepping into melee range.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Basalt]] ([[Elements Master List]])
- **Tactical Role:** Anti-Barrier / Tactical Cover
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Heavy linear projectile (or `6s` cover pillar when holding `Shift`)
- **Mana Cost:** `26`
- **Startup Time:** `0.55s` (requires proximity to solid ground)
- **Recovery Time:** `0.30s`
- **Cooldown:** `5.5s`
- **Barrier / Posture Damage:** **Very High (`2.2x` vs. [[Prismatic Aegis]])**, treated as heavy physical mass.

---

## 2. Mechanics & Variants
- **Standard Projectile:** Launches a faceted basalt pillar with solid knockback. Hitting an arcane shield shatters or heavily drains the defender's mana.
- **Cover Mode (`Shift + Cast`):** Raises a `6.0s` solid basalt column directly ahead, blocking enemy projectiles ([[Aether Lance]]) and breaking sightlines.
- **Counterplay:**
  - *Vs Melee:* Travels slower (`~135 studs/s`) than energy bolts, so warriors can side-dash (`Q`) or cleave through it with heavy M2/Weapon Arts.
  - *Vs Mage:* Do **not** try to tank this with [[Prismatic Aegis]]—reposition laterally.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Design
> Avoids plain brown/gray boulders. Uses **sharp dark-slate polygonal monoliths veined with glowing ochre fissures** rising from geometric cracks.

### Visual Phases (Roblox VFX)
1. **Startup:** Luminous ochre fissure lines crack across the terrain beneath the spawn point while stone dust lifts (`0.3s` emergence).
2. **Active:** The monolith spins slowly along its flight axis, shedding gray grit and ochre mineral sparks.
3. **Hit:** Breaks into `8` non-colliding physics rubble chunks that tumble briefly for `1.2s` before fading.

### Sound Design (SFX)
- **Cast:** Deep tectonic stone crack and rumble.
- **Travel:** Heavy rushing wind roar.
- **Hit:** Blunt rock-on-rock slam, or glass shatter burst if breaking a magic barrier.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `Workspace:Spherecast()` (`radius ~2.2 studs`); Cover Mode spawns a server-tracked `Model` animated via `TweenService`.

---

## Related
- [[Basalt]]
- [[Prismatic Aegis]]
- [[Magic vs Melee Balance]]
- [[Spells Catalog.base]]
