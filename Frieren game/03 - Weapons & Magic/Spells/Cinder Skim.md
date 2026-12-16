---
type: spell
element: Ember
role: Offensive
tier: Basic
mana_cost: 16
cast_time: "0.35s"
cooldown: "2.2s"
posture_damage: Low
status: design
vfx_palette: "Magma Orange / White Core / Charcoal Ash"
tags:
  - spell
  - ember
  - offensive
---

# Cinder Skim

> [!info] Concept
> Sweeps a low, fast-rolling crescent of magma sparks across the terrain that punishes grounded approaches and flashes Frost patches into blinding steam.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Ember]] ([[Elements Master List]])
- **Tactical Role:** Offensive / Ground Skirmish
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Ground-hugging linear wave (`6 studs` wide, `36 studs` range, `110 studs/s`)
- **Mana Cost:** `16`
- **Startup Time:** `0.35s` (`80%` walk speed)
- **Recovery Time:** `0.25s`
- **Cooldown:** `2.2s`
- **Barrier / Posture Damage:** Low (applies `3.0s` light Burn; triggers *Flash Steam* on [[Frost]] patches)

---

## 2. Mechanics & Variants
- **Standard Cast:** Sends a ground-hugging ember crescent forward. Deals modest initial hit plus `3.0s` Burn. Crossing any [[Frost]] surface immediately melts it into a `2.5s` line-of-sight-blocking steam cloud.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Jump cleanly over the low crescent (`< 2.5 studs` tall) or **Parry (`F`)** the leading spark edge.
  - *Vs Mage:* Sidestep outside the `6-stud` width or block with [[Prismatic Aegis]].

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses a **double-spiral burning ring** at the hand and a **charcoal-and-magma crescent wave**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.35s`, a `2.0-stud` **magma-orange double-spiral ring** (`MeshPart` / `Beam`) spins horizontally around the caster's leading hand while `2` `ParticleEmitters` shed rising charcoal ash flakes and white-hot ember sparks. A `PointLight` (`#F97316`, `Range: 9`, `Brightness: 2.0`) warms the ground ahead.
2. **Active & Hit (Release VFX):** At `0.35s`, a `6-stud`-wide **crescent magma wave** (`MeshPart` with scrolling molten `Texture` + white-hot leading core) skims `0.4 studs` above the terrain, trailing a `0.35s` charcoal-smoke `Trail` and glowing slag droplets. On hit, it erupts into `14` upward-curving orange sparks and a `2.5-stud` scorch `Decal` (`1.5s` fade); hitting [[Frost]] spawns a billowing `8-stud` white steam cloud (`2.5s`).
3. **End (Decay):** At `36 studs`, the crescent breaks apart into `10` floating ash cinders that cool to dark gray over `0.4s`.

### Sound Design (SFX)
- **Cast:** Whooshing bellows-flare and dry crackling kindling.
- **Travel / Channel:** Low roaring brush-fire hiss along the ground.
- **Hit / Block:** Sizzling sear on hit; sharp steam-hiss if melting Frost.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Ground-clamped `GetPartBoundsInBox` (`6 x 2.5 x 3 studs`) stepped along terrain normal.
- **Replication:** `UnreliableRemoteEvent` syncs wave origin/direction; clients handle ground-hugging raycasts for smooth slope following.

---

## Related
- [[Ember]]
- [[Crucible Wave]]
- [[Frost Shards]]
- [[Spells Catalog.base]]
