---
type: plan
category: roadmap
status: active
priority: critical
tags:
  - roadmap
  - milestones
  - roblox
---

# Development Roadmap (Step by Step)

> [!warning] Golden Rule to Avoid Burnout
> **Never start by building a giant empty world or 50 spells.** Build a clean **Combat Test Place** first where 1 melee weapon vs. 1 spell feels incredible to play. Everything else builds on top of that foundation.

---

## Phase 1: Core Combat Sandbox
**Goal:** Make movement, swordplay, parrying, and [[Aether Lance]] feel tight and fun on their own.
- [ ] Set up clean Roblox Studio architecture ([[Roblox Technical Architecture]]).
- [ ] Implement Player Finite State Machine (FSM) + `120 ms` Input Buffering.
- [ ] Implement core movement: Sprint + directional Dash with *i-frames* and *dash-cancel*.
- [ ] Build 1 melee weapon (**Longsword**): 4-hit M1 combo, M2 heavy, hitstop, `GetPartBoundsInBox` hitboxes.
- [ ] Build **Block, Timed Parry (`F`), and Posture Bar** with Guard Break & Riposte.
- [ ] Build **[[Aether Lance]]** (Raycast bolt + original VFX) and **[[Prismatic Aegis]]** (faceted shield).
- [ ] **Balance Playtest #1:** Run 1v1 duels (Longsword vs. Aether Lance) and tune frame data until both feel fair and rewarding.

---

## Phase 2: Mana Systems, Suppression & Builds
**Goal:** Establish the unique tactical identity of the RPG.
- [ ] Implement **Mana Suppression** ([[Stillness Veil]]) and soft mana radar detection.
- [ ] Add heavy melee counter-weapon (**Greataxe**) with `2.5x` barrier shatter.
- [ ] Add core elemental spells: [[Basalt Ram]], [[Frost Shards]], and [[Stormburst]].
- [ ] Build the **6 Attributes** system and soft caps ([[Builds & Attributes System]]).
- [ ] Implement initial **[[Playable Races]]** (Human, Elf, Dwarf; Fiend saved for Phase 5).
- [ ] Integrate **ProfileStore** data saving.

---

## Phase 3: Initial Playable Areas 1–3 (Vertical Slice)
**Goal:** A compact, polished slice of the world playable start-to-finish.
- [ ] Build **[[Area 1 - Meadowvale Haven]]**, **[[Area 2 - Whispering Birchwood]]**, and **[[Area 3 - Mossbound Sunken Ruins]]**.
- [ ] Enemy AI: Briar Boar, Shadow-Mane Wolf, Rogue Hedge-Mage, Ruin Stone Sentinel, **Mimic Chest**, and **Vault Overseer Construct** mini-boss.
- [ ] First 5 Quests: 2 story quests + 3 village errands unlocking **[[Ephemeral Garden]]** and early Folklore.
- [ ] Clean UI: Combat HUD, Grimoire spellbook, attribute panel, NPC dialogue.

---

## Phase 4: Arsenal Expansion & Areas 4–5
**Goal:** Build variety, verticality, and the first major boss climax.
- [ ] Expand weapon families and spells (including [[Radiance]], [[Ember]], [[Storm]]).
- [ ] Build **[[Area 4 - Amberleaf Gorge & Watchtower]]** and **[[Area 5 - Seal of the Forgotten Sage]]**.
- [ ] Implement **3rd-Class & 2nd-Class Rank Trials** + Blacksmith upgrades.
- [ ] Major Area 5 Boss: **Vaelen, the Sealed Sage** (tests [[Prismatic Aegis]] and Spell Parries).
- [ ] Closed Alpha playtest with players to gather PvE/PvP balance metrics.

---

## Phase 5: Future Regions Beyond Area 5 & Public Beta
**Goal:** Expand northward past the 5 initial areas and launch Public Beta.
- [ ] Design & build mid/late-game Northern regions beyond [[Area 5 - Seal of the Forgotten Sage]].
- [ ] Add **1st-Class Rank Trials** and endgame dungeons.
- [ ] Unlock **Fiend** race with full faction rules and [[Umbra]] spells.
- [ ] Final polish: VFX optimization, spatial SFX/music, anti-exploit hardening, **Public Beta**.

---

## Immediate Next Step
Pick your rig standard (custom **R6** vs. tuned **R15**), finalize Phase 1 numbers, and spin up the **Combat Sandbox** in Roblox Studio.

---

## Related
- [[Roblox Technical Architecture]]
- [[00 - Project Index (GDD)]]
- [[Design Dashboard.base]]
