---
type: spell
element: Frost
role: Control
tier: Basic
mana_cost: 14
cast_time: "0.30s"
cooldown: "3.5s"
posture_damage: Low
status: design
vfx_palette: "Glacial Turquoise / Snow White"
tags:
  - spell
  - frost
  - control
---

# Rime Touch

> [!info] Concept
> Exudes a brisk cone of glacial mist that coats foes and terrain in slick rime, slowing aggressive rushers and priming them for Storm combos.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Frost]] ([[Elements Master List]])
- **Tactical Role:** Control / Anti-Rush Slow
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Short forward cone (`18 studs` range, `55°` arc)
- **Mana Cost:** `14`
- **Startup Time:** `0.30s` (`85%` walk speed)
- **Recovery Time:** `0.20s`
- **Cooldown:** `3.5s`
- **Barrier / Posture Damage:** Low (applies `25%` Movement Slow for `2.5s` + `4.0s` slick ice patch)

---

## 2. Mechanics & Variants
- **Standard Cast:** Sprays a `18-stud` cone of freezing mist. Enemies hit take light Frost damage and are Chilled (`-25%` speed for `2.5s`), priming them for *Conductive Shatter* (`+15%` Posture damage from [[Storm]]).
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Outspace the `18-stud` cone or **Block** to halve the slow duration; rushers with [[Ember]] spells can flash-melt the rime patch into steam.
  - *Vs Mage:* Keep mid-to-long range; [[Ember]] spells like [[Cinder Skim]] neutralize the ground patch immediately.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **asymmetric glacial-turquoise crystals** and **low-lying snow-white mist**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.30s`, `3` jagged **asymmetric turquoise ice shards** (`MeshPart`, `Ice` material) sprout briefly around the caster's extended wrist while a `PointLight` (`#22D3EE`, `Range: 8`, `Brightness: 1.7`) casts cold cyan light and `ParticleEmitter` puffs snow-white vapor.
2. **Active & Hit (Release VFX):** At `0.30s`, a `55°` cone of **snow-white freezing mist** (`ParticleEmitter`, `18` soft billowing motes) and `16` glittering **turquoise frost needles** sweeps `18 studs` forward over `0.25s`. Ground beneath the cone receives a translucent icy rime `Decal` (`4.0s` duration); hit targets briefly display small asymmetric frost crystals on their shoulders for `2.5s`.
3. **End (Decay):** Mist disperses cleanly over `0.35s` without lingering screen obstruction.

### Sound Design (SFX)
- **Cast:** Crisp frost-crackle snap.
- **Travel / Channel:** Sharp winter wind hiss.
- **Hit / Block:** Brittle ice-chime glaze on hit.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server cone check (`distance <= 18`, `dot >= cos(27.5°)`) + `4.0s` rime surface tag for *Flash Steam* detection.
- **Replication:** `UnreliableRemoteEvent` spawns client cone particles and ground rime `Decal`.

---

## Related
- [[Frost]]
- [[Frost Shards]]
- [[Fulmen Spark]]
- [[Spells Catalog.base]]
