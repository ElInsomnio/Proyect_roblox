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

## Phase 3: First Playable Region (Vertical Slice)
**Goal:** A compact, polished slice of the world playable start-to-finish.
- [ ] Build **Region 1: Central Lands** (Starter Village, Mossbound Ruins, campfires).
- [ ] Enemy AI: Shadow Wolf, Ruin Golem, and **Mimic Chest** event.
- [ ] First Major Boss: **Qual, the Sealed Sage** (teaches barrier & parry fundamentals).
- [ ] First 5 Quests: 2 story quests + 3 village errands unlocking **[[Ephemeral Garden]]** and early Folklore.
- [ ] Clean UI: Combat HUD, Grimoire spellbook, attribute panel, NPC dialogue.

---

## Phase 4: Arsenal Expansion & Granat Frontier
**Goal:** Build variety and co-op depth.
- [ ] Complete all 6 weapon families (Spear, Twin Daggers, Greatsword, Staff) + Mana Imbuements.
- [ ] Add **[[Radiance]]** ([[Dawn Relief]]) and **[[Ember]]** ([[Crucible Wave]]).
- [ ] Build **Granat Frontier** + **3rd-Class Rank Trial** + Blacksmith upgrades.
- [ ] Region Boss: **Aura, the Scale Sovereign** (with sub-bosses).
- [ ] Closed Alpha playtest with players to gather PvE/PvP balance metrics.

---

## Phase 5: Frostpeaks, Ausserst & Endgame Beta
**Goal:** Full content loop and Public Beta launch.
- [ ] Build **Frostpeaks** (cold survival mechanics + Solar Dragon boss).
- [ ] Build **Ausserst** and the **1st-Class Rank Dungeon** (*The Mirror Warden*).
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
