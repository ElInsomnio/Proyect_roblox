---
type: spell
element: Umbra
role: Utility
tier: Advanced
mana_cost: 38
cast_time: "0.35s"
cooldown: "14.0s"
posture_damage: Medium
status: design
vfx_palette: "Deep Crimson / Charcoal / Plum"
tags:
  - spell
  - umbra
  - utility
  - stealth
---

# Phantom Silhouette

> [!info] Concept
> Leaves behind a woven plum-charcoal decoy mimicking the caster's stance while the real mage slips into brief semi-transparency, bursting into jagged crescents if the decoy is struck.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Umbra]] ([[Elements Master List]])
- **Tactical Role:** Utility / Deception & Counter-Burst
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Self-reposition (`3.0s` decoy & `2.2s` `70%` transparency stealth)
- **Mana Cost:** `38`
- **Startup Time:** `0.35s` (full walk speed)
- **Recovery Time:** `0.15s`
- **Cooldown:** `14.0s`
- **Barrier / Posture Damage:** Medium (`10-stud` crescent burst if decoy is hit)

---

## 2. Mechanics & Variants
- **Standard Cast:** Spawns a shadowy thread-decoy at the caster's position while turning the real caster `70%` translucent for `2.2s` (broken early if the caster attacks). If an enemy strikes the decoy, it explodes in a `10-stud` ring of jagged crescents applying Bleed.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Watch for the subtle plum footstep wisps of the real caster rather than swinging blindly at the stationary decoy.
  - *Vs Mage:* [[Radiance]] pulses like [[Sanctified Chime]] dispel both the decoy and the stealth instantly.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses a **woven charcoal-and-plum thread silhouette** and **jagged crimson crescent shards**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.35s`, `6` **woven plum filaments** wrap upward around the caster's body while a `PointLight` (`#581C87`, `Range: 8`, `Brightness: 1.4`) dims the caster's silhouette.
2. **Active & Hit (Release VFX):** At `0.35s`, a **charcoal-and-plum wireframe decoy** (`Model` matching caster pose, `Highlight` outline in Deep Crimson) remains behind for `3.0s` while the real caster shifts to `Transparency = 0.70` for `2.2s`. If struck, the decoy shatters in `0.15s` into `12` spinning **deep-crimson crescent blades** (`MeshParts`) radiating `10 studs` outward with a brief `0.12s` crimson camera vignette on hit foes.
3. **End (Decay):** At `3.0s` (if unhit), the decoy unravels into rising charcoal threads over `0.35s`.

### Sound Design (SFX)
- **Cast:** Whispering cloth-rip and hollow shadow chime.
- **Travel / Channel:** Faint, eerie silk rustle.
- **Hit / Block:** Sharp, startling glass-and-thread burst if the decoy is struck.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server decoy `Model` (`Health = 1`) + `GetPartBoundsInRadius` (`10 studs`) on decoy hit.
- **Replication:** `RemoteEvent` applies client-side character transparency (`0.70` to enemies, `0.45` to caster/allies) and spawns decoy.

---

## Related
- [[Umbra]]
- [[Stillness Veil]]
- [[Sanctified Chime]]
- [[Spells Catalog.base]]
