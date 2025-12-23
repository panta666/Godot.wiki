### Global Script (`global.gd`)

The `Global` script is an **Autoload (Singleton)** that acts as the central backbone of the project. It coordinates scene transitions, player spawning, and bridges communication between game logic and the persistence layer.

---

### Core Responsibilities

#### 1. Scene & Player Management
The Global script manages the lifecycle of the player character and scene changes.
- **Dynamic Spawning**: `spawn_player()` loads the `player_realworld.tscn` and adds it to the current scene node.
- **Scene Persistence**: It maintains `current_scene`, `previous_scene`, and `next_scene` to handle complex transitions.
- **Recursive Search**: Uses `_find_animated_sprite()` to safely locate animation nodes within the player hierarchy, ensuring that default animations are played correctly after scene loads.

#### 2. Signal-Driven Architecture
To maintain decoupling, the Global script uses signals that UI components (like the HUD) listen to:
- `coin_collected(level_name, total_coins)`
- `realworld_coins_update(value)`
- `tutorial_toggled(is_enabled)`

#### 3. Economy System
It tracks coin counts for both worlds in a unified dictionary:
```gdscript
var coins = {"realworld": 0, "oop_level_one": [], "oop_level_two":[]}
```
- **Realworld**: Single integer representing currency.
- **Dreamworld**: Arrays of collected coin names to prevent duplicate collection in the same level.

---

### Persistence Layer (`SaveManager.gd`)

The `SaveManager` handles the low-level data operations, ensuring that progress is saved to `user://game_save.dat`.

#### Data Structure:
The `save_data` dictionary is structured into three main categories:
1. **`game_progress`**: Scene paths, collected coins, active quests, and unlocked doors.
2. **`audio_settings`**: Volume levels and mute status for Master, Music, and SFX buses.
3. **`player_stats`**: Boolean flags for unlocked abilities (Dash, Double Jump, etc.).

#### Key Features:
- **Data Validation**: The `validate_data()` function recursively compares the loaded save file against `default_values`. If keys are missing (due to an update), they are automatically filled with defaults, and type mismatches (like float to int) are corrected.
- **Audio Application**: `apply_audio_settings()` maps dictionary values directly to the `AudioServer` buses on startup.
- **Automatic Saving**: Most setters (like `set_quest_triggered` or `unlock_door`) automatically trigger a `save_game()` call to minimize data loss.

---

### Logic Flow Example: Purchasing an Upgrade

1. **Player** interacts with a shop in the Realworld.
2. **Global** calls `decrease_realworld_coins(price)`.
3. **Global** informs **SaveManager** of the new coin count.
4. **SaveManager** sets an ability flag in `player_stats` (e.g., `dash = true`) and saves to disk.
5. Next time a **Dreamworld** scene starts, the **Dreamworld Player** reads `SaveManager.save_data["player_stats"]["dash"]` and calls `activate_dash()`.

---

### System Integration Table

| Function | File | Description |
| :--- | :--- | :--- |
| `change_scene()` | `global.gd` | Cleans up the old scene, loads the new one, and moves the player. |
| `save_coin()` | `save_manager.gd` | Appends a coin name to a level's list and saves. |
| `load_game()` | `save_manager.gd` | Reads JSON from disk and merges it with current `save_data`. |
| `update_bus_volume()` | `save_manager.gd` | Updates the audio settings and persists them immediately. |
