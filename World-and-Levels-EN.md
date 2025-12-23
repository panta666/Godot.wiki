### World and Levels

The game is divided into two main layers: the **Realworld** and the **Dreamworld**.

---

### The Realworld (Hubworld)

The Realworld is a top-down environment where the story unfolds. It serves as the game's hub for exploration, NPC interaction, and progression.
- **Classrooms**: Main hubs for dialogues and entering the Dreamworld.
- **Hallways**: Transition zones connecting rooms.
- **Home**: The player's personal space and start of the journey.

---

### The Dreamworld (Platforming)

When the player falls asleep in the Realworld, they enter the Dreamworld, a 2D side-scrolling platformer.
- **OOP Levels**: Platforming challenges themed around programming concepts.
- **Math Levels**: Challenges themed around mathematical operations.
- **Boss Rooms**: Final challenges of each level that, when completed, unlock new paths or items in the Realworld.

---

### Technical Scene Management

We use a sophisticated scene transition system to ensure a smooth experience.

#### Global Coordinator (`global.gd`)
The `Global` script manages the high-level flow:
- `change_scene(new_scene)`: Cleans up the current scene, instantiates the new one, and handles player re-spawning.
- `pending_spawn`: A flag used to ensure the player is added only after the new scene is fully ready.

#### Door Transitions (`door.gd`)
Doors are the primary way to move between scenes.
1. **Detection**: Uses an `Area2D` to detect player contact.
2. **Locking**: Checks `SaveManager.is_door_unlocked(door_id)` before allowing passage.
3. **Visuals**: Triggers a **Circle-Mask Shader** transition (`door_transition.gdshader`) that shrinks to the player's position.
4. **Data**: Sets `GlobalScript.last_door_for_transition` so the next scene knows where to place the player.

#### Spawn Logic
In the Realworld, player positions are stored in a dictionary in `global.gd`:
```gdscript
var player_positions := {
    "realworld_classroom_one": Vector2(563, 353),
    "realworld_classroom_two": Vector2(1140, 691),
    # ...
}
```
When a scene is loaded, the `Global` script automatically moves the player to the coordinates mapped to that scene name.
