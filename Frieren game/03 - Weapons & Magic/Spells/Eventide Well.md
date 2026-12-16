---
type: spell
element: Astral
role: Control
tier: Advanced
mana_cost: 50
cast_time: "0.85s"
cooldown: "18.0s"
posture_damage: Medium
status: design
vfx_palette: "Deep Indigo / Starlight Cyan"
tags:
  - spell
  - astral
  - control
---

# Eventide Well

> [!info] Concept
> Manifests a deep-indigo gravity sphere that smoothly draws enemies toward its center for two and a half seconds, setting up devastating team follow-ups.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Astral]] ([[Elements Master List]])
- **Tactical Role:** Control / Group Pull Setup
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground-targeted AoE (`14 studs` pull radius, `2.5s` duration, up to `50 studs` range)
- **Mana Cost:** `50`
- **Startup Time:** `0.85s` (`45%` walk speed)
- **Recovery Time:** `0.35s`
- **Cooldown:** `18.0s`
- **Barrier / Posture Damage:** Medium (on initial collapse; steady `20 studs/s` inward pull)

---

## 2. Mechanics & Variants
- **Standard Cast:** Places a hovering gravity core `4 studs` above the target ground. Over `2.5s`, enemies within `14 studs` are steadily pulled toward the center, making escape without a dash or mobility spell difficult.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Use your `Q` dash or [[Ochre Bulwark]]'s posture stability to resist the pull, or pressure the caster during `0.85s`.
  - *Vs Mage:* Escape cleanly with [[Draft Step]] or [[Thunderhead Step]].

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses a **deep-indigo refraction sphere** ringed by **tilted starlight-cyan orbits**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.85s`, a `14-stud` **deep-indigo ground ring** with `4` inward-pointing starlight-cyan chevrons pulses on the terrain while a `PointLight` (`#312E81`, `Range: 16`, `Brightness: 2.0`) dims the center.
2. **Active & Hit (Release VFX):** At `0.85s`, a `3.2-stud` **deep-indigo core sphere** (`Glass` material with dark void inner core) hovers `4 studs` up, encircled by `2` fast-spinning **starlight-cyan orbital rings** (`6 studs` wide). A `ParticleEmitter` pulls `20` starlight streaks inward from the `14-stud` perimeter over `2.5s`, giving pulled players a subtle radial screen-stretch feel (`+3°` FOV edge pull).
3. **End (Decay):** At `2.5s`, the core shrinks to a pinpoint and pops cleanly into `12` fading cyan motes over `0.25s`.

### Sound Design (SFX)
- **Cast:** Deep cosmic bass swell building over `0.85s`.
- **Travel / Channel:** Low, oscillating gravity-well thrum (`2.5s`).
- **Hit / Block:** Clean spatial vacuum snap at `2.5s` end.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `GetPartBoundsInRadius` (`14 studs`) ticked every `0.1s` for `2.5s` applying smooth inward velocity bias.
- **Replication:** `RemoteEvent` spawns well `Model`; Low GFX mode disables inward streak particles while keeping the core, rings, and `14-stud` perimeter clear.

---

## Related
- [[Astral]]
- [[Parallax Flick]]
- [[Tempest Vane]]
- [[Spells Catalog.base]]
