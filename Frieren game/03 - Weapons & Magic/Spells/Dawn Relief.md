---
type: spell
element: Radiance
role: Support / Healing
tier: Basic
mana_cost: 30
cast_time: "0.85s"
cooldown: "12.0s"
posture_damage: N/A
status: design
vfx_palette: "Warm Ivory / Soft Gold"
tags:
  - spell
  - radiance
  - support
  - healing
---

# Dawn Relief

> [!info] Concept
> A sacred scripture prayer that bathes nearby allies in warm light, restoring HP over time and cleansing burns, frostbite, poisons, and minor hexes.

---

## 1. Technical Sheet (Balance)
- **Element / School:** [[Radiance]] ([[Elements Master List]])
- **Tactical Role:** Squad Healing / Status Cleanse
- **Primary Stat:** **Faith** *(Restricted for the Fiend playable race)*
- **Targeting Mode:** Self-centered AoE (`16 studs` radius)
- **Mana Cost:** `30`
- **Startup Time:** `0.85s` (`50%` walk speed during prayer)
- **Recovery Time:** `0.35s`
- **Cooldown:** `12.0s`

---

## 2. Mechanics & Variants
- **Heal Over Time (Anti-Stall):** Restores a modest upfront pulse followed by steady regeneration over `4.0s`, preventing instant full-bar PvP resets.
- **Purification:** Immediately clears *Burn* ([[Crucible Wave]]), *Frost* ([[Frost Shards]]), monster venoms, and minor Umbra bleeds.
- **Counterplay:** The `0.85s` glowing halo startup can be interrupted by heavy melee strikes or posture breaks.

---

## 3. Original VFX & SFX Plan (Roblox)

### Visual Phases (Roblox VFX)
1. **Startup:** A slender warm-ivory solar halo forms above the staff/caster while soft gold light glows faintly underfoot.
2. **Active:** A low, gentle light pulse expands outward (`Transparency 0.45`, never blinding) as luminous petals drift upward around healed allies.
3. **End:** Subtle golden shimmer remains on affected allies during the `4.0s` HoT window.

### Sound Design (SFX)
- **Cast:** Soft harp arpeggio shimmer.
- **Release:** Warm, gentle bell chime.

---

## 4. Implementation Notes (Luau)
- **Validation:** Server checks `Race ~= "Fiend"` and scales HoT potency by `Faith` only for party members / non-hostile players inside `16 studs`.

---

## Related
- [[Radiance]]
- [[Playable Races]]
- [[Builds & Attributes System]]
- [[Spells Catalog.base]]
