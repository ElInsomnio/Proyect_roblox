---
type: spell
element: Radiance
role: Support
tier: Advanced
mana_cost: 46
cast_time: "0.85s"
cooldown: "18.0s"
posture_damage: High (vs Fiends)
status: design
vfx_palette: "Warm Ivory / Soft Gold / Pearl"
tags:
  - spell
  - radiance
  - support
  - cleanse
---

# Sanctified Chime

> [!info] Concept
> Rings a resonant ivory-gold bell aura across a wide radius, purging Umbra bleeds and hexes from allies while staggering Fiends and dark constructs.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Radiance]] ([[Elements Master List]]) *(Forbidden to Fiend race)*
- **Tactical Role:** Support / Mass Cleanse & Anti-Fiend Pulse
- **Primary Stat:** Faith
- **Targeting Mode:** Radial AoE around caster (`18 studs` radius)
- **Mana Cost:** `46`
- **Startup Time:** `0.85s` (`50%` walk speed)
- **Recovery Time:** `0.30s`
- **Cooldown:** `18.0s`
- **Barrier / Posture Damage:** High vs Fiends & Umbra summons (`+20%` posture break); Low vs standard foes

---

## 2. Mechanics & Variants
- **Standard Cast:** Emits a purifying bell shockwave out to `18 studs`. Allies inside have **all** [[Umbra]] Bleed/Hex, [[Ember]] Burn, and [[Frost]] Chill stacks cleansed and recover `20%` Posture; Fiends and Umbra summons inside take heavy Posture damage and have active [[Phantom Silhouette]] decoys dispelled.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Interrupt the `0.85s` startup with [[Aether Snap]] or a fast melee stagger, or back-dash (`Q`) outside `18 studs` if playing a Fiend.
  - *Vs Mage:* Re-apply pressure after the `18.0s` cleanse window is spent.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **concentric warm-ivory solar halos** and **expanding pearl-gold soundwaves**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.85s`, the caster raises their staff/chime; `2` **soft-gold solar halos** (`3 studs` wide) converge downward toward the caster's feet while `12` ascending pearl petals spiral upward and a `PointLight` (`#FEF08A`, `Range: 14`, `Brightness: 2.2`) brightens steadily.
2. **Active & Hit (Release VFX):** At `0.85s`, a `18-stud` **warm-ivory dome-wave** (`MeshPart` hemisphere, `Transparency: 0.55`) and a crisp **soft-gold ground ring** expand outward in `0.30s`, shedding `24` drifting pearl petals. Cleansed allies briefly shimmer with a `0.4s` warm-gold `Highlight`; Fiends hit suffer a crisp `0.15s` camera tremor (`0.25` amplitude) and pearl flash.
3. **End (Decay):** The expanding wave fades to `Transparency = 1` at `18 studs` while petals linger upward for `0.6s`.

### Sound Design (SFX)
- **Cast:** Ascending cathedral-chime resonance building over `0.85s`.
- **Travel / Channel:** Deep, pure temple-bell toll ringing across `18 studs`.
- **Hit / Block:** Harmonious shimmer on ally cleanse; sharp searing chime on Fiend hit.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `GetPartBoundsInRadius` (`18 studs`) at `0.85s` splitting Ally (Cleanse + Posture) and Enemy/Fiend (Purge + Posture Damage).
- **Replication:** `RemoteEvent` triggers bell shockwave tween and ally cleanse highlights.

---

## Related
- [[Radiance]]
- [[Dawn Relief]]
- [[Bloodmoon Loom]]
- [[Spells Catalog.base]]
