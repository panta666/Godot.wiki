### Interaktionen und Dialoge

Unser Projekt verfügt über ein robustes System zur Interaktion mit der Welt und NPCs, das für das Storytelling in das **Dialogic**-Addon integriert ist.

---

[English Version](Dialogue-and-Interactions-EN)

### Das Interaktionssystem

Interaktionen werden von zwei Hauptkomponenten verwaltet: `Interactable` (das Ziel) und `InteractingComponent` (das Werkzeug des Spielers).

#### 1. Interactable (`interactable.gd`)
Eine `Area2D`, die auf Objekten wie NPCs, Türen oder Shops platziert wird. Sie definiert:
- **`interact_name`**: Der im UI angezeigte Text (z.B. "um zu sprechen", "um sich zu setzen").
- **`interact`**: Eine `Callable`-Funktion, die ausgeführt wird, wenn der Spieler interagiert.

#### 2. InteractingComponent (`interacting_component.gd`)
Diese Komponente ist am Spieler befestigt und:
- Erkennt nahegelegene `Interactable`-Bereiche.
- Sortiert sie nach Entfernung, um das nächste Ziel zu finden.
- Verwaltet die **Interaktions-UI** (Tastensymbol und Beschriftung).
- Hört auf die Eingabe "interact" (Standardtaste 'E').

---

### NPC-System (`npc.gd`)

NPCs sind spezialisierte Interaktionsobjekte mit eigenen Verhaltensweisen und Dialoglogik.
Das Script ist sehr flexibel aufgebaut, da die meisten Eigenschaften über eine externe Resource NPCData konfiguriert werden.
```
@export var npc_data: NPCData
```

Diese Variable enthält alle konfigurierbaren Informationen zum NPC. Dazu gehören z.B.:

- **`npc_name`**
- **`sprite_frames`**
- **`idle_up, walk_down, etc.`** Animationsnamen
- **`behavior_type`** Verhaltensweisen
- **`dialog_timeline_path`** Dialogic-Timeline
- **`can_sit, sit_direction`** Sitz-Optionen
Damit kann jeder NPC individuell konfiguriert werden, ohne das Script zu ändern.

#### NPC-Verhaltensweisen
Das setzen von NPC Daten (Name, Animation, Verhalten)
NPCs können mit verschiedenen Bewegungstypen konfiguriert werden:
- **IDLE_TURN**: Ändert gelegentlich die Blickrichtung.
```
func _turn_random() -> void:
	var dirs = ["up", "down", "left", "right"]
	_set_facing(dirs[randi() % dirs.size()])
```
- **RANDOM_WALK**: Bewegt sich zu zufälligen Positionen in der Nähe.
```
func _random_walk(delta: float) -> void:
	if current_target == Vector2.ZERO:
		return

	var dir_vec = current_target - global_position

	if dir_vec.length() < 4:
		velocity = Vector2.ZERO
		if animated_sprite:
			animated_sprite.play(_idle_animation_for_current_facing())
		return

	if abs(dir_vec.x) > abs(dir_vec.y):
		dir_vec = Vector2(sign(dir_vec.x), 0)
	else:
		dir_vec = Vector2(0, sign(dir_vec.y))

	velocity = dir_vec * npc_data.move_speed

	var collision = move_and_collide(velocity * delta)
	if collision:
		_set_random_target()
		velocity = Vector2.ZERO
		if animated_sprite:
			animated_sprite.play(_idle_animation_for_current_facing())
	else:
		_update_walk_animation(dir_vec)
```
- **PATROL**: Folgt einem vordefinierten `Path2D`.
```
func _patrol(delta: float) -> void:
	if not path_follow or not npc_data:
		return

	var curve = path_follow.get_parent().curve
	if not curve:
		return

	var speed = npc_data.move_speed * delta

	if patrol_forward:
		path_follow.progress += speed
	else:
		path_follow.progress -= speed

	var curve_length = curve.get_baked_length()

	if path_follow.progress >= curve_length:
		path_follow.progress = curve_length
		patrol_forward = false
	elif path_follow.progress <= 0:
		path_follow.progress = 0
		patrol_forward = true

	global_position = path_follow.global_position

	var dir_vec = (path_follow.global_position - last_path_pos).normalized()
	last_path_pos = path_follow.global_position

	if dir_vec.length() > 0.05:
		_update_walk_animation(dir_vec)
	elif animated_sprite:
		animated_sprite.play(_idle_animation_for_current_facing())
```
Damit **Patrol** funktioniert, benötigt der NPC eine PatrolPath (Path2D-Node) und diese benötigt Child-Node Follow (PathFollow2D-Node). An diesem Child wird der CharacterBody2D mit der Instanz des NPCS angehangen.
Den Pfad, welchen man nun zeichnet im Path2D-Node, wird vom NPC abgelaufen, Kollisionen werden aber nicht berücksichtigt, da es nicht nötig ist, wenn man den Pfad manuell zeichnen muss.

#### Dialog-Integration
Wenn ein Spieler mit einem NPC interagiert:
1. Der Spieler wird auf `is_busy` gesetzt und `can_move = false`.
2. Der NPC wendet sich dem Spieler zu.
3. `Dialogic.start(timeline_path)` wird aufgerufen, um das Gespräch zu beginnen.
4. Das System wartet auf das Signal `timeline_ended`, um die Kontrolle an den Spieler zurückzugeben.

---

### Dialogic-Konfiguration

Wir verwenden das **Dialogic Addon** für alle textbasierten Interaktionen.
- **Timelines**: Befinden sich im Verzeichnis `/src/features/dialogue/` (z.B. `dahm_timeline.dtl`).
- **Charaktere**: Definiert in `/src/features/dialogue/characters/` (z.B. `dahm.dch`). Jeder Charakter kann mehrere Porträts und benutzerdefinierte Stile haben. Wir nutzen die Charaktere aber ausschließlich um beim benutzerdefinierten Stil zuweisen zu können, welcher NPC spricht.
- **Benutzerdefinierte Stile**: Die Datei `plattformer_style.tres` sorgt für ein einheitliches Erscheinungsbild der Dialogboxen in der Traumwelt sowie in Kopfdialoge des Spielers in der realen Welt. Die Datei `custom_style.tres` ist für ein einheitliches Erscheinungsbild der Dialoge mit NPCs in der realen Welt.

---

### Interaktionsbeispiele

| Objekt | Interaktionsergebnis |
| :--- | :--- |
| **NPC** | Startet eine Dialogic-Timeline. |
| **Stuhl** | Spieler spielt eine "Sitzen"-Animation ab und wechselt in den Zustand `sitting`. |
| **Shop** | Öffnet die Shop-UI. |
| **Tür** | Löst einen Szenenübergang mit einem Shader-Effekt aus. |
| **Quest-Trigger** | Startet automatisch einen Dialog und weist eine Quest zu. |

Autor: Dennis Strutmann
