### Quest-System

Das Quest-System in unserem Projekt ist darauf ausgelegt, den Spieler durch die Geschichte und die Ziele zu führen. Es nutzt einen zentralen Manager, benutzerdefinierte Ressourcen und flächenbasierte Trigger.

[English Version](Quest-System-EN)

---

### Grundprinzip

Das Quest-System besteht aus 4 Hauptteilen:

1. **QuestData (`QuestData`)**  
   Enthält alle Informationen einer Quest (Titel, Beschreibung, Zielort).

2. **QuestManager (`quest_manager.gd`)**  
   Verwaltet die aktuell aktive Quest und reagiert auf Dialogic-Signale.

3. **QuestTrigger (`quest_trigger.gd`)**  
   Startet eine Quest beim Betreten eines bestimmten Bereichs (Area2D).

4. **QuestHUD + QuestArrow (`quest_hud.gd`, `quest_arrow.gd`)**  
   Zeigt Questinfos im HUD an und führt den Spieler zum Ziel.


---

### Quest-Ressourcen (`QuestData`)

Quests sind als `QuestData`-Ressourcen definiert (befinden sich in `quests/`). Dies ermöglicht eine einfache Erstellung und Änderung von Quest-Details direkt im Godot-Inspector.

**Wichtige Eigenschaften:**
- **`id`**: Eindeutiger Identifikator für die Quest.
- **`title`**: Der Anzeigename der Quest, der im HUD angezeigt wird.
- **`description`**: Eine kurze Zusammenfassung des Ziels.
- **`target_scene`**: Der Name der Szene, in der sich das Ziel befindet.
- **`target_node_path`**: Der spezifische Node in der Zielszene, den der Spieler erreichen muss.
- ** `dialog_signal`**: Ein Signal damit der `Quest_Manager` weiß, dass die Quest über ein Dialog gestartet wird.

---

### Quest-Manager (`quest_manager.gd`)

Der (`QuestManager`) ist ein Autoload/Singleton und das zentrale Herzstück des Quest-Systems.

### Aufgaben des QuestManager:
- speichert die aktuelle Quest (current_quest)
- sendet ein Signal, sobald eine Quest startet oder endet
- lädt beim Start automatisch alle Quest-Ressourcen
- reagiert auf Dialogic signal_event, um Quests story-basiert zu triggern
- speichert Fortschritt dauerhaft über den SaveManager
- kann Szenen verändern (z.B. Türen sperren, NPCs verschieben, Highlights aktivieren)

```gdscript
var current_quest: QuestData

func set_quest(quest: QuestData) -> void:
	current_quest = quest
	emit_signal("quest_changed", quest)
```
### Quest-Signal Aktualisierung:
Der Manager nutzt ein Signal, das vom HUD und QuestArrow verwendet wird: `signal quest_changed(quest: QuestData)`

Wenn `current_quest` geändert wird, wird dieses Signal ausgelöst:
```
func set_quest(quest: QuestData) -> void:
	current_quest = quest
	emit_signal("quest_changed", quest)

func clear_quest() -> void:
	current_quest = null
	emit_signal("quest_changed", null)
```

### Quest starten `trigger_quest()`
Eine Quest kann durch QuestTrigger(Area2D) oder durch ein Dialogic Signal `dialog_signal` gestartet werden
```
func trigger_quest(quest: QuestData):
	if SaveManager.get_quest_already_triggered(quest.id):
		return

	print("[QuestManager] Quest getriggert:", quest.id)
	set_quest(quest)
	SaveManager.set_quest_triggered(quest.id)

	# Wendet die Szeneeffekte an (z.B. Tür lock/unlock)
	_apply_scene_effects_for_completed_quest(quest)
```

---

### Quest-Trigger (`quest_trigger.gd`)

QuestTrigger sind `Area2D-Zonen` in der Hubwelt, die beim Betreten durch den Spieler eine Quest starten.
1. **Aktivierung**: Setzt die aktive Quest im `QuestManager`.
2. **Persistenz**: Informiert den `SaveManager`, dass die Quest ausgelöst wurde, um eine erneute Aktivierung zu verhindern.
3. **Zwischensequenzen**: Kann den Spieler einfrieren und automatisch eine **Dialogic**-Timeline starten.

```
func _on_body_entered(body):
	if not (body is PlayerRealworld):
		return

	if trigger_once and already_triggered:
		return

	already_triggered = true

	if quest:
		QuestManager.trigger_quest(quest)

	if body.has_method("cutscene_start"):
		body.cutscene_start()

	if auto_start_dialog != "":
		Dialogic.start(auto_start_dialog)
```

---

### Quest-HUD & Führung

Der Spieler wird durch zwei UI-Komponenten geführt:

