# Battle Roadmap

## Tech Direction
- Runtime: Browser + Phaser 3 (CDN for now, migrate to TypeScript + Vite once Node toolchain is available)
- Core model: Per-soldier persistent identity and progression
- Save system: `localStorage` (Phase 2), versioned save schema
- Simulation: Fixed-step battle loop (target 20 Hz)

## Current Status
- Phase 0 bootstrap started in [index.html](./index.html)
- Working features:
  - Fullscreen battlefield scene
  - Zoom (mouse wheel) and pan (right-drag)
  - Two armies with unique unit IDs
  - Unit types: spearman, berserker, archer, shieldwall
  - Movement to nearest enemy
  - Melee damage, kill XP gain, and rank promotion
  - Death vs flee split (`active | fleeing | fled | dead`)
  - Fixed-step simulation loop (20Hz) with speed controls
  - Live HUD + battle event log
  - Post-battle report overlay with MVPs/casualties/fled/survivors
  - Campaign persistence in `localStorage` (rosters, day, territories, hall of fame, saga log)
  - Between-battle camp action: rest + recruit before launching next battle
  - `window.armyRegistry` exposed for inspection
  - `window.battleState` exposed for dead/fled/kill tracking

## Phase 0 - Foundation (In Progress)
### Goals
- Put large-scale battle sandbox on screen quickly
- Validate camera controls and unit visibility at zoomed-out scale

### Acceptance Criteria
- Spawn >=150 units per side with unique IDs
- Camera can zoom from overview to close engagement
- Units move and fight without script errors

### Next Improvements
- Add pause and single-step debug controls
- Add deterministic RNG seed option

## Phase 1 - Core Battle Engine
### Goals
- Formalize battle state and combat rules
- Add death vs flee split and consistent tick behavior

### Scope
- Unit schema: `id, name, team, type, hp, maxHp, atk, def, xp, level, kills, rivalIds, status`
- Fixed-step update loop decoupled from render
- Flee threshold and edge escape handling
- XP scaling by defeated target level
- Basic spatial partitioning to reduce target-search cost

### Acceptance Criteria
- Stable simulation with 300-500 active units
- Dead units removed from combat; fled units persisted
- Repeatable outcomes under same seed

## Phase 2 - Progression and Identity
### Scope
- XP->level curve and rank promotions
- Procedural names + epithets from deed triggers
- Battle report (MVPs, casualties, fled, medals)
- Rival links, Vendetta events, Nemesis promotion

### Acceptance Criteria
- Survivors persist between battles with updated stats
- Rival encounters produce special battle log events

## Phase 3 - Campaign / Overworld
### Scope
- Tilemap overworld with territories
- Territory count affects recruitment pool
- Scenario packs (Lindisfarne, Stirling Bridge, etc.)
- Between-battle actions: rest, recruit, roster management
- Non-terminal losses: retreat, regroup, return

### Acceptance Criteria
- Complete one turn loop: map -> battle -> report -> map
- Scenario-specific enemy composition loads correctly

## Phase 4 - Polish and Feel
### Scope
- 8x8 class-based pixel tokens
- Screen shake on major clashes
- Scrolling battle log panel
- Overworld-to-battle zoom transition
- Audio events for kill, flee, rout, victory
- Terrain and morale systems:
  - Hills, rivers, movement and ranged modifiers
  - Local morale shocks and rout cascades

### Acceptance Criteria
- Battles feel readable and reactive at high unit counts
- Audio/visual feedback communicates momentum shifts

## Phase 5 - Meta Progression
### Scope
- Hall of Fame (cross-campaign top soldiers)
- Historical tags (`Witness to History`)
- Persistent named enemy leaders
- Saga chronicle text output from structured battle events

### Acceptance Criteria
- Campaign outcomes produce long-term historical continuity

## Immediate Next Build (Vertical Slice)
1. Create minimal overworld node map and launch one scenario battle from it.
2. Add deterministic seed mode and single-step debug advance.
3. Move report from overlay to a dedicated scene and add richer battle chronology.
4. Expand rival progression into Nemesis behavior across multiple battles.
