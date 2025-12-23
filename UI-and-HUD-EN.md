### User Interface and HUD

The game utilizes various UI layers to communicate state, health, and progression to the player. These are split into general menus and world-specific HUDs.

---

### Global UI Elements

#### 1. Main Menu (`main_menu.gd`)
The entry point of the game. It handles:
- **Starting a New Game**: Resets the `SaveManager` and loads the tutorial level.
- **Continuing**: Loads the last saved scene from `SaveManager`.
- **Options**: Direct access to audio and video settings.

#### 2. ESC Menu (`esc_menu.gd`)
Accessible at almost any time (except during cutscenes/shopping).
- **Mobile Phone Animation**: When opened in the Realworld, the player character plays a "phone" animation.
- **Resume/Options/Quit**: Standard menu functionality.
- **Audio Sliders**: Linked directly to the `SaveManager` to update and persist volume levels.

---

### Realworld HUD

Active in the Hubworld, focusing on questing and economy.
- **`HudCoin`**: Displays the total "realworld" coins available for shopping.
- **`QuestHUD`**: Shows the current quest objective.
- **`QuestArrow`**: An in-world guide pointing to the next goal.

---

### Dreamworld HUD

Active during platforming levels, focusing on combat and survival.
- **`HealthWave`**: A liquid-style health bar that visually represents the player's remaining HP.
- **`RangeAttackCharges`**: Displays the number of available fireball charges and their recharge progress.
- **`HudCoinDreamworld`**: Shows the coins collected *within the current level*.

---

### UI Implementation Details

#### Responsive Layouts
Most UI elements use Godot's **Control** nodes with anchors and containers (HBox/VBox) to ensure they scale correctly across different resolutions (from 800x600 up to 4K).

#### Audio Feedback
Buttons and sliders are often hooked up to play sound effects via the `MusicManager` or `AudioServer`, providing tactile feedback for UI interactions.

#### Animations
We use the `AnimationPlayer` node extensively for UI transitions (e.g., the Shop fading in, the Death Screen appearing). This allows for polished, non-instantaneous transitions that feel part of the game world.
