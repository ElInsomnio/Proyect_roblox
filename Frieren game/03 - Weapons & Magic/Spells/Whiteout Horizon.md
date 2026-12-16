---
type: spell
element: Frost
role: Control
tier: Master
mana_cost: 75
cast_time: "1.30s"
cooldown: "30.0s"
posture_damage: High
status: design
vfx_palette: "Glacial Turquoise / Snow White"
tags:
  - spell
  - frost
  - control
  - master
---

# Whiteout Horizon

> [!info] Concept
> Manifests a localized blizzard dome of orbiting ice prisms and biting snow-white mist that drains enemy stamina and slows incoming projectiles.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Frost]] ([[Elements Master List]])
- **Tactical Role:** Control / Zone Lockdown
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground-targeted AoE dome (`20 studs` radius, `6.5s` duration, up to `50 studs` range)
- **Mana Cost:** `75`
- **Startup Time:** `1.30s` (`35%` walk speed)
- **Recovery Time:** `0.45s`
- **Cooldown:** `30.0s`
- **Barrier / Posture Damage:** High (over `6.5s` ticks; slows enemy projectiles passing through by `40%`)

---

## 2. Mechanics & Variants
- **Standard Cast:** Summons a `20-stud` blizzard zone for `6.5s`. Enemies inside suffer `-35%` movement speed, steady stamina drain, and light Frost ticks; enemy linear projectiles crossing the dome lose `40%` velocity.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Use the `1.30s` startup to dash clear of the `20-stud` marker, or pressure the caster before the dome settles.
  - *Vs Mage:* Drop [[Caldera Coronation]] or [[Pyre Spiral]] into the blizzard to trigger massive *Flash Steam* and melt the zone early (`-3.0s` duration).

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **orbiting asymmetric turquoise prisms** and **layered snow-white wind ribbons**—capped under `30%` screen opacity for visual clarity.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `1.30s`, `4` large **asymmetric glacial-turquoise prisms** (`MeshPart`, `4 studs` tall) rise at the cardinal edges of a `20-stud` frosted ground ring while a `PointLight` (`#67E8F9`, `Range: 22`, `Brightness: 2.5`) bathes the area in pale cyan.
2. **Active & Hit (Release VFX):** At `1.30s`, the `4` prisms orbit the `20-stud` perimeter at `12 studs` height, trailing translucent **snow-white `Beam` wind ribbons** (`Transparency: 0.65`) while `2` lightweight `ParticleEmitters` circulate swirling snowflakes and turquoise ice dust (`<= 28%` screen obscurity). Enemies inside show crisp frost-breath particles and take `0.1s` micro-shiver feedback on every `1.0s` freeze pulse.
3. **End (Decay):** At `6.5s`, the orbiting prisms shatter into harmless glittering snow motes over `0.5s`.

### Sound Design (SFX)
- **Cast:** Hollow alpine horn resonance and rising blizzard howl.
- **Travel / Channel:** Steady, crisp winter gale wind loop for `6.5s`.
- **Hit / Block:** Periodic crystalline frost-chime pulses every `1.0s`.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `GetPartBoundsInRadius` (`20 studs`) ticked every `0.5s` + projectile speed modifier hook in `MagicService`.
- **Replication:** `RemoteEvent` spawns dome; Low GFX mode disables ambient snowflakes while keeping the orbiting prisms and perimeter ring visible.

---

## Related
- [[Frost]]
- [[Frost Shards]]
- [[Skybreaker Judgment]]
- [[Spells Catalog.base]]
