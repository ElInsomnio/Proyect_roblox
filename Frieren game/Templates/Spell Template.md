---
type: spell
element: Aether
role: Offensive
tier: Basic
mana_cost: 15
cast_time: "0.35s"
cooldown: "1.8s"
posture_damage: Low
status: design
vfx_palette: "Cobalt Blue / Pale Gold"
tags:
  - spell
  - magic
---

# Original Spell Name

> [!info] Concept
> Short, copyright-safe description of what the spell does and its tactical identity in combat.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Elements Master List]]
- **Tactical Role:** Offensive / Defensive / Control / Support / Utility
- **Primary Stat:** Arcane Mastery / Faith / Mind
- **Targeting Mode:** Projectile / Cone / Ground AoE / Directional / Channeled
- **Mana Cost:** `15`
- **Startup Time:** `0.35s` (Movement allowed? Yes/No)
- **Recovery Time:** `0.25s`
- **Cooldown:** `1.8s`
- **Barrier / Posture Damage:** Low / Medium / High / Physical Mass

---

## 2. Mechanics & Variants
- **Standard Cast:**
- **Alternate / Charged Cast (if applicable):**
- **Counterplay:**
  - *Vs Melee:*
  - *Vs Mage:*

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Use our own geometric shapes, color palettes, and particle timing.

### Visual Phases (Roblox VFX)
1. **Startup:** *(Rune geometry, hand/staff emitters, point light)*
2. **Active:** *(MeshParts, Beams, Trails, distortion, projectile motion)*
3. **Hit:** *(Burst particles, directional sparks, temporary terrain decal)*
4. **End:** *(Fade-out light and smoke/crystal decay)*

### Sound Design (SFX)
- **Cast:**
- **Travel / Channel:**
- **Hit / Block:**

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** `Raycast` / `Spherecast` / `GetPartBoundsInBox`
- **Replication:** `UnreliableRemoteEvent` for client VFX + server validation in `MagicService`.

---

## Related
- [[Magic & Grimoire System]]
- [[Magic vs Melee Balance]]
- [[Spells Catalog.base]]
