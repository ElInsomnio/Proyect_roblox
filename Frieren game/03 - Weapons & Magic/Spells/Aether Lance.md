---
type: spell
element: Aether
role: Offensive
tier: Basic
mana_cost: 14
cast_time: "0.30s / 0.75s"
cooldown: "1.4s / 4.5s"
posture_damage: Medium
status: prototype_ready
vfx_palette: "Cobalt Blue / Pale Gold"
tags:
  - spell
  - aether
  - offensive
  - prototype
---

# Aether Lance

> [!info] Concept
> The foundational offensive spell of modern magecraft. Fires a concentrated shard of pure arcane mana designed to pressure shields and punish openings at mid-to-long range.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Aether]] ([[Elements Master List]])
- **Tactical Role:** Offensive / Consistent Ranged Pressure
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Fast linear projectile (dual cast mode)
- **Mana Cost:** `14` (Burst Mode) | `32` (Focused Lance)
- **Startup Time:** `0.30s` (full walk speed) | `0.75s` (`65%` walk speed)
- **Recovery Time:** `0.20s` | `0.35s`
- **Cooldown:** `1.4s` (up to 3 rapid charges) | `4.5s`
- **Barrier / Posture Damage:** Medium vs. weapon guard; **Low–Medium** vs. [[Prismatic Aegis]].

---

## 2. Mechanics & Variants
- **Tap Cast (Burst Mode):** Fires a crisp, lightweight dart ideal for close-mid duels, interrupting careless casts, and testing barriers.
- **Hold Cast (Focused Lance):** Charges a high-velocity piercing lance with long reach and heavier impact.
- **Counterplay:**
  - *Vs Melee:* **Burst Mode** can be **Parried (`F`)** cleanly with a melee weapon to deflect the bolt aside. Focused Lance has a clear `0.75s` audio-visual cue for lateral dashing (`Q`).
  - *Vs Mage:* Blocked efficiently with directional [[Prismatic Aegis]] at low mana drain.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Design
> Instead of flat white/black spell circles or plain white beams, this spell uses **counter-rotating octagonal rings** and a **cobalt-blue crystalline spearhead trailing spiral gold filaments**.

### Visual Phases (Roblox VFX)
1. **Startup:** Twin **octagonal cobalt rings** spin in opposite directions at the staff tip while pale gold light converges into a sharp needle core.
2. **Active:** A faceted spearhead `MeshPart` travels forward with a translucent blue-violet `Trail` and two helical gold light ribbons spiraling behind it.
3. **Hit:** Shatters into `10–14` tiny geometric shards plus a crisp `0.15s` refraction pulse.
4. **End:** The caster's octagonal rings snap inward over `0.2s`, dropping soft fading sparks.

### Sound Design (SFX)
- **Cast:** Ascending crystalline hum (soft bell + tight bass swell).
- **Travel:** Sharp ethereal air-slice whistle.
- **Hit / Parry:** Crisp glass crack on impact, or clean metallic-arcane ring if deflected with a melee parry.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Stepped `Raycast` on `RunService.Heartbeat` (`210 studs/s` Burst, `300 studs/s` Focused) to prevent tunneling at high speeds.
- **Replication:** Client plays arm pose and startup rings instantly; server validates mana/state and broadcasts trajectory via `UnreliableRemoteEvent`.

---

## Related
- [[Prismatic Aegis]]
- [[Magic & Grimoire System]]
- [[Magic vs Melee Balance]]
- [[Spells Catalog.base]]