#### 1. Quest-HUD (`quest_hud.gd`)
Ein einfaches Overlay, das den aktuellen Quest-Titel und die Beschreibung anzeigt. Es hört auf das Signal `quest_changed` vom `QuestManager`, um seinen Inhalt und seine Sichtbarkeit zu aktualisieren.

#### 2. Quest-Pfeil (`quest_arrow.gd`)
Ein dynamischer 2D-Pfeil, der in Richtung des Quest-Ziels zeigt.
- **Dynamisches Feedback**: Ändert die Farbe von Grün (nah) zu Rot (fern) und pulsiert, um Aufmerksamkeit zu erregen.
- **Szenen-bewusst**: Nur sichtbar, wenn sich der Spieler in der richtigen Szene (`target_scene`) befindet.
- **Abschluss**: Wenn der Spieler den `target_node_path` erreicht, löst der Pfeil einen Abschluss-Effekt aus und löscht die Quest.

---

### Logikfluss: Abschluss einer Quest
1. Spieler betritt einen QuestTrigger
2. `QuestManager.trigger_quest()` startet die Quest
3. `quest_changed` Signal wird ausgesendet
4. QuestHUD zeigt Titel und Beschreibung
5. QuestArrow sucht das Ziel in der aktuellen Szene
6. Spieler bewegt sich Richtung Ziel
7. Spieler erreicht Ziel (`Distanz < min_distance`)
8. QuestArrow führt `_complete_quest()` aus
9. Quest wird gelöscht (`QuestManager.clear_quest()`)

---

#### Wie füge ich eine Quest ins System hinzu?
1. Im Ordner res://resources/quests/ eine neue QuestData Ressource erstellen:
<img width="269" height="216" alt="image" src="https://github.com/user-attachments/assets/7567513d-8504-4fe9-9eb0-dc932980283c" />

2. Anschließend füllt man die QuestData mit relevanten Informationen zur Quest:
- **`id`**: Eindeutiger Identifikator für die Quest.
- **`title`**: Der Anzeigename der Quest, der im HUD angezeigt wird.
- **`description`**: Eine kurze Zusammenfassung des Ziels.
- **`target_scene`**: Der Name der Szene, in der sich das Ziel befindet.
- **`target_node_path`**: Der spezifische Node in der Zielszene, den der Spieler erreichen muss.
- ** `dialog_signal`**: Ein Signal damit der `Quest_Manager` weiß, dass die Quest über ein Dialog gestartet wird.

Durch **`target_scene`** und **`target_node_path`** weiß der **`Quest_Arrow`** wo die Quest beendet werden kann. 

3. In der **`func _apply_scene_effects_for_completed_quest(quest: QuestData) -> void:`** wird dann der Inhalt und Szenenänderungen verändert   
**Beispiel Code-Snippet der Quest 6:**  
```
"6":
			#Shop freischalten in Realworld
			SaveManager.unlock_shop()
			SaveManager.save_game()
			
			var prof_node = get_tree().current_scene.get_node_or_null("BlinkingProf")
			if prof_node:
				prof_node.visible = false
				SaveManager.add_scene_effect(scene_name, "BlinkingProf", "visible", false)
				
			var shop_node = get_tree().current_scene.get_node_or_null("BlinkingShop")
			if shop_node:
				shop_node.visible = true
				SaveManager.add_scene_effect(scene_name, "BlinkingShop", "visible", true)
				
			# NPC2 Timeline ändern
			var npc2_node = get_tree().current_scene.get_node_or_null("NPC2")
			if npc2_node and npc2_node.npc_data:
				npc2_node.npc_data.dialog_timeline_path = "res://src/features/dialogue/dahm_timeline_four.dtl"
				SaveManager.add_scene_effect(get_tree().current_scene.name, "NPC2", "dialog_timeline_path", npc2_node.npc_data.dialog_timeline_path)
		
			# NPC2 aktualisieren, falls Methode vorhanden
			if npc2_node.has_method("apply_npc_data"):
				npc2_node.apply_npc_data()
```  
In diesem Code-Snippet wird nachdem die Quest 6 getriggert wird, der Shop freigeschaltet und persistent gespeichert sodass es `unlocked` bleibt nach einem Neustart.  
Zudem werden die `Blinking.tscn` vom Professor entfernt und auf dem Shop angezeigt damit der Spieler sieht, wo es als nächstes hin geht.  
Zuletzt wird vom NPC (Professor Dahm) der Dialog geändert, sodass ein neuer Dialog entsteht beim erneuten ansprechen.  

4. Wenn man die Quests nicht über Area2D, sondern über Dialog triggert, muss man in der **`QuestData`** das ** `dialog_signal`** nutzen und diesen String in den Dialog als Ereignis hinzufügen:
<img width="128" height="92" alt="image" src="https://github.com/user-attachments/assets/e6656210-630f-4f43-8738-a77a071934c3" />


Autor: Dennis Strutmann
