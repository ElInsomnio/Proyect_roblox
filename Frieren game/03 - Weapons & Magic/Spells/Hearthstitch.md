---
type: spell
element: Folklore
role: Support
tier: Advanced
mana_cost: 22
cast_time: "1.10s"
cooldown: "30.0s"
posture_damage: N/A
status: design
vfx_palette: "Pastel Spring / Firefly Gold"
tags:
  - spell
  - folklore
  - support
  - camp
---

# Hearthstitch

> [!info] Concept
> Weaves warm golden threads over camp cloaks and travel gear out of combat, mending minor wear and granting fifteen minutes of cozy cold and rain resistance.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Folklore]] ([[Elements Master List]])
- **Tactical Role:** Support / Gear Preservation & Weather Comfort
- **Primary Stat:** Any (unlocked via crafting/camp errands)
- **Targeting Mode:** Self or Camp AoE (`12 studs` radius, **usable only out of combat**)
- **Mana Cost:** `22`
- **Startup Time:** `1.10s` (stationary)
- **Recovery Time:** `0.25s`
- **Cooldown:** `30.0s`
- **Barrier / Posture Damage:** N/A (**Zero combat damage**; disabled in active PvP)

---

## 2. Mechanics & Variants
- **Standard Cast:** Mends `25%` minor equipment durability wear for allies within `12 studs` and grants `15 minutes` of *Hearthwarm* (negates environmental Northern cold fatigue and rain chill penalties).
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee / Mage:* Strictly an out-of-combat camp spell; provides zero combat armor or Frost spell resistance in PvP/PvE fights.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **floating golden sewing threads** and **pastel-spring fireflies**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `1.10s`, `4` delicate **firefly-gold threads** (`Beam` curves) weave gently around the caster's hands while `10` warm motes rise and a `PointLight` (`#FDE047`, `Range: 12`, `Brightness: 1.6`) glows like a hearthfire.
2. **Active & Hit (Release VFX):** At `1.10s`, a `12-stud` **pastel-spring & gold ripple** glides across the camp floor; each ally inside is briefly encircled by `2` spiralling **golden stitch-threads** (`Trail` ribbons) around their cloak/shoulders for `0.8s`, accompanied by `8` soft fireflies.
3. **End (Decay):** Threads tuck neatly into the allies' cloaks and fade into warm golden dust over `0.4s`.

### Sound Design (SFX)
- **Cast:** Cozy crackling fireplace hum layered with soft acoustic harp notes.
- **Travel / Channel:** Gentle cloth-brushing swish.
- **Hit / Block:** Warm, comforting chime chord on buff apply.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `GetPartBoundsInRadius` (`12 studs`) out-of-combat check applying `Hearthwarm` environmental tag (`900s`).
- **Replication:** `RemoteEvent` triggers client thread-stitch animation on nearby campmates.

---

## Related
- [[Folklore]]
- [[Ephemeral Garden]]
- [[World Map & Regions]]
- [[Spells Catalog.base]]
