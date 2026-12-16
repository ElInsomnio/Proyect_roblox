---
type: spell
element: Folklore
role: Utility
tier: Basic
mana_cost: 10
cast_time: "0.50s"
cooldown: "10.0s"
posture_damage: N/A
status: design
vfx_palette: "Pastel Spring / Firefly Gold"
tags:
  - spell
  - folklore
  - utility
  - exploration
---

# Lantern Wisp

> [!info] Concept
> A cozy, everyday magecraft spell that summons a warm firefly-gold wisp to light up dark caverns and gently highlight nearby harvestable herbs or hidden lore plaques.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Folklore]] ([[Elements Master List]])
- **Tactical Role:** Utility / Illumination & Gathering
- **Primary Stat:** Any (unlocked via exploration & town errands)
- **Targeting Mode:** Self-companion orb (`60s` duration, `25-stud` herb/lore glint radius; **disabled in active PvP**)
- **Mana Cost:** `10`
- **Startup Time:** `0.50s` (full walk speed)
- **Recovery Time:** `0.15s`
- **Cooldown:** `10.0s`
- **Barrier / Posture Damage:** N/A (**Zero direct combat damage**)

---

## 2. Mechanics & Variants
- **Standard Cast:** Summons a cheerful floating wisp that hovers beside the caster's shoulder for `60s`, illuminating dark ruins and causing nearby gatherable herbs, mushrooms, and readable lore plaques within `25 studs` to emit a gentle gold sparkle.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee / Mage:* Disabled automatically during active PvP combat; strictly an exploration and atmospheric utility spell.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **floating pastel-spring threads** and **soft firefly-gold motes**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.50s`, `3` delicate **pastel-spring threads** (`Beam` ribbons, `#86EFAC` to `#FEF08A`) curl upward from the caster's fingertips into a small glowing knot while a `PointLight` (`#FDE047`, `Range: 10`, `Brightness: 1.4`) warms the caster's face.
2. **Active & Hit (Release VFX):** At `0.50s`, a `0.6-stud` **firefly-gold orb** (`Neon` core inside a translucent pastel-spring halo) bobs gently `1.5 studs` above the caster's right shoulder for `60s`, trailing `2–3` lazy firefly sparks (`ParticleEmitter`, `Rate: 4`) and casting a steady `22-stud` `PointLight` (`Range: 22`, `Brightness: 1.5`, shadows off). Nearby herbs/plaques within `25 studs` pulse with a soft gold sparkle `ParticleEmitter`.
3. **End (Decay):** At `60s` (or upon entering PvP), the wisp yawns into `6` drifting firefly motes that float upward and fade over `0.5s`.

### Sound Design (SFX)
- **Cast:** Gentle glass wind-chime tinkle and soft match-flare.
- **Travel / Channel:** Barely audible warm firefly hum.
- **Hit / Block:** N/A (soft bell chime when a nearby lore plaque is highlighted).

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Client-side `25-stud` proximity tag scan for `Harvestable` / `LorePlaque` attributes.
- **Replication:** `RemoteEvent` toggles companion wisp `Attachment` on character; disabled when `InCombat` state is true.

---

## Related
- [[Folklore]]
- [[Ephemeral Garden]]
- [[Progression, Economy & Quests]]
- [[Spells Catalog.base]]
