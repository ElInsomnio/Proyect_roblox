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
- [[CHANGELOG]] — Full chronological log of GitHub syncs, new weapons, spells, and 3D prototype additions.

### 01 · Combat & Core Mechanics
- [[Fluid Combat System]] — Controls, combos, parry, posture, feints, hitstop, and combat feel.
- [[Magic vs Melee Balance]] — Counterplay rules, barrier vs. physical mass, anti-stunlock, and anti-kiting.
- [[Mana, Suppression & Defensive Magic]] — Mana pools, burnout, aura concealment, mana radar, and faceted barriers.

### 02 · Races, Attributes & Builds
- [[Playable Races]] — Human, Elf, Dwarf, and Fiend (balanced passives, flaws, and world rules).
- [[Builds & Attributes System]] — Free-form attributes with soft caps and 6 viable archetype builds.

### 03 · Weapons, Elements & Spells
- [[Melee Weapons & Styles]] — 25 melee weapon classes (Swords, Greatswords, Shields, Spears, Scythes, Whips, Gauntlets, Mauls, Relic Blades, etc.) + [[Melee Weapons Catalog.base]].
- [[Magic & Grimoire System]] — Grimoire learning, spell slots, and 25 varieties of Staves, Wands, Croziers, Grimoires & Orb Foci + [[Magic Weapons Catalog.base]].
- [[Elements Master List]] — 10-element roster, reactions, and original Roblox VFX palettes.
- [[Spells Catalog.base]] — Filterable table of all 50 designed spells across all 10 elemental schools.

### 04 · World, Enemies & Progression
- [[World Map & Regions]] — Overview of the **5 Initial Areas** (Levels `1–18`) + [[Areas Catalog.base]]: [[Area 1 - Meadowvale Haven]], [[Area 2 - Whispering Birchwood]], [[Area 3 - Mossbound Sunken Ruins]], [[Area 4 - Amberleaf Gorge & Watchtower]], and [[Area 5 - Seal of the Forgotten Sage]].
- [[Enemies, Bosses & Dungeons]] — Detailed enemy rosters, Mimic chests, *Vault Overseer Construct*, and *Vaelen, the Sealed Sage*.
- [[Progression, Economy & Quests]] — Compact leveling (1–50), Class Rank certifications, and healthy gold sinks.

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
- [[Areas Catalog.base]] — Browse the 5 Initial Areas by level range, biome, and key threat.
