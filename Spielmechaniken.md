### Kern-Spielmechaniken

Diese Seite beschreibt die zugrunde liegenden Systeme, die das Spiel funktionieren lassen.

[English Version](Game-Mechanics-EN)

#### Bewegung (Traumwelt)
Der Spieler verfügt über mehrere fortgeschrittene Bewegungsoptionen:
- **Doppelsprung**: Ermöglicht einen zweiten Sprung in der Luft.
- **Dash**: Ein kurzer Geschwindigkeitsschub.
- **Coyote Time**: Eine Kulanzzeit zum Springen, nachdem man von einer Plattform gefallen ist.

#### Währungssystem
Das Spiel verwendet ein duales Münzsystem:
1. **Traumwelt-Münzen**: In den Leveln gesammelt, gespeichert pro Klassenzimmer in `global.gd`.
2. **Realwelt-Münzen**: Die persistente Währung, die im Shop verwendet wird.
Wenn ein Traumwelt-Level abgeschlossen ist, werden seine Münzen dem Realwelt-Gesamtstand hinzugefügt.

#### Quest-System
Quests sind als `Resource`-Dateien in `quests/` definiert. Sie verfolgen den Fortschritt durch Szenenübergänge und Interaktionen.
- `QuestData`: Basis-Ressource für alle Quests.
- Das Auslösen einer Quest speichert deren ID im `SaveManager`.

#### Persistenz (`SaveManager`)
Der `SaveManager` stellt sicher, dass der Spielfortschritt über Sitzungen hinweg erhalten bleibt.
- **Dateipfad**: `user://game_save.dat`
- **Gespeicherte Daten**: Münzen, freigeschaltete Level, Spieler-Upgrades und Audio-Einstellungen.
