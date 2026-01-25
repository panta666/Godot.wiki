### Welt und Level

Das Spiel ist in zwei Hauptebenen unterteilt: die **Realwelt** und die **Traumwelt**.

---

[English Version](World-and-Levels-EN)

### Die Realwelt (Hubwelt)

Die Realwelt ist eine Top-Down-Umgebung, in der sich die Geschichte entfaltet. Sie dient als Hub des Spiels für Erkundung, NPC-Interaktion und Fortschritt.
- **Klassenzimmer**(`realworld_classroom_one.tscn & realworld_classroom_two.tscn`): Hauptknotenpunkte für Dialoge und Eintrittspunkte in die Plattformer-Level (Traumwelten).
- **Flure**(`realworld_hall.tscn`): Übergangszonen, die die Räume verbinden.
- **Zuhause**(`realworld_home.tscn`): Der persönliche Bereich des Spielers und Start der Reise.



---

### Die Traumwelt (Plattformer)

Wenn der Spieler in der Realwelt einschläft, betritt er die Traumwelt, einen 2D-Side-Scroller-Plattformer.
- **OOP-Level**: Plattform-Herausforderungen, die thematisch an Programmierkonzepte angelehnt sind.
- **Mathe-Level**: Herausforderungen rund um mathematische Operationen.
- **Boss-Räume**: Finale Herausforderungen jedes Levels, die nach Abschluss neue Wege oder Gegenstände in der Realwelt freischalten.

---

### Technisches Szenen-Management

Wir verwenden ein ausgeklügeltes Szenenübergangssystem, um ein reibungsloses Erlebnis zu gewährleisten.

#### Globaler Koordinator (`global.gd`)
Das `Global`-Skript verwaltet den übergeordneten Ablauf:
- `change_scene(new_scene)`: Bereinigt die aktuelle Szene, instanziiert die neue und kümmert sich um das Re-Spawning des Spielers.
- `pending_spawn`: Ein Flag, das sicherstellt, dass der Spieler erst hinzugefügt wird, wenn die neue Szene vollständig bereit ist.

#### Türübergänge (`door.gd`)
Türen sind der primäre Weg, um zwischen Szenen zu wechseln.
1. **Erkennung**: Verwendet eine `Area2D`, um Spielerkontakt zu erkennen.
2. **Sperrung**: Prüft `SaveManager.is_door_unlocked(door_id)`, bevor der Durchgang erlaubt wird.
3. **Visuelles**: Löst einen **Circle-Mask Shader** Übergang (`door_transition.gdshader`) aus, der auf die Position des Spielers zuschrumpft.
4. **Daten**: Setzt `GlobalScript.last_door_for_transition`, damit die nächste Szene weiß, wo der Spieler platziert werden muss.

#### Spawn-Logik
In der Realwelt werden Spielerpositionen in einem Dictionary in `global.gd` gespeichert:
```gdscript
var player_positions := {
    "realworld_classroom_one": Vector2(563, 353),
    "realworld_classroom_two": Vector2(1140, 691),
    # ...
}
```
Wenn eine Szene geladen wird, bewegt das `Global`-Skript den Spieler automatisch zu den Koordinaten, die diesem Szenennamen zugeordnet sind.

---

### OOP Level
Die Level für OOP wurden mit TileMapLayern erstellt. Es gibt drei Grundlegende Layer:
- `TileMapLayer`: Dekorationsobjekte
- `Collisions`: Alle Tiles mit denen man kollidieren kann, also der Hauptbestandteil der Spielwelt
- `Background`: Der Hintergrund des Levels

Zudem gibt es noch eine Layer `Ladder` für Leitern. Die Logik hierfür findet sich im `Player_Dreamworld`. Bei Kollision mit einer Leiter
wird die Variable `on_ladder = true` gesetzt.
```gdscript
if on_ladder:
		if Input.is_action_pressed("move_down"):
			velocity.y = SPEED*delta*40
		elif Input.is_action_pressed("move_up"):
			velocity.y = -SPEED*delta*40
		else:
			velocity.y = 0
```

