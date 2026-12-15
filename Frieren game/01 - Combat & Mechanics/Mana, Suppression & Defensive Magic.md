---
type: system
category: magic
status: complete
priority: high
tags:
  - mana
  - suppression
  - defense
  - stealth
---

# Mana, Suppression & Defensive Magic

These three interconnected mechanics give spellcasting a deeply tactical identity rather than simple cooldown clicking.

---

## 1. Mana Pool & Flow

- **Max Mana:** Scales with the **Mind** attribute and [[Playable Races|Race]].
- **Natural Regeneration:** Slow in active combat (`~2.5%/s`), fast out of combat or while resting at inns/camps/[[Ephemeral Garden]] (`~8%/s`).
- **Mana Burnout:** Dropping to `0` mana triggers **Arcane Exhaustion** for `4s`, locking spellcasting and magic barriers until mana recovers above `15%`. This punishes reckless spamming.

---

## 2. Mana Suppression ([[Stillness Veil]])

Trained mages and hunters gauge threats by sensing the density of surrounding mana.

- **Passive Detection:** Trained characters perceive subtle directional pulses of nearby non-suppressed mana on a soft compass/environmental indicator.
- **Activating Suppression (`G`):**
  - Shrinks your detection radius by `70–90%` (scaling with Mind/Mastery).
  - Displays a **fake low mana signature** to onlookers, letting veterans ambush overconfident foes.
  - **Balance Cost:** Reduces passive mana regeneration by `-30%` while active; casting heavy spells breaks concealment for `3s`.
- **Trained Perception Counter:** High-rank mages, Elves, and hunting Fiends have a better chance to spot subtle mana fluctuations at very close range (`< 25 studs`).

---

## 3. Faceted Defensive Magic ([[Prismatic Aegis]])

### Two Deployment Modes
1. **Directional Barrier (Standard Cost):**
   - Projects curved interlocking prism plates covering a `~110°` arc toward your camera aim.
   - Keeps visibility clear and lets agile opponents flank around your sides if you don't track them.
2. **Full Dome (`Shift + Block` — Emergency):**
   - Wraps `360°` around the caster against ambushes or multi-angle attacks.
   - **Costs `3x` mana per second**, making prolonged turtling unsustainable.

### Collapse Rule
If a heavy weapon strike or [[Basalt Ram]] breaks the barrier or empties your mana, the plates shatter with a `0.8s` vulnerability window.

---

## Related
- [[Magic vs Melee Balance]]
- [[Magic & Grimoire System]]
- [[Builds & Attributes System]]
