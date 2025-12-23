### Quest-System

Das Quest-System in unserem Projekt ist darauf ausgelegt, den Spieler durch die Geschichte und die Ziele zu führen. Es nutzt einen zentralen Manager, benutzerdefinierte Ressourcen und flächenbasierte Trigger.

---

[English Version](Quest-System-EN)

### Quest-Ressourcen (`QuestData`)

Quests sind als `QuestData`-Ressourcen definiert (befinden sich in `quests/`). Dies ermöglicht eine einfache Erstellung und Änderung von Quest-Details direkt im Godot-Inspector.

**Wichtige Eigenschaften:**
- **`id`**: Eindeutiger Identifikator für die Quest.
- **`title`**: Der Anzeigename der Quest, der im HUD angezeigt wird.
- **`description`**: Eine kurze Zusammenfassung des Ziels.
- **`target_scene`**: Der Name der Szene, in der sich das Ziel befindet.
- **`target_node_path`**: Der spezifische Node in der Zielszene, den der Spieler erreichen muss.

---

### Quest-Manager (`quest_manager.gd`)

Ein einfaches Singleton (`QuestManager`), das den Zustand der aktuell aktiven Quest hält.

```gdscript
var current_quest: QuestData

func set_quest(quest: QuestData) -> void:
	current_quest = quest
	emit_signal("quest_changed", quest)
```

---

### Quest-Trigger (`quest_trigger.gd`)

Quests werden normalerweise durch das Betreten eines bestimmten Bereichs in der Hubwelt aktiviert. Das `QuestTrigger`-Skript übernimmt:
1. **Aktivierung**: Setzt die aktive Quest im `QuestManager`.
2. **Persistenz**: Informiert den `SaveManager`, dass die Quest ausgelöst wurde, um eine erneute Aktivierung zu verhindern.
3. **Zwischensequenzen**: Kann den Spieler einfrieren und automatisch eine **Dialogic**-Timeline starten.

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
1. Der Spieler betritt einen `QuestTrigger`.
2. Der `QuestManager` wird aktualisiert und das `QuestHUD` erscheint.
3. Der `QuestArrow` zeigt den Weg zum Ziel.
4. Der Spieler erreicht das Ziel (Distanz < `min_distance`).
5. Der `QuestArrow` ruft `_complete_quest()` auf, wodurch das HUD geleert und der Pfeil entfernt wird.
