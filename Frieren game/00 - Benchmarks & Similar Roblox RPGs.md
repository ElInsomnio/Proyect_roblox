---
type: research
category: core
status: complete
priority: high
tags:
  - benchmarks
  - design
  - roblox
---

# Benchmarks & Similar Roblox RPGs

Before building in Studio, we analyzed top Roblox action RPGs to adopt their best mechanics and avoid their biggest traps.

---

## 1. Key Benchmarks

| Roblox Game | What It Does Best | What We Adopt | What We Avoid |
| :--- | :--- | :--- | :--- |
| **Deepwoken** | Technical combat driven by *Parry*, *Posture*, feints, and fluid movement. | Timed *Parry* + Posture bar + *Feints* so fights are never mindless M1 spam. | Harsh *permadeath* wipe loops; our tone is adventurous, not punishingly stressful. |
| **Arcane Odyssey** | Deep magic identity, spell customization feel, exploration, and world quests. | Distinct element feel, environmental interactions, and exploration-driven progression. | Screen-cluttering VFX spam in PvP and slow filler travel stretches. |
| **Pilgrammed** | Creative builds, unique weapon movesets, telegraphed bosses, and charm. | Readable boss telegraphs, Mimic chests, and mix-and-match build freedom. | Overly chaotic/minimalist visuals that clash with an atmospheric fantasy world. |
| **Rune Slayer** | Classic fantasy atmosphere, zone exploration, guilds, and frontline/backline teamwork. | Party expedition feel, useful inns/camps, and melee/mage synergy. | Heavy RNG drop walls and static mob farming. |
| **Type Soul / Arena Fighters** | Snappy transitions between ground combos, aerials, dashes, and skills with *hitstop*. | Animation fluidity, *dash-cancel*, and responsive *input buffering*. | Infinite `100-0` stunlock combos that remove player agency. |

---

## 2. Common Roblox RPG Mistakes We Will Avoid

1. **The "Bandit Beater" Trap:** Standing in one clearing killing 500 identical enemies to reach level 2000. Instead, we use a compact level cap (`1–50`) paired with [[Progression, Economy & Quests|Rank Exams, grimoires, and meaningful quests]].
2. **Untouchable Mages vs. Stunlock Warriors:** Solved systematically in [[Magic vs Melee Balance]].
3. **Floaty, Weightless Combat:** Solved with short `35–65 ms` *hitstop*, directional knockback, crisp VFX, and clear audio cues.
4. **Pay-to-Win Race Rerolls:** All [[Playable Races]] are balanced and earnable through gameplay—never locked behind `0.5%` Robux gacha spins.

---

## Related
- [[00 - Project Index (GDD)]]
- [[Fluid Combat System]]
