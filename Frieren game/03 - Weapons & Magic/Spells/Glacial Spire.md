---
type: spell
element: Frost
role: Defensive
tier: Intermediate
mana_cost: 28
cast_time: "0.45s"
cooldown: "9.0s"
posture_damage: Medium
status: design
vfx_palette: "Glacial Turquoise / Snow White"
tags:
  - spell
  - frost
  - defensive
---

# Glacial Spire

> [!info] Concept
> Erupts an asymmetric spire of glacial ice beneath the caster to vault out of melee pressure—or beneath a distant foe to freeze their momentum.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Frost]] ([[Elements Master List]])
- **Tactical Role:** Defensive / Elevation & Peel
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Self-feet (default) or Ground-targeted (`36 studs` range, `4.5-stud` radius)
- **Mana Cost:** `28`
- **Startup Time:** `0.45s` (`75%` walk speed)
- **Recovery Time:** `0.25s`
- **Cooldown:** `9.0s`
- **Barrier / Posture Damage:** Medium (on enemy hit; self-cast launches caster `14 studs` upward)

---

## 2. Mechanics & Variants
- **Standard Cast (Self-Peel):** Erupts a `9-stud` ice spire under the caster's feet, launching them `14 studs` upward into the air while pushing adjacent melee rushers back `6 studs`.
- **Target Cast (`Shift + Cast` at cursor):** Raises the spire under an enemy's feet (`0.45s` frost-ring warning), popping them up and applying `30%` Chill for `2.0s`.
- **Counterplay:**
  - *Vs Melee:* Side-step the `4.5-stud` frost patch during `0.45s` or use an upward anti-air slash if the mage launches themselves.
  - *Vs Mage:* [[Ember]] spells shatter the `4.0s` spire immediately into *Flash Steam*.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses an **asymmetric, jagged turquoise crystal spire**—never smooth cylindrical pillars.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.45s`, a `4.5-stud` **asymmetric crystal star-trace** (`Decal` in snow-white & turquoise) etches onto the ground beneath the target point while cold mist swirls inward and a `PointLight` (`#06B6D4`, `Range: 10`, `Brightness: 2.0`) glows from the center.
2. **Active & Hit (Release VFX):** At `0.45s`, a `9-stud`-tall **asymmetric glacial-turquoise crystal spire** (`MeshPart`, `Glass`/`Ice` material with snow-white frosted ridges) thrusts upward in `0.12s`, kicking out `14` sparkling ice flakes and a `5-stud` ring of cold mist. Self-cast grants a crisp upward camera-lift feel; enemy hit triggers a `0.12s` camera jolt (`0.22` amplitude).
3. **End (Decay):** The spire lingers for `4.0s` as temporary cover before fracturing into `10` melting turquoise shards that vanish over `0.35s`.

### Sound Design (SFX)
- **Cast:** Sharp crystalline tension-creak.
- **Travel / Channel:** Resonant glacier-crack thrust.
- **Hit / Block:** Crisp ice-shatter chime.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `GetPartBoundsInRadius` (`4.5 studs`) + temporary `CanCollide = true` spire `MeshPart` (`4.0s`).
- **Replication:** `RemoteEvent` spawns spire `TweenService` rise; client applies self-launch `LinearVelocity` impulse if self-cast.

---

## Related
- [[Frost]]
- [[Frost Shards]]
- [[Zephyr Ascent]]
- [[Spells Catalog.base]]
