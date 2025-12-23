### Core Components

To maintain a clean and modular codebase, we utilize reusable components for common game logic like health, damage, and visual effects.

---

### Health Component (`health.gd`)

A specialized node that manages HP for both players and enemies.
- **Signals**: `health_changed`, `max_health_changed`, and `health_depleted`.
- **Features**:
    - **Immortality**: A boolean flag to prevent health reduction.
    - **Temporary Immortality**: A function to grant invincibility for a specific duration (using an internal `Timer`).
    - **Clamping**: Automatically ensures health stays between `0` and `max_health`.

---

### Combat Components

#### 1. Hitbox (`hitbox.gd`)
An `Area2D` that represents the "source" of an attack.
- **Damage Value**: Stores how much damage should be dealt.
- **Group Detection**: Typically checks for `HurtBox` areas in specific groups (e.g., "player" or "enemy").

#### 2. Hurtbox (`hurtbox.gd`)
An `Area2D` that represents the "receiver" of an attack.
- **Health Connection**: Linked to a `Health` component.
- **Damage Processing**: When a `Hitbox` enters, the `HurtBox` calculates the damage and applies it to the linked `Health` node. It also emits a `received_damage` signal with the attacker's position for knockback calculations.

---

### Visual Effects Components

#### 1. Blink Overlay (`blink_overlay.gd`)
Used for scene transitions and "waking up" effects.
- Uses a **Shader** (`blink_overlay.gdshader`) to create an eye-closing/opening effect.
- Coordinates with `GlobalScript` to change scenes at the midpoint of the animation.

#### 2. Death Screen (`death_screen.gd`)
A `CanvasLayer` that appears when the player's health reaches zero. It handles the "game over" UI and allows for respawning or returning to the hub.

#### 3. Hit Flash Shader
Many entities (Player, Enemies) use a `FlashAnimation` (AnimationPlayer) that toggles a shader parameter `flash_value`. This creates a brief white or red flash when damage is taken, providing immediate visual feedback.

---

### World Interaction Components

#### 1. Door (`door.gd`)
Handles transitions between different rooms or worlds.
- **Shader Transition**: Uses a circle-mask shader (`door_transition.gdshader`) to iris-out when entering.
- **Unlock Logic**: Can be locked by default and requires a specific `door_id` to be set to `true` in the `SaveManager`.

#### 2. Coins (`coin.gd`)
Collectible items found in the Dreamworld.
- **Unique Identification**: Each coin has a unique name.
- **Persistence**: Before spawning, a coin checks `SaveManager.coin_is_collected()` to ensure it doesn't reappear if already taken.