Im zweiten Level existiert die Layer `Water`. Diese Layer ist für Tiles, welche toxisches Wasser enthalten und somit dem Spieler Schaden zufügen.
Hier wird ebenfalls auf Kollision geprüft und dem Spieler, solange er sich in diesen Tiles befindet, kontinuierlich Schaden zugefügt.
Wenn die Variable `in_water = true` ist wird die Funktion `water_damage` aufgerufen. Diese fügt in regelmäßigen Zeitabständen dem Spieler Schaden zu.
```gdscript
func water_damage(delta: float) -> void:
	water_damage_timer += delta * 1.5

	if water_damage_timer >= WATER_DAMAGE_TICK:
		water_damage_timer = 0.0
		health.health -= 5
		hit_flash_animation.play("hit_flash")
```
Es wird ein Timer hochgezählt bis er einen bestimmten Wert erreicht. Dann wird der Timer zurückgesetzt und dem Spieler Schaden zugefügt. Der timer zählt
mithilfe von `delta`, um unabhängig von der verwendeten Framerate zu sein.

Die verwendeten Tiles haben eine größe von 16x16 Pixel und wurden großteils per Hand erstellt. Dazu wurde die Software Aseprite verwendet. Optisch sollen
sie an das Aussehen der HSD erinnern.

<img width="128" height="128" alt="first_test" src="https://github.com/user-attachments/assets/590ef48d-1ca0-491a-ac9b-5694a359277a" />
<img width="128" height="128" alt="background_HSDbuilding" src="https://github.com/user-attachments/assets/39d34db8-cb9a-4eb2-b0c0-e1b7b9e29eae" />
<img width="192" height="96" alt="BG_defaultWalls" src="https://github.com/user-attachments/assets/6f0c2746-eb41-4c9e-bf3f-f64e64721529" />
<img width="128" height="128" alt="HSD_assets" src="https://github.com/user-attachments/assets/184df0a4-c5e9-46eb-8157-7ca8ec7400ac" />
<img width="64" height="64" alt="traps_and_ducks" src="https://github.com/user-attachments/assets/fda9703c-ddee-461a-94d5-6b3dbd4dcfee" />

Die Welt ist so aufgebaut, dass man fast alles erkunden muss. Die Gegner und Coins sind gleichmäßig über das gesamte Level verteilt. Es gibt dabei mehrere Routen die man nehmen kann, sodass man nicht denselben Weg zurück laufen muss, sollte man etwas vergessen haben.

#### One-Way-Tiles
Es gibt bestimmte Tiles, welche als One-Way markiert wurden. Dadurch kann man von unten durch diese hindurch auf sie springen. Da man sich aber gegebenenfalls von diesen Tiles fallen lassen möchte, wurde eine Funktionalität dafür im Skript des `player_dreamworld` eingebaut. Beim Betätigen der Taste zur Bewegung nach unten wird die Position des Spieler um 1 nach unten gesetzt. Dies reicht aus, damit der Spieler durch diese Tiles fallen kann.
```gdscript
func _input(event: InputEvent):
	if(event.is_action_pressed("move_down") && is_on_floor()):
		position.y += 1
```
<img width="231" height="118" alt="onewaytiles" src="https://github.com/user-attachments/assets/df826c84-a90d-495d-9006-5e78cdf266e4" />


#### Fallen
In OOP Level 1 gibt es zwei Arten von Fallen.
`ErrorTrap`:
Ein Bildschirm an der Decke lässt eine Fehlermeldung nach unten fallen, wenn sich ein Spieler in der nähe aufhält. Eine Area2D erkennt einen Spieler
in der Nähe. Das daraus resultierende Signal führt dazu, dass die Fehlermeldung sichbar wird und durch die Funktion `fall()` der Fehler herabstürzt.
Der Fehler besitzt eine Hitbox, um Schaden zuzufügen.
```gdscript
func fall():
	current_speed = speed
	await get_tree().create_timer(5).timeout
	queue_free()
```
`JavaTrap`:
Eine Java-Tasse verursacht bei Berührung Schaden. Dies wird durch eine simple Hitbox umgesetzt.

#### Bossraum
Am Ende der Level befindet sich der Bossraum. Dort befinden sich bewegende Plattformen, welche an ein Spiel erinnern sollen, das im Praktikum von
OOP programmiert wird. Diese Platformen Funktionieren wie die restlichen One-Way-Tiles. Zudem besitzt der Bossraum einen anderen Hintergrund.

Autor: Jonas Holzem

---

