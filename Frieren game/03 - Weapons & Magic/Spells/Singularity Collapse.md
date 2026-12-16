---
type: spell
element: Astral
role: Offensive
tier: Master
mana_cost: 90
cast_time: "1.60s"
cooldown: "36.0s"
posture_damage: Very High
status: design
vfx_palette: "Deep Indigo / Starlight Cyan"
tags:
  - spell
  - astral
  - offensive
  - master
---

# Singularity Collapse

> [!info] Concept
> Suspends a dark-indigo void core ringed by three tilted starlight orbits that compresses nearby foes inward before detonating in a devastating spatial shockwave.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Astral]] ([[Elements Master List]])
- **Tactical Role:** Offensive / Endgame Spatial Finisher
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground-targeted AoE (`16 studs` pull/blast radius, up to `55 studs` range)
- **Mana Cost:** `90`
- **Startup Time:** `1.60s` (`20%` walk speed, unmistakable cosmic telegraph)
- **Recovery Time:** `0.60s`
- **Cooldown:** `36.0s`
- **Barrier / Posture Damage:** Very High (crushes posture on detonation and flings survivors outward)

---

## 2. Mechanics & Variants
- **Standard Cast:** Summons a colossal void core `8 studs` above the target zone. After `1.60s`, it pulls all foes within `16 studs` inward for `1.40s` of crushing compression before violently detonating outward for massive damage and posture break.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* The long `1.60s` startup and `20%` caster speed give ample time to sprint/dash (`Q`) outside `16 studs` or interrupt the caster before `1.60s`.
  - *Vs Mage:* Save [[Thunderhead Step]] or [[Draft Step]] specifically to blink out of the `1.40s` compression phase before detonation.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses a **dark-indigo lens-distortion core** with **three tilted starlight-cyan orbital rings**—never flat black circles.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `1.60s`, `3` massive **starlight-cyan orbital rings** (`16 studs` wide) unfold at intersecting `45°` angles `8 studs` above the target zone while a `PointLight` (`#1E1B4B`, `Range: 26`, `Brightness: 2.5`) casts eerie indigo shadows and ground pebbles float `2 studs` upward.
2. **Active & Hit (Release VFX):** From `1.60s` to `3.00s`, the `3` rings tighten around a `5-stud` **deep-indigo refraction sphere** (`Glass` material), dragging `30` starlight cyan filaments inward. At `3.00s`, the sphere snaps to `0.5 studs` for `0.08s` (brief `0.1s` silence) before erupting into a `16-stud` **starlight-cyan & indigo shockwave torus**, `32` radial starlight shards, and a heavy `0.30s` camera shake (`0.65` amplitude) within `35 studs`.
3. **End (Decay):** Residual indigo dust and cyan star-motes drift downward over `0.6s`.

### Sound Design (SFX)
- **Cast:** Deep, resonant celestial organ drone building tension over `1.60s`.
- **Travel / Channel:** Tightening vacuum compression whine (`1.40s`), dropping into `0.08s` dead silence.
- **Hit / Block:** Massive sub-bass spatial implosion-boom followed by shimmering glass echoes.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `GetPartBoundsInRadius` (`16 studs`) pull ticks from `1.60s–3.00s` + detonation burst at `3.00s`.
- **Replication:** `RemoteEvent` syncs core `TweenService` compression and detonation shockwave.

---

## Related
- [[Astral]]
- [[Eventide Well]]
- [[Magic & Grimoire System]]
- [[Spells Catalog.base]]
