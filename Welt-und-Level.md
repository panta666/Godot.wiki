### Welt und Level

Das Spiel ist in zwei Hauptebenen unterteilt: die **Realwelt** und die **Traumwelt**.

---

[English Version](World-and-Levels-EN)

### Die Realwelt (Hubwelt)

Die Realwelt ist eine Top-Down-Umgebung, in der sich die Geschichte entfaltet. Sie dient als Hub des Spiels für Erkundung, NPC-Interaktion und Fortschritt.
- **Klassenzimmer**: Hauptknotenpunkte für Dialoge und den Eintritt in die Traumwelt.
- **Flure**: Übergangszonen, die Räume verbinden.
- **Zuhause**: Der persönliche Bereich des Spielers und Start der Reise.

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

### OOP Level
Die Level für OOP wurden mit TileMapLayern erstellt. Es gibt drei Grundlegende Layer:
- `TileMapLayer`: Dekorationsobjekte
- `Collisions`: Alle Tiles mit denen man kollidieren kann, also der Hauptbestandteil der Spielwelt
- `Background`: Der Hintergrund des Levels

Zudem gibt es nach eine Layer `Ladder` für Leitern. Die Logik hierfür findet sich im `Player_Dreamworld`. Bei Kollision mit einer Leiter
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