---
type: spell
element: Umbra
role: Offensive
tier: Basic
mana_cost: 15
cast_time: "0.30s"
cooldown: "2.0s"
posture_damage: Low
status: design
vfx_palette: "Deep Crimson / Charcoal / Plum"
tags:
  - spell
  - umbra
  - offensive
  - bleed
---

# Crimson Barb

> [!info] Concept
> Flings a curved, jagged crescent of plum-and-crimson thread that bends slightly around frontal weapon guards to inflict stinging Bleed.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Umbra]] ([[Elements Master List]])
- **Tactical Role:** Offensive / Guard-Bypass Poke
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Curved mid-range projectile (`145 studs/s`, `42 studs` range)
- **Mana Cost:** `15`
- **Startup Time:** `0.30s` (full walk speed)
- **Recovery Time:** `0.20s`
- **Cooldown:** `2.0s`
- **Barrier / Posture Damage:** Low (pierces `40%` of passive weapon block as chip + applies `3.0s` Bleed)

---

## 2. Mechanics & Variants
- **Standard Cast:** Fires a crescent-shaped crimson needle that curves slightly inward (`Left` or `Right` depending on camera strafe) to clip around narrow frontal guards. Deals light direct damage, `40%` block-pierce chip, and `3.0s` Bleed.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* **Parry (`F`)** cleanly negates both the hit and the Bleed stack; side-dash (`Q`) toward the outer curve.
  - *Vs Mage:* [[Prismatic Aegis]] blocks the needle cleanly; [[Radiance]] spells like [[Mote of Grace]] purge the Bleed stack.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **jagged crimson-plum crescents** and **woven charcoal filaments**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.30s`, a `1.3-stud` **jagged plum-and-crimson crescent** (`MeshPart`, razor-edged hook) spins around the caster's index/middle fingers while `3` thin charcoal-black threads coil around the wrist and a `PointLight` (`#DC2626`, `Range: 7`, `Brightness: 1.5`) casts a dark red glint.
2. **Active & Hit (Release VFX):** At `0.30s`, the crescent arcs along a subtle Bezier curve toward the cursor, trailing a **woven crimson-and-plum `Trail`** (`Lifetime: 0.28s`) and tiny charcoal thread-wisps. On impact, it bursts into `10` sharp crimson needle-sparks and leaves `3` faint snapping threads around the target's torso (`3.0s` Bleed indicator).
3. **End (Decay):** At max range, the crescent unravels into `5` dark-plum ash threads over `0.2s`.

### Sound Design (SFX)
- **Cast:** Sharp silk-thread snap and metallic needle-draw.
- **Travel / Channel:** Crisp whistling crescent slice.
- **Hit / Block:** Wet thread-slash on hit; muted scrape if parried.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Stepped `Raycast` along a quadratic Bezier path on `RunService.Heartbeat`.
- **Replication:** `UnreliableRemoteEvent` sends Bezier control point so client crescent rotation matches server path.

---

## Related
- [[Umbra]]
- [[Stillness Veil]]
- [[Mote of Grace]]
- [[Spells Catalog.base]]
