### Interactions and Dialogue

Our project features a robust system for interacting with the world and NPCs, integrated with the **Dialogic** addon for storytelling.

---

### The Interaction System

Interactions are handled by two main components: `Interactable` (the target) and `InteractingComponent` (the player's tool).

#### 1. Interactable (`interactable.gd`)
An `Area2D` placed on objects like NPCs, Doors, or Shops. It defines:
- **`interact_name`**: The text shown in the UI (e.g., "to talk", "to sit").
- **`interact`**: A `Callable` function executed when the player interacts.

#### 2. InteractingComponent (`interacting_component.gd`)
Attached to the player, this component:
- Detects nearby `Interactable` areas.
- Sorts them by distance to find the nearest target.
- Manages the **Interact UI** (key icon and label).
- Listens for the "interact" input (default 'E').

---

### NPC System (`npc.gd`)

NPCs are specialized interactables with their own behaviors and dialogue logic.

#### NPC Behaviors
NPCs can be configured with different movement types:
- **IDLE_TURN**: Occasionally changes facing direction.
- **RANDOM_WALK**: Moves to random nearby positions.
- **PATROL**: Follows a predefined `Path2D`.

#### Dialogue Integration
When a player interacts with an NPC:
1. The player is set to `is_busy` and `can_move = false`.
2. The NPC faces the player.
3. `Dialogic.start(timeline_path)` is called to begin the conversation.
4. The system waits for the `timeline_ended` signal to return control to the player.

---

### Dialogic Configuration

We use **Dialogic** for all text-based interactions.
- **Timelines**: Located in the `dialog/` directory (e.g., `home_timeline.dtl`).
- **Characters**: Defined in `dialog/characters/` (e.g., `dahm.dch`). Each character can have multiple portraits and custom styles.
- **Custom Styles**: The `plattformer_style.tres` ensures a consistent look and feel for dialogue boxes across both worlds.

---

### Interaction Examples

| Object | Interaction Result |
| :--- | :--- |
| **NPC** | Starts a Dialogic timeline. |
| **Chair** | Player plays a "sit" animation and enters `sitting` state. |
| **Shop** | Opens the Shop UI. |
| **Door** | Triggers a scene transition with a shader effect. |
| **Quest Trigger** | Automatically starts a dialogue and assigns a quest. |
