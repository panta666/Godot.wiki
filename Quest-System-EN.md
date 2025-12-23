### Quest System

The quest system in our project is designed to guide the player through the story and objectives. It utilizes a centralized manager, custom resources, and area-based triggers.

---

### Quest Resources (`QuestData`)

Quests are defined as `QuestData` resources (located in `quests/`). This allows for easy creation and modification of quest details within the Godot Inspector.

**Key Properties:**
- **`id`**: Unique identifier for the quest.
- **`title`**: The display name of the quest shown in the HUD.
- **`description`**: A brief summary of the objective.
- **`target_scene`**: The name of the scene where the objective is located.
- **`target_node_path`**: The specific node in the target scene that the player needs to reach.

---

### Quest Manager (`quest_manager.gd`)

A simple singleton (`QuestManager`) that holds the state of the currently active quest.

```gdscript
var current_quest: QuestData

func set_quest(quest: QuestData) -> void:
	current_quest = quest
	emit_signal("quest_changed", quest)
```

---

### Quest Triggers (`quest_trigger.gd`)

Quests are usually activated by entering a specific area in the Hubworld. The `QuestTrigger` script handles:
1. **Activation**: Sets the active quest in the `QuestManager`.
2. **Persistence**: Informs the `SaveManager` that the quest has been triggered to prevent re-activation.
3. **Cutscenes**: Can freeze the player and automatically start a **Dialogic** timeline.

---

### Quest HUD & Guidance

The player is guided by two UI components:

#### 1. Quest HUD (`quest_hud.gd`)
A simple overlay that displays the current quest title and description. It listens for the `quest_changed` signal from the `QuestManager` to update its content and visibility.

#### 2. Quest Arrow (`quest_arrow.gd`)
A dynamic 2D arrow that points toward the quest objective.
- **Dynamic Feedback**: Changes color from green (near) to red (far) and pulses to draw attention.
- **Scene-Aware**: Only visible if the player is in the correct scene (`target_scene`).
- **Completion**: When the player reaches the `target_node_path`, the arrow triggers a completion effect and clears the quest.

---

### Logic Flow: Completing a Quest
1. Player enters a `QuestTrigger`.
2. `QuestManager` updates, and `QuestHUD` appears.
3. `QuestArrow` points the way to the objective.
4. Player reaches the objective (distance < `min_distance`).
5. `QuestArrow` calls `_complete_quest()`, clearing the HUD and removing the arrow.
