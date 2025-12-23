### Enemy Overview

In our project, all enemies are built upon a base called the **Generic Enemy**. This structure allows for a modular design where core behaviors like movement, player detection, and health management are handled centrally, while specific enemy types (Boss, Duck, Bug) define their own unique attacks and visuals.

---

### Generic Enemy (`Generic_Enemy.tscn`)

The `Generic_Enemy` is the base template. It uses the `Enemy` class defined in `scripts/generic_enemy.gd`.

#### Key Components:
- **`CharacterBody2D`**: Handles physical movement and collisions.
- **`Health`**: A component node managing the enemy's HP.
- **`HurtBox`**: Detects damage from the player (Layer 32, Mask 16).
- **`HitBox`**: Applies damage to the player during melee attacks (Layer 12, Mask 13).
- **`Vision RayCasts`**: `Vision_Front` and `Vision_Back` for detecting the player within range.
- **`RayCasts for Navigation`**: `RaycastDownRight` and `RayCastRight` to prevent the enemy from walking off edges or into walls.
- **`Tracking_Box`**: An `Area2D` that detects players in a wider radius to trigger tracking.

#### Movement & Navigation:
The enemy patrols by default and uses raycasts to stay on platforms.
```gdscript
func _handle_navigation() -> void:
	if not ray_down.is_colliding() or ray_forward.is_colliding():
		_flip_direction()

func _flip_direction() -> void:
	direction *= -1
	transform.x = Vector2(direction * abs(scale.x), 0)
```

#### Player Detection & Tracking:
Detection is handled through vision raycasts and an area-based tracking box.
```gdscript
func _detect_player() -> bool:
	if vision_front.is_colliding():
		var collider = vision_front.get_collider()
		if collider and collider.is_in_group("player"):
			player = collider
			return true
	# ... checks vision_back and tracking_box as well
	return false

func _handle_player_logic() -> void:
	if _detect_player():
		is_walking = true
		sprite.play("walk")
		# Determine if player is in range to stop and attack
		var dist = global_position.distance_to(player.global_position)
		if dist < ATTACK_RANGE:
			is_walking = false
			_start_attack()
```

---

### Specific Enemy Types

All specific enemies inherit from `Generic_Enemy.tscn` but override their **Attacks** and **Range Attacks** arrays with specific `Attack` or `Range_Attack` resources.

#### 1. The Bug (Melee Specialist)
The Bug is a ground-based enemy that focuses on melee slashes.
- **Important Variables**: High speed for closing gaps.
- **Attacks**: Typically uses melee `Attack` resources.
- **Movement**: Standard patrol and tracking.

#### 2. The Duck (Ranged Specialist)
The Duck stays at a distance and fires projectiles.
- **Important Variables**: Higher `ATTACK_RANGE_FAR` (166.0) to keep distance.
- **Attacks**: Uses `Range_Attack` resources to spawn projectiles.
- **Attack Logic**: Spawns a projectile scene and sets its direction.
```gdscript
func _spawn_projectile(attack: Range_Attack) -> void:
	var proj = projectile_scene.instantiate()
	get_parent().add_child(proj)
	proj.global_position = global_position
	# Logic to aim at player or use current direction
	proj.set_direction(direction) 
```

#### 3. The Boss
The Boss is a larger version of the Generic Enemy with multi-phase logic.
- **Special Features**: Uses specialized health bars and high damage values.
- **Persistence**: Boss death often triggers `SaveManager.save_coins_for_level()`.

---

### Important Variables & Constants

| Variable | Type | Description |
| :--- | :--- | :--- |
| `SPEED` | `const` | Patrol movement speed (Default: 50.0). |
| `DASH_SPEED` | `const` | Tracking/Attacking movement speed (Default: 300.0). |
| `ATTACK_RANGE` | `const` | General range to initiate attack logic (260.0). |
| `is_stunned` | `bool` | Prevents movement/attacks when receiving damage. |
| `attack_allowed` | `bool` | Governed by the `Attack_Cooldown` timer (2.0s). |

#### Core State Functions:
- `_physics_process(delta)`: Handles gravity and movement.
- `_on_hurt_box_received_damage(damage, pos)`: Calculates knockback direction and triggers the `flash` animation.
- `_start_attack()`: Randomly selects an attack from the `attacks` or `range_attacks` arrays.
- `_on_health_depleted()`: Cleans up the enemy and spawns effects.
