---
type: spell
element: Folklore
role: Utility
tier: Master
mana_cost: 30
cast_time: "1.40s"
cooldown: "45.0s"
posture_damage: N/A
status: design
vfx_palette: "Pastel Spring / Firefly Gold"
tags:
  - spell
  - folklore
  - utility
  - lore
---

# Memory Blossom

> [!info] Concept
> A rare, bittersweet folklore spell that releases swirling firefly-gold motes at ancient ruins or hero memorials to reconstruct a silent, ten-second echo of past events.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Folklore]] ([[Elements Master List]])
- **Tactical Role:** Utility / Lore Reconstruction & Secret Unlocks
- **Primary Stat:** Any (unlocked via major exploration milestones)
- **Targeting Mode:** Ground AoE (`16 studs` radius around caster; **usable only out of combat**)
- **Mana Cost:** `30`
- **Startup Time:** `1.40s` (stationary)
- **Recovery Time:** `0.30s`
- **Cooldown:** `45.0s`
- **Barrier / Posture Damage:** N/A (**Zero combat damage**; disabled in active PvP)

---

## 2. Mechanics & Variants
- **Standard Cast:** Releases a gentle storm of firefly motes and pastel-spring petals across `16 studs`. When cast near ancient monuments, ruined shrines, or unmarked graves across the [[World Map & Regions|Central Lands]], it replays a `10.0s` silent golden-silhouette echo of historical scenes and unlocks rare Codex/Grimoire lore entries.
- **Alternate / Charged Cast:** None.
- **Counterplay:**
  - *Vs Melee / Mage:* Disabled in active PvP and combat; dissolves instantly if combat damage occurs.

---

## 3. Original VFX & SFX Plan (Roblox)

> [!tip] Anti-Copyright Rule
> Never copy anime spell circles, plain white/black beams, or identical hexagonal shields. Uses **swirling pastel-spring petals**, **floating threads**, and **firefly-gold silhouette echoes**.

### Visual Phases (Roblox VFX)
1. **Startup (Casting VFX):** Over `1.40s`, a `16-stud` **pastel-spring thread ring** traces softly across the ground while `2` `ParticleEmitters` lift **firefly-gold motes** and spring petals into the air and a `PointLight` (`#FEF08A`, `Range: 18`, `Brightness: 1.8`) bathes the monument in nostalgic twilight gold.
2. **Active & Hit (Release VFX):** At `1.40s`, if a `LoreEchoNode` is within `16 studs`, `20` **floating golden threads** weave together into translucent **firefly-gold silhouette figures** (`Highlight`, `FillTransparency: 0.75`) that act out a silent `10.0s` vignette surrounded by drifting petals. If no node is nearby, the petals simply swirl peacefully for `4.0s`.
3. **End (Decay):** At `10.0s`, the golden silhouettes dissolve gracefully into rising fireflies that drift skyward over `0.8s`.

### Sound Design (SFX)
- **Cast:** Nostalgic music-box / celesta melody layered with soft evening breeze.
- **Travel / Channel:** Gentle, bittersweet harmonic pad (`10.0s`).
- **Hit / Block:** Soft chime notification when a new Codex entry is recorded.

---

## 4. Implementation Notes (Luau)
- **Hitbox Type:** Server `16-stud` check for `LoreEchoNode` tags + Codex unlock persistence in `PlayerData`.
- **Replication:** `RemoteEvent` plays client-side `10.0s` silhouette `KeyframeSequence` and petal emitters.

---

## Related
- [[Folklore]]
- [[Ephemeral Garden]]
- [[Progression, Economy & Quests]]
- [[Spells Catalog.base]]
