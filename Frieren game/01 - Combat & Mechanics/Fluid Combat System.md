---
type: system
category: combat
status: complete
priority: critical
tags:
  - combat
  - mechanics
  - parry
  - posture
---

# Fluid Combat System

> [!important] Game Feel Goal
> Combat must feel **snappy, responsive, and deliberate**. Every swing and spell has clear *startup*, *active*, and *recovery* windows so players can read opponents and react cleanly.

---

## 1. Combat Resources

Every player and advanced enemy manages **4 core bars**:

1. **Health (HP):** Reaching `0` knocks out or defeats the character (PvE respawns at the last visited inn/camp; duels end in non-lethal defeat).
2. **Posture (Guard):** Builds up when blocking attacks or taking heavy impacts. Reaching `100%` triggers a **Guard Break**, stunning the target for `1.4s` and opening a critical **Riposte** window.
3. **Stamina:** Spent on sprinting, directional dashing, combat jumping, and chained heavy attacks. Regenerates quickly when not blocking or sprinting.
4. **Mana:** Spent on spells, sustaining [[Mana, Suppression & Defensive Magic|Prismatic Aegis]], and weapon mana imbues.

---

## 2. Controls & Core Actions

| Action | Default Input | Mechanics & Details |
| :--- | :--- | :--- |
| **Light Attack (M1)** | `Left Click` | 4-hit combo (5-hit on agile weapons). The final hit applies knockback (*flourish*) to prevent infinite chains. |
| **Heavy / Guard-Break (M2)** | `Right Click` | High **Posture** damage; breaks standard blocks. Features a clear glow + audio startup cue so rivals can dodge or parry. |
| **Block / Parry** | `F` (Tap or Hold) | **Tap** right before impact (`~220 ms` window): executes a **Parry**. **Hold**: standard weapon guard (absorbs HP damage at the cost of Posture). |
| **Magic Barrier** | `F` + Mana (Mage/Hybrid) | Deploys faceted arcane plates ([[Prismatic Aegis]]). Blocks energy spells cleanly but drains extra mana if held. |
| **Dodge / Dash** | `Q` + Direction | Fast directional burst with `~180 ms` of *i-frames*. Can cancel M1 recovery (*dash-cancel*) at extra stamina cost. |
| **Feint** | `Right Click` -> quick `F` or `Q` | Cancels the startup of an M2 or heavy spell to bait out an enemy's parry. Short `2.5s` cooldown prevents spam. |
| **Skills & Spells** | `1 - 6` or `Z, X, C, V` | Equippable loadout mixing *Weapon Arts* and grimoire spells. |
| **Mana Suppression** | `G` (Toggle) | Compresses your magical aura ([[Stillness Veil]]). |
| **Soft Lock-On** | `Tab` / `Middle Click` | Optional soft camera assist that keeps targets framed without restricting free projectile aim. |

---

## 3. Fluidity & Anti-Frustration Rules

### A. Input Buffering
Pressing `Dash` or the next `M1` up to `120 ms` before the current animation ends queues the action for the very first available frame—eliminating unresponsive input drops.

### B. Controlled Aerial Combat
- Upward launchers (`Space + M2` or specific Weapon Arts) lift light enemies briefly.
- Players can chain 2–3 mid-air hits into a downward *Air Slam*, after which the target gains brief wake-up protection.

### C. Stunlock Protection (*Diminishing Returns* & *Burst Escape*)
- **Diminishing Returns:** If a player accumulates over `3.0s` of stagger/stun within `8s`, the next hit automatically knocks them away with brief `0.6s` recovery *hyper-armor*.
- **Emergency Escape (*Vent*):** Every `35s`, a trapped player can spend `50%` Stamina to emit a zero-damage shockwave that resets neutral spacing.

### D. Audiovisual Feedback (*Juice*)
- **Hitstop:** `35 ms` micro-pause on M1 hits and `65 ms` on M2/Parry impacts to give attacks real weight.
- **Clear Cues:**
  - Blue-gold flash + crisp metallic ring = **Parry Success**.
  - Crimson flash + shattering crystal sound = **Guard / Barrier Break**.
  - Subtle weapon/staff shimmer = **Heavy or Spell Startup**.

---

## 4. Parry Rewards
Timing a clean **Parry** against a melee swing or deflectable projectile grants:
1. `0` HP damage and `0` Posture loss.
2. Damages the **attacker's Posture**.
3. Restores `10%` Stamina and `5%` Mana.
4. Opens a `0.45s` fast counter-window (*Counter Slash* or *Quick Cast*).

---

## Related
- [[Magic vs Melee Balance]]
- [[Mana, Suppression & Defensive Magic]]
- [[Roblox Technical Architecture]]