### MATH Level
Ähnlich wie in OOP Level wurden die Level mit `TileMapLayer` erstellt. Der Hintergrund der Szene wird über ein sich wiederholendes `ParallaxBackground` mit vier `ParallaxLayer` versehen um eine gewisse Tiefe zu erzeugen.

Der Parallax-Effekt ist eine Technik, mit der eine 2D-Spielwelt mehr Tiefe bekommt.
Dabei bewegen sich Hintergrund-Ebenen langsamer als Vordergrund-Ebenen, wenn sich die Kamera / der Spieler bewegt.

Neben der `TileMapLayer`-Node gibt es noch weitere:
- `Path1, Path2, Path3`: Diese setzen unterschiedliche Wege während des Spiels frei
- `Enemy_Defeat_Gate & Enemy_Boss_Gate:` Sind TileMapLayer welche den Weg durch Collision für den Spieler versperren und erst bei bestimmten Handlungen deaktiviert werden

#### Fallen:
Im Math Level kann der Spieler herunterfallen und Schaden nehmen. Er wird dann auf eine gesetzte Position zurückteleportiert.
```
func _on_fall_damage_body_entered(body: Node2D) -> void:
	(...)
	body.call_deferred("set_global_position", Vector2(650, 560))
```

Das ganze wird durch einer `Area2D` getriggert und beim Kontakt ein on_body_entered ausgelöst welches den Spieler zurückteleportiert und Schaden zuweist.

Ebenfalls befindet sich in Math Level One ein „Fallenbereich“, bei dem der Spieler eine Matheaufgabe lösen muss, um den richtigen Weg zu finden.
Der Spieler sieht eine Frage und drei Antwortmöglichkeiten. Jede Antwort entspricht einer Öffnung („Loch“), in die man springen kann.
```
var tasks = [
	{"question": "What is 43 + 17 - 8?", "solution": 52},
	{"question": "What is 12 + 9?", "solution": 21},
	{"question": "What is 30 - 6 + 4?", "solution": 28}
]
```
<img width="950" height="510" alt="image" src="https://github.com/user-attachments/assets/ceaef4e2-6411-4575-8865-505e563b2a81" />

- **Richtige Antwort:** Spieler landet auf dem richtigen Pfad und darf weiterlaufen
- **Falsche Antwort:** Spieler wird zurück teleportiert und erhält Schaden

#### Aufbau:
Das Script erwartet folgende Elemente in der Szene:
- `math_question`: Label für die aktuelle Frage
- `answer1–3`: Labels für die Antwortmöglichkeiten
- `Area2D_Answer1–3`: Trigger, die den Spieler beim Hineinspringen erkennen
- `Path1–3`: Pfade/Plattformen, von denen nur der richtige aktiv ist
- `teleport_target`: Marker2D Position zum Zurücksetzen

#### Frage + Antwort generieren:

```
func setup_question():
	var task = tasks.pick_random()
	question_label.text = task.question

	var answers = generate_answers(task.solution)

	for i in range(3):
		answer_labels[i].text = str(answers[i])

	activate_correct_path(answers, task.solution)
```

Zusätzlich zur richtigen Antwort werden auch zwei falsche Antworten erstellt:
```
func generate_answers(correct: int) -> Array:
	var answers = [correct]

	while answers.size() < 3:
		var fake = correct + randi_range(-10, 10)
		if fake != correct and fake not in answers:
			answers.append(fake)

	answers.shuffle()
	return answers
```

Nur eine Öffnung soll korrekt sein. Deshalb wird:
- der richtige Path sichtbar & kollidierbar gemacht
- bei falschen Antworten bleibt die jeweilige Area aktiv (Strafe)

```
func activate_correct_path(answers: Array, correct: int):
	for i in range(3):
		var is_correct = answers[i] == correct

		# Path
		paths[i].visible = is_correct
		paths[i].collision_enabled = is_correct

		# Answer-Area
		answer_areas[i].monitoring = not is_correct
		answer_areas[i].monitorable = not is_correct
```

Autor: Dennis Strutmann

---

#### Mathe Level 2
Das zweite Level orientiert sich visuell an Level 1. Der Fokus wird hierbei auf Jump n run Elemente gelegt, welche für eine erhöhte Schwierigkeit sorgen sollen, ohne dabei unfair oder unmöglich auf den Spieler zu wirken.

Autor: Jonas Holzem