---
type: spell
element: Folklore
role: Utility / Camp
tier: Folklore
mana_cost: 18
cast_time: "1.20s"
cooldown: "25.0s"
posture_damage: N/A
status: design
vfx_palette: "Pastel Spring / Firefly Gold"
tags:
  - spell
  - folklore
  - utility
  - exploration
---

# Ephemeral Garden

> [!info] Concept
> A seemingly "useless" everyday spell beloved by seasoned wanderers. Blooms a temporary carpet of luminous wildflowers that soothes fatigue and doubles out-of-combat recovery before tough encounters.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Folklore]] ([[Elements Master List]])
- **Tactical Role:** Camp Recovery / World Interaction
- **Primary Stat:** Any (unlocked via exploration & heartwarming errands)
- **Targeting Mode:** Ground AoE around caster (`14 studs` radius)
- **Mana Cost:** `18`
- **Startup Time:** `1.20s` (usable **only out of combat**)
- **Cooldown:** `25.0s` (`20s` field duration)

---

## 2. Mechanics & Variants
- **Sanctuary Aura:** Allies resting inside gain **`2.0x` Mana & Stamina regeneration** and clear mild Northern cold fatigue.
- **World Secrets:** Casting Ephemeral Garden before overgrown hero statues or lonely NPCs in the [[World Map & Regions|Central Lands]] unlocks secret dialogue, lore entries, and cosmetic titles.
- **Anti-Abuse:** The garden instantly dissolves if anyone inside deals or takes combat damage.

---

## 3. Original VFX & SFX Plan (Roblox)

### Visual Phases (Roblox VFX)
1. **Startup:** Soft mint-and-lavender ring expands gently across the ground.
2. **Active:** Lightweight stylized flower `MeshParts` scale upward smoothly (`TweenService`) across the `14-stud` patch while warm fireflies drift lazily above them.
3. **End:** At `20s`, flowers dissolve into rising pollen motes that vanish into the air.

### Sound Design (SFX)
- **Cast:** Gentle celesta/flute chord layered with soft grass breeze.

---

## 4. Implementation Notes (Luau)
- **Optimization:** Spawn flower meshes **client-side only** via a lightweight `SpawnFolkloreField` event using an object pool (`25–35` small meshes) so mobile/low-end FPS stays silky smooth.

---

## Related
- [[Folklore]]
- [[Magic & Grimoire System]]
- [[Progression, Economy & Quests]]
- [[Spells Catalog.base]]
