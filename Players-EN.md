### Player Systems

The game features two distinct player modes depending on the current world: the **Realworld Player** (top-down) and the **Dreamworld Player** (2D Side-scroller).

---

### Realworld Player (`player_realworld.gd`)

This player is active in the Hubworld (Classrooms, Halls, Home). The focus is on exploration, NPC interaction, and progression.

#### Core Mechanics:
- **Movement**: Top-down 4-directional movement with footstep sounds triggered by specific animation frames (`_on_animated_sprite_2d_frame_changed`).
- **Interaction**: The player can face NPCs, sit on chairs (`sit_on_chair`), and open shops (`open_shop`).
- **Mobile Phone**: Accessible via the ESC menu logic. The player script handles the specific animations for bringing the phone out (`open_mobile`) and putting it away (`close_mobile`).

#### State Management:
The player uses flags like `can_move`, `can_interact`, and `is_busy` to prevent conflicting actions during dialogues or cutscenes.

```gdscript
func sit_on_chair(target_pos: Vector2) -> void:
	global_position = target_pos
	sitting = true
	can_move = false
	can_interact = false
	is_busy = true
	velocity = Vector2.ZERO
	animated_sprite_2d.play("sit")
```

---

### Dreamworld Player (`player_dreamworld.gd`)

Active during platforming levels. This version of the player has a complex skill set that expands as the player progresses.

#### Advanced Movement Features:
- **Dash**: High-speed burst (`DASH_SPEED = 700.0`) that also grants brief invincibility by disabling the `HurtBox`.
- **Double Jump**: Enabled via `is_double_jump_allowed`. Uses a `jump_count` to track mid-air jumps.
- **Coyote Time**: A 0.1s grace period (`coyote_timer`) that allows jumping slightly after falling off a ledge.
- **Ladders & Water**: Includes specific handling for climbing and taking periodic damage while submerged in water.

#### Combat System:
- **Melee Attacks**: Directional slashes (Up, Down, Side).
  - **Down-Attack Bounce**: If the player hits an enemy with a downward slash while in the air, they bounce upward (`velocity.y = JUMP_VELOCITY`).
- **Range Attack (Fireball)**: Uses a charge system.
  - Max charges can be increased via shop upgrades.
  - Charges recharge automatically over `RANGE_ATTACK_RECHARGE_TIME` (5.0s).

#### Damage & Feedback:
- **Knockback**: When hit, the player is pushed away from the `attacker_pos`.
- **Invincibility Frames**: Brief period after taking damage where the player is immune.
- **Camera Shake**: A procedural shake effect triggered on damage to enhance impact.

```gdscript
func handle_jump():
	if is_on_floor() or coyote_timer > 0.0:
		velocity.y = JUMP_VELOCITY
		jump_count = 1
		coyote_timer = 0.0
	elif is_double_jump_allowed and jump_count < MAX_JUMPS:
		velocity.y = JUMP_VELOCITY
		jump_count = 2
		is_double_jumping = true
```

---

### Comparison of Features

| Feature | Realworld Player | Dreamworld Player |
| :--- | :--- | :--- |
| **Perspective** | Top-Down (ISO-like) | Side-Scroller (2D) |
| **Combat** | None | Directional Slashes & Fireballs |
| **Health** | N/A | Component-based HP with UI |
| **Movement** | 4-way Walk | Run, Jump, Double Jump, Dash, Climb |
| **Special** | Mobile Phone, Shops | Coyote Time, Down-Hit Bounce |

### Upgrades & Persistence
The Dreamworld player initializes its capabilities in `_ready()` by reading the `SaveManager.save_data`.

```gdscript
func _ready() -> void:
	# ... initialization ...
	if SaveManager.save_data["player_stats"]["double_jump"]:
		activate_double_jump()
	if SaveManager.save_data["player_stats"]["dash"]:
		activate_dash()
```
This ensures that any upgrades purchased in the Hubworld are immediately available in the Dreamworld.
