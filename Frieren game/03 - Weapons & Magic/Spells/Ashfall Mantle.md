---
type: spell
element: Ember
role: Defensive
tier: Advanced
mana_cost: 40
cast_time: "0.40s"
cooldown: "15.0s"
posture_damage: Medium
status: design
vfx_palette: "Magma Orange / White Core / Charcoal Ash"
tags:
  - spell
  - ember
  - defensive
---

# Ashfall Mantle

> [!info] Concept
> Shrouds the caster in a swirling cloak of charcoal ash and orbiting ember rings that dulls incoming Frost/melee chip and punishes close-range attackers with a searing counter-burst.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Ember]] ([[Elements Master List]])
- **Tactical Role:** Defensive / Anti-Frost & Melee Retaliation
- **Primary Stat:** Arcane Mastery
- **Targeting Mode:** Self-buff (`6.0s` duration, `9-stud` retaliation burst)
- **Mana Cost:** `40`
- **Startup Time:** `0.40s` (`85%` walk speed)
- **Recovery Time:** `0.20s`
- **Cooldown:** `15.0s`
- **Barrier / Posture Damage:** Medium on retaliation burst

---

## 2. Mechanics & Variants
- **Standard Cast:** Grants `35%` damage reduction against [[Frost]] and physical melee chip for `6.0s` and cleanses active Chilled slow stacks. The first time an enemy strikes the caster in melee (or breaks posture), the mantle erupts in a `9-stud` radial spark burst and ends early.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee:* Bait or trigger the retaliation burst with a long-reach spear poke, or back-dash (`Q`) right after landing a hit.
  - *Vs Mage:* Use [[Storm]] or [[Aether]] ranged pressure—the mantle offers zero reduction against non-Frost magic.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **tilted burning rings** and a **swirling charcoal-ash cloak**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `0.40s`, `2` tilted **burning magma rings** (`3.5 studs` wide) snap around the caster's torso, drawing up a swirl of dark charcoal ash from the ground while a `PointLight` (`#FB923C`, `Range: 10`, `Brightness: 2.0`) glows warmly from the chest.
2. **Active & Hit (Release VFX):** For `6.0s`, the tilted rings orbit lazily around the caster's shoulders while a `ParticleEmitter` sheds drifting **charcoal ash flakes** and tiny white-core sparks (`30%` max screen footprint, never blinding). When triggered by a melee hit, the rings violently expand to `9 studs` in `0.15s`, unleashing `24` radial magma-orange sparks, a brief white-hot shockwave sphere (`Transparency: 0.65`), and a `0.14s` camera shake (`0.3` amplitude) on nearby foes.
3. **End (Decay):** If unused at `6.0s`, the rings cool to dark slate-gray and crumble into falling ash over `0.3s`.

### Sound Design (SFX)
- **Cast:** Deep intake of air followed by a crisp forge ignition.
- **Travel / Channel:** Soft, muffled ember crackle and wind-flutter.
- **Hit / Block:** Explosive cinder-pop when retaliation triggers.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server damage-hook listener on caster's `Humanoid` / `CombatState` + `GetPartBoundsInRadius` (`9 studs`) on trigger.
- **Replication:** `RemoteEvent` toggles mantle VFX attribute on character; retaliation burst fires via `UnreliableRemoteEvent`.

---

## Related
- [[Ember]]
- [[Crucible Wave]]
- [[Permafrost Ring]]
- [[Spells Catalog.base]]
