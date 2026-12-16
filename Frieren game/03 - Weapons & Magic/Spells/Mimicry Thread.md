---
type: spell
element: Folklore
role: Utility
tier: Intermediate
mana_cost: 16
cast_time: "0.70s"
cooldown: "15.0s"
posture_damage: N/A
status: design
vfx_palette: "Pastel Spring / Firefly Gold"
tags:
  - spell
  - folklore
  - utility
  - detection
---

# Mimicry Thread

> [!info] Concept
> A famously practical dungeon-delver's trick that sends a pastel-spring thread toward any suspicious chest or crate, harmlessly revealing Mimics before you open them.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Folklore]] ([[Elements Master List]])
- **Tactical Role:** Utility / Mimic & Trap Detection
- **Primary Stat:** Any (unlocked via exploration & dungeon quests)
- **Targeting Mode:** Targeted prop/chest ray (`28 studs` range; **disabled in active PvP**)
- **Mana Cost:** `16`
- **Startup Time:** `0.70s` (`80%` walk speed)
- **Recovery Time:** `0.20s`
- **Cooldown:** `15.0s`
- **Barrier / Posture Damage:** N/A (**Zero direct combat damage**)

---

## 2. Mechanics & Variants
- **Standard Cast:** Sends a probing thread to the targeted chest, barrel, or container. If genuine, it chimes warmly in pastel spring; if a Mimic or trapped chest, the thread snaps bright amber-red and rattles the lid harmlessly without triggering the ambush.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee / Mage:* Disabled in active PvP; does not damage Mimics (you still have to fight or avoid them once revealed).

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses a **slender pastel-spring floating thread** and **firefly-gold detection sparks**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.70s`, a `1.0-stud` spool of **pastel-spring & firefly-gold thread** (`MeshPart` + `ParticleEmitter`) unwinds smoothly from the caster's index finger with a soft `PointLight` (`#86EFAC`, `Range: 7`, `Brightness: 1.3`).
2. **Active & Hit (Release VFX):** At `0.70s`, a delicate **pastel-spring `Beam` filament** (`Width: 0.12 studs`, wavy sine curve) glides `28 studs` to the targeted container in `0.25s`. If genuine, `8` soft **firefly-gold motes** bloom gently over the lid; if a Mimic, the thread flashes **bright amber-gold** and snaps back as the chest lid trembles for `0.4s` with `10` warning sparks.
3. **End (Decay):** The `Beam` thread dissolves from caster to tip over `0.3s`.

### Sound Design (SFX)
- **Cast:** Soft lute-string pluck.
- **Travel / Channel:** Light whistling silk-thread glide.
- **Hit / Block:** Pleasant celesta chime if safe; comical wooden *clack-rattle* if a Mimic.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `Raycast` (`28 studs`) checking `IsMimic` / `IsTrapped` boolean attributes on `Interactable` chests.
- **Replication:** `RemoteEvent` plays safe-chime or Mimic-rattle client VFX without aggroing the Mimic entity.

---

## Related
- [[Folklore]]
- [[Ephemeral Garden]]
- [[Lantern Wisp]]
- [[Spells Catalog.base]]
