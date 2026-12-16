---
type: spell
element: Radiance
role: Defensive
tier: Intermediate
mana_cost: 30
cast_time: "0.50s"
cooldown: "10.0s"
posture_damage: Medium (vs Fiends)
status: design
vfx_palette: "Warm Ivory / Soft Gold / Pearl"
tags:
  - spell
  - radiance
  - defensive
---

# Sunlit Halo

> [!info] Concept
> Places a rotating warm-ivory solar halo behind an ally or the caster that absorbs incoming damage and bursts in a purifying pearl flash against Fiends when broken.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Radiance]] ([[Elements Master List]]) *(Forbidden to Fiend race)*
- **Tactical Role:** Defensive / Ward & Anti-Fiend Deterrent
- **Primary Stat:** Faith
- **Targeting Mode:** Ally-targeted (`40 studs` range) or Self-cast (`6.0s` duration)
- **Mana Cost:** `30`
- **Startup Time:** `0.50s` (`75%` walk speed)
- **Recovery Time:** `0.25s`
- **Cooldown:** `10.0s`
- **Barrier / Posture Damage:** Medium (`+20%` posture break vs Fiends on shatter flash)

---

## 2. Mechanics & Variants
- **Standard Cast:** Surrounds the target with a `45-HP` Radiant ward for `6.0s`. When the ward absorbs its limit and breaks, it emits an `8-stud` pearl pulse that cleanses minor Umbra hexes on the wearer and deals medium posture shock to nearby Fiends/Umbra summons.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Pop the `45-HP` ward with a quick light poke and back-step the `8-stud` shatter pulse if playing a Fiend.
  - *Vs Mage:* Strip the ward cleanly with [[Aether Lance]] or wait out the `6.0s` timer.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses a **tilted warm-ivory solar halo**—never a spherical bubble or hexagonal shield.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.50s`, a `3.5-stud` **warm-ivory solar halo** (`MeshPart` ring with `8` soft-gold sun-rays) expands behind the caster's shoulders with a `PointLight` (`#FDE68A`, `Range: 10`, `Brightness: 1.9`).
2. **Active & Hit (Release VFX):** For `6.0s`, the halo hovers `1.2 studs` behind the protected player's upper back, rotating slowly at `25°/s` and shedding `4–5` drifting pearl petals. When struck, soft-gold ripples shimmer across the halo; upon breaking, it snaps into an `8-stud` **pearl-white ring flash** (`0.2s`) and `16` ascending gold petals.
3. **End (Decay):** If unbroken at `6.0s`, the halo fades smoothly to `Transparency = 1` over `0.3s`.

### Sound Design (SFX)
- **Cast:** Clear choir-bell swell.
- **Travel / Channel:** Faint, serene golden hum.
- **Hit / Block:** Crisp porcelain-chime on hit; resonant bell-burst on break.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `RadiantWardHP` attribute (`45 HP`, `6.0s`) + `GetPartBoundsInRadius` (`8 studs`) Fiend/Umbra check on break.
- **Replication:** `RemoteEvent` welds visual halo `MeshPart` to target's `UpperTorso`.

---

## Related
- [[Radiance]]
- [[Dawn Relief]]
- [[Prismatic Aegis]]
- [[Spells Catalog.base]]
