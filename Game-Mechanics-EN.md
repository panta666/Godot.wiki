### Core Game Mechanics

This page details the underlying systems that make the game work.

#### Movement (Dreamworld)
The player has several advanced movement options:
- **Double Jump**: Allows a second jump in mid-air.
- **Dash**: A quick burst of speed.
- **Coyote Time**: Grace period for jumping after falling off a platform.

#### Currency System
The game uses a dual coin system:
1. **Dreamworld Coins**: Collected in levels, stored per classroom in `global.gd`.
2. **Realworld Coins**: The persistent currency used in the shop.
When a Dreamworld level is completed, its coins are added to the Realworld total.

#### Quest System
Quests are defined as `Resource` files in `quests/`. They track progress through scene transitions and interactions.
- `QuestData`: Base resource for all quests.
- Triggering a quest saves its ID in the `SaveManager`.

#### Persistence (`SaveManager`)
The `SaveManager` ensures that player progress is kept across sessions.
- **File Path**: `user://game_save.dat`
- **Data Saved**: Coins, unlocked levels, player upgrades, and audio settings.
