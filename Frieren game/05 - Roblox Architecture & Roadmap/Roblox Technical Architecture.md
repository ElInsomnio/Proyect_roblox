---
type: technical
category: roblox
status: complete
priority: high
tags:
  - roblox
  - luau
  - architecture
  - netcode
---

# Roblox Technical Architecture (Luau)

To achieve **responsive, low-latency, exploit-resistant combat**, never place critical combat logic inside client scripts or loose `Tool` scripts.

---

## 1. Roblox Studio Hierarchy

```text
ReplicatedStorage/
  ├── Modules/
  │   ├── Data/ (WeaponData, SpellData, ElementData, RaceData, EnemyData)
  │   ├── Combat/ (FrameData, PostureMath, ScalingRules)
  │   └── SharedUtils/ (Signal, Janitor/Maid, AnimHelper)
  ├── Remotes/ (RemoteEvents & UnreliableRemoteEvents for VFX)
  └── Assets/ (VFX Templates, MeshParts, Weapons, SFX)

ServerScriptService/
  ├── Services/
  │   ├── DataService.server.luau (ProfileStore with SessionLock)
  │   ├── CombatService.luau (Hit validation, Parry, Posture, Cooldowns)
  │   ├── MagicService.luau (Mana drain, Suppression, Barriers, Projectiles)
  │   ├── ProgressionService.luau (Attributes, Grimoires, Ranks, Quests)
  │   └── EnemyAIService.luau (NPC & Boss State Machines)
  └── Bootstrap.server.luau

StarterPlayer/StarterPlayerScripts/
  ├── Controllers/
  │   ├── InputController.client.luau (Input buffer for M1/M2/F/Q/Spells)
  │   ├── StateController.client.luau (Client-side FSM)
  │   ├── VFXController.client.luau (Local VFX, hitstop, decals)
  │   ├── CameraController.client.luau (Soft lock-on, shake, subtle FOV)
  │   └── UIController.client.luau (HUD bars, Grimoire book, Map)
```

---

## 2. Performance & Game Feel Essentials

### A. Hybrid Client–Server Model (Prediction + Validation)
- **Client:** Plays animations, startup runes, and sounds *instantly* on button press (zero input lag) and fires a timestamped request.
- **Server (Authoritative):** Validates:
  1. Valid FSM state (not stunned/exhausted/on cooldown) and sufficient Mana/Stamina.
  2. Distance and facing angle (`Magnitude` + `DotProduct` check with `~180 ms` ping tolerance).
  3. Computes final HP, Posture, or Barrier drain, then broadcasts visual hits via `UnreliableRemoteEvent` to nearby clients.

### B. Modern Hitboxes (Never Use `.Touched`)
- **Melee:** **`Workspace:GetPartBoundsInBox()`** or **`Workspace:Shapecast()`** during active animation frames using `OverlapParams` to ignore terrain/allies.
- **Ranged Spells:** **Stepped `Raycast` / `Spherecast`** on `RunService.Heartbeat` in server simulation, paired with smooth client-side visual projectiles.

### C. Finite State Machine (FSM)
Strict character states prevent classic Roblox bugs (attacking while stunned or double-casting):
`Idle` | `Moving` | `Attacking` | `Casting` | `Blocking` | `Parrying` | `Dashing` | `Staggered` | `Dead`

### D. Safe Persistence
- Use **ProfileStore** (modern successor to *ProfileService*) with session locking to prevent item duping and data loss.

---

## 3. Visual & Avatar Direction
- **Lighting:** `Lighting.Technology = Future`, subtle `Atmosphere` depth for meadows/snowpeaks, and restrained `Bloom` so spells glow cleanly without blinding players.
- **Rigs:** Stylized **R6 with custom animations** or tuned **R15** supporting layered cloaks, robes, and two-handed weapon/staff poses.

---

## Related
- [[Fluid Combat System]]
- [[Development Roadmap (Step by Step)]]
- [[00 - Project Index (GDD)]]
