---
type: spell
element: Aether
role: Offensive
tier: Intermediate
mana_cost: 28
cast_time: "0.50s"
cooldown: "6.0s"
posture_damage: Medium
status: design
vfx_palette: "Cobalt Blue / Aquamarine / Pale Gold"
tags:
  - spell
  - aether
  - offensive
---

# Rhombic Volley

> [!info] Concept
> Manifests a fan of four floating aquamarine prisms behind the caster's shoulders that fire in a staggered rhythm to overwhelm single-timing parries.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Aether]] ([[Elements Master List]])
- **Tactical Role:** Offensive / Staggered Pressure
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** 4 sequential linear projectiles (`180 studs/s`, `65 studs` max range)
- **Mana Cost:** `28`
- **Startup Time:** `0.50s` (`75%` walk speed)
- **Recovery Time:** `0.25s`
- **Cooldown:** `6.0s`
- **Barrier / Posture Damage:** Medium total across all 4 darts (Low per dart)

---

## 2. Mechanics & Variants
- **Standard Cast:** Summons 4 hovering prisms that launch one every `0.14s` toward the current cursor point, allowing slight aim tracking between shots.
- **Alternate / Charged Cast:** Holding `Shift + Cast` fires all 4 simultaneously in a tight horizontal spread (`12°` cone) for close-range burst.
- **Counterplay:**
  - *Vs Melee:* Sprinting laterally (`Q` dash) dodges the staggered volley; parrying the first bolt gives brief multi-parry grace if timed cleanly.
  - *Vs Mage:* [[Prismatic Aegis]] absorbs all 4 bolts cleanly for modest mana drain.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **four floating aquamarine-and-gold rhombus prisms** arranged in an arc.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.50s`, `4` faceted **aquamarine rhombus prisms** (`MeshPart`, `1.8 studs` tall) materialize in a `110°` arc `2.5 studs` behind the caster's shoulders, each framed by a thin rotating **pale-gold octagonal wire**. A shared `PointLight` (`#3B82F6`, `Range: 10`, `Brightness: 2.0`) illuminates the caster's back while each prism emits `3–4` rising gold motes.
2. **Active & Hit (Release VFX):** Every `0.14s`, one prism snaps forward, transforming into a sleek **cobalt-blue dart** with an `Attachment`-driven `Trail` (`Lifetime: 0.22s`, gradient Aquamarine to Transparent) and a `0.8-stud` pale-gold ring left at its launch point. On impact, each dart bursts into `8` tiny diamond-shaped shards and a `1.5-stud` flat cobalt flash decal (`0.18s` fade).
3. **End (Decay):** Empty launch rings shrink to `0` over `0.2s` after the fourth dart fires.

### Sound Design (SFX)
- **Cast:** Four ascending harp-like crystal plucks during prism summon.
- **Travel / Channel:** Rapid staggered air-whistles (`0.14s` intervals).
- **Hit / Block:** Crisp crystalline shatter on hit; resonant chime on shield absorption.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Stepped `Raycast` per projectile on `RunService.Heartbeat`.
- **Replication:** Server spawns projectile IDs and broadcasts launch timestamps via `UnreliableRemoteEvent` to sync client prism firing.

---

## Related
- [[Aether]]
- [[Aether Lance]]
- [[Prismatic Aegis]]
- [[Spells Catalog.base]]
