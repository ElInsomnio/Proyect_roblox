---
type: spell
element: Radiance
role: Support
tier: Basic
mana_cost: 15
cast_time: "0.45s"
cooldown: "4.0s"
posture_damage: N/A
status: design
vfx_palette: "Warm Ivory / Soft Gold / Pearl"
tags:
  - spell
  - radiance
  - support
  - healing
---

# Mote of Grace

> [!info] Concept
> Releases a gentle, pearl-gold solar mote that glides to an injured ally (or the caster) to mend light wounds and cleanse minor burn or bleed afflictions.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Radiance]] ([[Elements Master List]]) *(Forbidden to Fiend race)*
- **Tactical Role:** Support / Single-Target Heal & Cleanse
- **Primary Stat:** Faith
- **Targeting Mode:** Homing ally orb (`45 studs` range; defaults to self if no ally targeted)
- **Mana Cost:** `15`
- **Startup Time:** `0.45s` (`80%` walk speed)
- **Recovery Time:** `0.20s`
- **Cooldown:** `4.0s`
- **Barrier / Posture Damage:** N/A (restores modest HP + cleanses `1` minor Burn or Umbra Bleed stack)

---

## 2. Mechanics & Variants
- **Standard Cast:** Launches a soft-homing pearl orb to the ally nearest the cursor (or self if holding `Shift` / no target). Restores `18–26` HP (scales with Faith) and purges `1` minor Burn or Bleed stack via *Sanctified Purge*.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Pressure the healer during the `0.45s` open-palm startup to interrupt or punish the recovery window.
  - *Vs Mage:* Apply multi-stack [[Umbra]] bleeds or burst faster than the `4.0s` cooldown.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses a **miniature warm-ivory solar halo** and **ascending pearl petals**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.45s`, a `1.4-stud` **warm-ivory solar halo** (`MeshPart` ring with soft gold inner rim) rotates gently above the caster's upturned palm while a `PointLight` (`#FEF3C7`, `Range: 8`, `Brightness: 1.6`) warms the caster's face and `5` pearl-gold motes drift upward.
2. **Active & Hit (Release VFX):** At `0.45s`, a glowing `0.9-stud` **pearl-gold orb** glides toward the target (`65 studs/s`) with a delicate `Trail` (`Lifetime: 0.35s`, Soft Gold to Transparent). Upon touching the ally, it blooms into `12` **ascending pearl petals** (`ParticleEmitter`) and a `2.5-stud` warm-ivory ring around their torso, gently clearing dark bleed sparks if cleansed.
3. **End (Decay):** Petals rise `4 studs` and fade to `Transparency = 1` over `0.5s`.

### Sound Design (SFX)
- **Cast:** Warm harp arpeggio and soft sunlit chime.
- **Travel / Channel:** Gentle crystalline bell hum.
- **Hit / Block:** Soothing resonant chord on heal.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server ally-lock validation (`45 studs` max) + guaranteed heal resolution on travel completion.
- **Replication:** `UnreliableRemoteEvent` animates client homing orb `TweenService` / Bezier curve.

---

## Related
- [[Radiance]]
- [[Dawn Relief]]
- [[Crimson Barb]]
- [[Spells Catalog.base]]
