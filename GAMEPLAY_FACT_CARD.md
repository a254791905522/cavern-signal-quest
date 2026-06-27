# Cavern Signal Quest - Gameplay Fact Card

## App Identity
- **App Name**: Cavern Signal Quest
- **Bundle ID**: com.rosewood.cavernsignalquest.game
- **Version**: 1.0
- **Platform**: iOS (iPhone only)
- **Minimum iOS**: 15.0
- **Framework**: SpriteKit + Objective-C
- **Orientation**: Portrait only
- **Age Rating**: 4+
- **Network**: Fully offline, no ads, no IAP, no analytics, no tracking

## Core Gameplay Loop
1. **Enter the cave** — Each level places the player (a glowing light) on the left side of a pitch-black cave, with an exit portal on the right.
2. **Drag to move** — The player touches and drags anywhere; the light follows the finger at 175 px/sec, gliding through darkness. Only the player's own light is visible by default.
3. **Fire a sonar pulse** — Tapping the PULSE button emits an expanding sonar ring and reveals every wall, every shadow creature, and the exit for 1.4 seconds (the second half fades out).
4. **Memorize and route** — While the cave is lit, the player studies wall positions, creature locations, and the exit, then plans a safe path.
5. **Avoid shadow creatures** — Creatures patrol randomly and chase the player when within the 90px aggro radius. Touching a creature ends the level in failure.
6. **Reach the exit** — Getting the player's light to the right-side exit portal clears the level and unlocks the next one. Progress is saved locally.

## Game Entities

| Entity | Radius / Size | Behavior | Visibility |
|--------|---------------|----------|------------|
| Player (light) | 12px radius | Follows drag at 175 px/sec; bumps reveal walls | Always visible |
| Shadow creature | 16px radius | Patrols at 0.45 px/frame; chases at 0.85 px/frame within 90px aggro; bounces off walls/borders | Hidden unless revealed by pulse or level end |
| Crystal wall | 22px wide, 90-210px tall | Static obstacle; blocks movement | Hidden unless revealed by pulse, bump, or level end |
| Exit portal | 12x90px (right edge) | Reach to win the level | Hidden unless revealed by pulse or level end |

## Level Progression
- **Total levels**: 50 (`TotalLevelCount = 50`)
- **Wall count**: `MIN(7, 2 + (level + 1) / 2)` — scales from 2 up to 7
- **Creature count**: `MIN(5, 1 + level / 2)` — scales from 1 up to 5
- **Pulse quota**: `MAX(3, 8 - level / 2)` — shrinks from 8 down to 3
- **Level structure**: Player spawns on the left middle of the play area; exit is a vertical portal on the right edge with a randomized Y; walls are distributed in columns between left and right zones; creatures spawn at random positions.
- **Save system**: Cleared levels unlock the next and persist via `NSUserDefaults` key `EchoPathUnlockedLevel`. No cloud sync.

## Mechanics

### Sonar Pulse
- Costs one pulse from the quota (does not recharge).
- 0.6-second cooldown between pulses.
- Expands a sonar ring sprite from the player position outward to the screen diagonal over 0.7s.
- Sets a 1.4-second reveal window on all walls, all creatures, and the exit simultaneously.

### Visibility / Fade
- Reveal alpha is full (1.0) for the first half of the 1.4s window, then linearly fades to 0 over the second half.
- At level end (win or fail), the entire cave is permanently revealed for the result dialog.

### Movement & Collision
- Drag-follow with a 10px dead zone; movement clamped to the play area minus player radius.
- Wall collision uses a padded AABB check; on collision the player attempts X-only then Y-only sliding.
- Bumping a wall sets that single wall's reveal timer and shows the hint "You bump into a wall — it pulses into view."
- Step counter increments every 26px of accumulated travel (`kStepDistance = 26.0`).

### Shadow Creature AI
- Patrol: moves at 0.45 px/frame in a random initial direction; bounces off play-area borders and crystal walls (axis with smaller overlap is flipped).
- Chase: when player is within 90px (`kMonsterAggroRadius`), velocity switches to a 0.85 px/frame vector aimed directly at the player.
- Contact with the player (center distance < player radius + creature radius = 28px) triggers level failure.

### HUD
- Header label: "Cavern Signal Quest"
- Status line: `Cave {level}   Steps {steps}   Walls {count}   Shadows {count}`
- Hint line: "Drag to move. Tap PULSE to reveal the cave briefly."
- PULSE button (bottom-right, 104x42px) with pulse quota label `{remaining} / {max}`.
- Result dialog: "LEVEL CLEAR" (Next Level / Menu / Restart) or "TRY AGAIN" (Restart / Menu).

## Scoring / Star Rating
- No explicit score and no star rating system. Reaching the exit is the only win condition; clearing a level unlocks the next.

## Monetization
- None. No ads, no in-app purchases, no subscriptions, no paid content.

## Data Collection
- None. All gameplay progress (highest unlocked level) is stored locally on the device via `NSUserDefaults`. No personal information is collected, transmitted, or shared.

## Template Residue Check
- No `tw_*`, `game_01_*`, `Template`, or other template residue assets found in the project sources.

## Debug UI
- `showsFPS = NO` (ViewController.m)
- `showsNodeCount = NO` (ViewController.m)
