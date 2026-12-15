---
type: spell
element: Aether
role: Utility
tier: Basic
mana_cost: "0 (-30% regen)"
cast_time: "0.40s"
cooldown: "3.0s"
posture_damage: N/A
status: design
vfx_palette: "Pearl Gray / Faint Sky"
tags:
  - spell
  - aether
  - suppression
  - stealth
---

# Stillness Veil

> [!info] Concept
> A foundational aura-control discipline that folds the user's outward mana signature inward. Conceals your true strength from mana radar and enables surprise ambushes.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Aether]] ([[Mana, Suppression & Defensive Magic]])
- **Tactical Role:** Stealth / Deception / Exploration
- **Primary Stat:** Mind
- **Targeting Mode:** Self Toggle (`G` or Utility Slot)
- **Mana Cost:** `0` direct drain; applies **`-30%` passive mana regeneration** while active.
- **Startup Time:** `0.40s`
- **Cooldown:** `3.0s` upon deactivation or break.

---

## 2. Mechanics & Variants
- **Signature Concealment:** Shrinks mana radar detection radius by `70–90%` depending on Mind/Mastery and [[Playable Races|Race]]. To scanners, your mana reads like a harmless apprentice.
- **Veil Break:** Casting a high-cost offensive spell or taking heavy damage breaks concealment for `3.0s`. High mastery keeps your opening [[Aether Lance]] burst hidden until hit.
- **Counterplay:** Stillness Veil hides magical presence, **not physical visibility**—players can still spot you visually, and trained Elves/masters detect faint fluctuations within `25 studs`.

---

## 3. Original VFX & SFX Plan (Roblox)

### Visual Phases (Roblox VFX)
1. **Startup:** Ambient mana motes around the body fold inward as thin pearl-gray threads over `0.4s`.
2. **Active:** Normal passive mana aura vanishes; only the caster and party see a subtle faint outline along the fingertips/staff.
3. **Break:** A brief translucent air ripple expands outward as full aura returns.

### Sound Design (SFX)
- **Activate:** Soft inward breath hush + brief `0.3s` ambient audio dip.
- **Break:** Crisp, muted air snap.

---

## 4. Implementation Notes (Luau)
- **Security:** Server replicates `ApparentMana` (capped low while `IsSuppressed == true`) to enemy clients—never send true mana values to non-allies while suppressed to prevent ESP exploits.

---

## Related
- [[Mana, Suppression & Defensive Magic]]
- [[Playable Races]]
- [[Spells Catalog.base]]
