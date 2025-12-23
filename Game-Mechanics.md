# Game Mechanics

The game features distinct mechanics for the Realworld and the Dreamworld.

## Player Movement & Abilities

The player starts with basic movement and can unlock more advanced abilities throughout the game.

### Standard Abilities
- **Walking/Running**: Basic movement.
- **Jumping**: Essential for platforming in the Dreamworld.

### Unlockable Abilities (Dreamworld)
- **Double Jump**: Allows for a second jump in mid-air.
- **Dash**: A quick burst of speed to dodge or cross gaps.
- **Crouching**: For moving through tight spaces.
- **Range Attack**: Ability to strike enemies from a distance.

## Currency System (Coins)

Coins are the primary currency and behave differently depending on where they are found:
- **Realworld Coins**: Used for purchases in the shop.
- **Dreamworld Coins**: Collected within levels; their collection is tracked per level.

## Quest System

The game uses a Resource-based quest system (`QuestData`). Quests guide the player through the story and objectives.
- Each quest has an `id`, `title`, and `description`.
- Quests can point to a `target_scene` and `target_node_path` to indicate where the objective is located.

## Saving and Persistence

The `SaveManager` handles all game persistence. Data is stored in `user://game_save.dat`.
Tracked data includes:
- Game progress (current scene, unlocked doors, completed quests).
- Collected coins (both Realworld and Dreamworld).
- Player stats and unlocked abilities.
- Audio settings.
