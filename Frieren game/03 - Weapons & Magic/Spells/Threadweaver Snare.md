---
type: spell
element: Umbra
role: Control
tier: Intermediate
mana_cost: 28
cast_time: "0.45s"
cooldown: "8.5s"
posture_damage: Low
status: design
vfx_palette: "Deep Crimson / Charcoal / Plum"
tags:
  - spell
  - umbra
  - control
---

# Threadweaver Snare

> [!info] Concept
> Anchors four charcoal-crimson filaments across the ground; enemies crossing the web are briefly tethered and suffer Bleed ticks if they attempt to dash.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Umbra]] ([[Elements Master List]])
- **Tactical Role:** Control / Anti-Dash Trap
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground-placed web (`9-stud` radius, up to `35 studs` range, `7.0s` duration)
- **Mana Cost:** `28`
- **Startup Time:** `0.45s` (`75%` walk speed)
- **Recovery Time:** `0.25s`
- **Cooldown:** `8.5s`
- **Barrier / Posture Damage:** Low (tethers movement to `9 studs` for `1.8s` + Bleed if target dashes)

---

## 2. Mechanics & Variants
- **Standard Cast:** Throws 4 woven filaments onto a `9-stud` ground patch. The first enemy to step into the web is tethered to the center for `1.8s` (cannot leave `9 studs`), and using a dash (`Q`) while tethered snaps the threads for burst Bleed damage.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Walk out of the `9-stud` ring before `1.8s` expires without wasting your `Q` dash, or leap over the low threads.
  - *Vs Mage:* [[Radiance]] spells ([[Sanctified Chime]]) or [[Ember]] area flames burn away the snare immediately.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **criss-crossing charcoal-and-crimson filaments** anchored by **tiny jagged crescent pins**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.45s`, `4` **deep-crimson thread spools** flare at the caster's fingertips with a `PointLight` (`#991B1B`, `Range: 8`, `Brightness: 1.5`).
2. **Active & Hit (Release VFX):** At `0.45s`, `4` **charcoal-and-plum `Beam` filaments** (`Width: 0.15 studs`) shoot outward into the target ground, pinned by `4` tiny **jagged crescent stakes** (`MeshPart`). When an enemy triggers the web, `4` taut **deep-crimson `Beams`** snap from the stakes to the target's ankles for `1.8s`, pulsing bright red if they dash and bursting `12` crimson sparks on snap.
3. **End (Decay):** At `7.0s` (or post-tether), stakes sink and threads curl into charcoal wisps over `0.3s`.

### Sound Design (SFX)
- **Cast:** Rapidly flicked harp-wire zing.
- **Travel / Channel:** Tight metallic-thread tension hum while tethered.
- **Hit / Block:** Sharp violin-string snap if broken by a dash.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `GetPartBoundsInRadius` (`9 studs`) trigger + `1.8s` distance-clamp/dash-listener on victim.
- **Replication:** `RemoteEvent` creates `Beam` anchors on client; `UnreliableRemoteEvent` animates tether snap.

---

## Related
- [[Umbra]]
- [[Stillness Veil]]
- [[Sanctified Chime]]
- [[Spells Catalog.base]]
