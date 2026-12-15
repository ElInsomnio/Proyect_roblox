---
type: system
category: balance
status: complete
priority: critical
tags:
  - balance
  - magic
  - melee
  - pvp
  - pve
---

# Magic vs. Melee Balance

> [!tip] Core Design Principle
> Neither mages nor melee warriors should dominate unfairly. Each archetype excels under clear tactical conditions and has **skill-based counterplay** against the other.

---

## 1. Classic RPG Traps We Prevent
1. **Unfair Mage Dominance:** Mages backpedal endlessly, spam massive auto-aim AoE spells, and melt warriors before they can close distance.
2. **Unfair Melee Dominance:** Warriors stack 3 instant gap-closers, stunlock mages forever, and erase them before a single spell finishes casting.

---

## 2. The Golden Rule: Arcane Barriers vs. Physical Mass

- **Arcane Defensive Magic ([[Prismatic Aegis]]):**
  - Blocks **85–100%** of damage from energy spells (like [[Aether Lance]]) at moderate mana cost.
  - **Critical Weakness:** **Physical attacks** (axes, greatswords, spears, swords, and **[[Basalt]]** earth spells) deal **`2.5x` structural/posture damage** to arcane barriers and heavily drain the mage's mana on block.
  - *Result:* A mage cannot camp behind a magic barrier against a charging warrior—they must reposition, parry with their staff, or use spacing spells.

---

## 3. How Melee Competes at Range (Anti-Kiting)

1. **Projectile Parry (*Spell Deflection*):**
   - Fast linear bolts like [[Aether Lance]] (Burst Mode) and [[Frost Shards]] can be **deflected with a timed Parry (`F`)** using a melee weapon, nullifying damage and trimming dash cooldown.
   - Heavy AoE spells ([[Stormburst]], [[Crucible Wave]]) cannot be parried, but feature `0.95s–1.10s` telegraphs for dashing out or interrupting.
2. **Backpedal Speed Penalty:**
   - Moving backward or strafing while charging a spell reduces movement speed by `18%` compared to forward sprinting, preventing infinite backwards kiting.
3. **Balanced Gap Closers:**
   - Each melee weapon family includes **1 mobility/advance Weapon Art** on an `8–12s` cooldown—no free multi-teleport spamming.
4. **Mid-Range Martial Pressure:**
   - Polearms and agile sword arts (e.g., vacuum air slashes) provide short-to-mid-range disruption to punish careless stationary casting.

---

## 4. How Mages Survive Close Quarters (Anti-Stunlock)

1. **Fast vs. Heavy Spell Tiers:**
   - Mages carry **Fast Spells** (`0.30s–0.45s` cast, e.g., [[Aether Lance]] burst, [[Frost Shards]]) viable in close duels.
   - **Heavy Spells** (`0.95s–1.20s` cast) are reserved for punishing mistakes, zoning, or team setups.
2. **Mobile Casting:**
   - Basic spells allow walking or slow strafing during startup instead of locking the caster's feet to the floor.
3. **Terrain & Zoning Tools:**
   - Raising stone cover with [[Basalt Ram]] or laying ice slows with [[Frost Shards]] forces warriors to take smart angles instead of running in straight lines.
4. **Staff Melee & Parry:**
   - Magic staves include a 3-hit pushback combo and standard physical parry capability when mana runs low.

---

## 5. Tactical Matchup Matrix

| Situation | Advantaged Side | How the Opponent Turns the Tables |
| :--- | :--- | :--- |
| **Long range, open sightline** | Mage | Warrior uses terrain cover, [[Stillness Veil]] to flank, or parries light bolts. |
| **Close range melee pressure** | Warrior / Assassin | Mage uses [[Frost Shards]] / pushback, feints a barrier, dodges M2, and punishes with burst bolts. |
| **Mage holds Arcane Barrier** | Neutral / Pressured | Warrior lands M2 or heavy Weapon Art (shatters barrier + drains mage's mana). |
| **Party Combat (2v2 / Bosses)** | Mixed Synergy | Vanguard holds aggro and breaks posture while Caster lands high-impact AoE safely. |

---

## Related
- [[Fluid Combat System]]
- [[Mana, Suppression & Defensive Magic]]
- [[Melee Weapons & Styles]]
- [[Elements Master List]]
