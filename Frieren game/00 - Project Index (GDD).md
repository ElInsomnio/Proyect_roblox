---
type: index
category: core
status: active
priority: high
tags:
  - gdd
  - roblox
  - rpg
  - fantasy
---

# Journey Beyond the End RPG — Master Game Design Document (GDD)

> [!info] Project Vision
> A **semi-open Action RPG in Roblox** inspired by the contemplative fantasy journey and tactical magic logic of *Frieren*. It combines atmospheric exploration, memorable story quests (zero repetitive "bandit-beater" grinding), rank certifications, and a **skill-based fluid combat system** where **magic and melee weapons** are equally viable and deeply balanced.

---

## Core Design Pillars (Why It Won't Feel Generic)

1. **Zero "Bandit Beater" Grinding:** Players don't level up by killing 500 identical mobs in one corner. Progression comes from exploration, deciphering ancient grimoires, fulfilling village errands, defeating mechanic-driven bosses, and passing Guild Rank Exams.
2. **Fluid Skill-Based Combat:** M1/M2 combos, precise **Parry** timing, **Posture/Guard Break**, directional **Dash** with *i-frames*, **Feints**, *dash-cancels*, and *input buffering*.
3. **True Magic vs. Melee Balance:** Arcane barriers block energy spells efficiently but take heavy structural damage (`2.5x`) from physical weapons and earth mass; meanwhile, melee warriors can deflect light arcane bolts with a timed parry, and mages have spacing tools, movement while casting, and aura stealth.
4. **Signature Fantasy Identity:**
   - **Mana Suppression & Detection** (magical stealth, hiding your true power level, ambushes).
   - **Original Elements & VFX Identity** (10 distinct schools with copyright-safe visual geometry).
   - **Folklore / Minor Craft Magic** (rare everyday spells with creative exploration & camp benefits).

---

## Vault Map of Contents

### 00 · Overview & Benchmarks
- [[00 - Benchmarks & Similar Roblox RPGs]] — Analysis of *Deepwoken*, *Arcane Odyssey*, *Pilgrammed*, *Rune Slayer*, and *Type Soul* (what to adopt vs. avoid).

### 01 · Combat & Core Mechanics
- [[Fluid Combat System]] — Controls, combos, parry, posture, feints, hitstop, and combat feel.
- [[Magic vs Melee Balance]] — Counterplay rules, barrier vs. physical mass, anti-stunlock, and anti-kiting.
- [[Mana, Suppression & Defensive Magic]] — Mana pools, burnout, aura concealment, mana radar, and faceted barriers.

### 02 · Races, Attributes & Builds
- [[Playable Races]] — Human, Elf, Dwarf, and Fiend (balanced passives, flaws, and world rules).
- [[Builds & Attributes System]] — Free-form attributes with soft caps and 6 viable archetype builds.

### 03 · Weapons, Elements & Spells
- [[Melee Weapons & Styles]] — 11 melee weapon classes (Light Swords, Greatswords, Shields, Spears, War Scythes, Chain Gauntlets, Mauls, Relic Blades, etc.) + [[Melee Weapons Catalog.base]].
- [[Magic & Grimoire System]] — Grimoire learning, spell slots, and 8 varieties of Staves, Rods & Grimoire Foci + [[Magic Weapons Catalog.base]].
- [[Elements Master List]] — 10-element roster, reactions, and original Roblox VFX palettes.
- [[Spells Catalog.base]] — Filterable table of the 10 core spells ([[Aether Lance]], [[Prismatic Aegis]], [[Stillness Veil]], [[Stormburst]], [[Crucible Wave]], [[Basalt Ram]], [[Frost Shards]], [[Zephyr Ascent]], [[Dawn Relief]], [[Ephemeral Garden]]).

### 04 · World, Enemies & Progression
- [[World Map & Regions]] — Progression from the Central Lands northward toward the Northern Plateau and Journey's End.
- [[Enemies, Bosses & Dungeons]] — Mechanic-driven bosses, Mimic chests, and solo/party scaling.
- [[Progression, Economy & Quests]] — Compact leveling (1–50), Class Rank Exams, and healthy gold sinks.

### 05 · Roblox Studio Implementation
- [[Roblox Technical Architecture]] — Luau client-server layout, `GetPartBoundsInBox`/Raycast hitboxes, FSM, and ProfileStore.
- [[Development Roadmap (Step by Step)]] — Phased milestones starting from a clean Combat Test Place.

---

## Quick Views
- [[Design Dashboard.base]] — Track all GDD documents by category, priority, and status.
- [[Elements Catalog.base]] — Browse all 10 elements and their VFX geometry.
- [[Spells Catalog.base]] — Browse all designed spells and prototype readiness.
- [[Magic Weapons Catalog.base]] — Filter Staves, Rods, Croziers & Grimoire Foci by rarity and affinity.
- [[Melee Weapons Catalog.base]] — Filter all Melee Weapon families by scaling, speed, and barrier shatter.
