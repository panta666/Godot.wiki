### Kern-Spielmechaniken

Diese Seite beschreibt die zugrunde liegenden Systeme, die das Spiel funktionieren lassen.

[English Version](Game-Mechanics-EN)

#### Bewegung (Traumwelt)
Der Spieler verfügt über mehrere fortgeschrittene Bewegungsoptionen:
- **Doppelsprung**: Ermöglicht einen zweiten Sprung in der Luft.
- **Dash**: Ein kurzer Geschwindigkeitsschub.
- **Coyote Time**: Eine Kulanzzeit zum Springen, nachdem man von einer Plattform gefallen ist.

---

#### Währungssystem
Das Spiel verwendet ein duales Münzsystem:
1. **Traumwelt-Münzen**: In den Leveln gesammelt, gespeichert pro Klassenzimmer in `global.gd`.
2. **Realwelt-Münzen**: Die persistente Währung, die im Shop verwendet wird.
Wenn ein Traumwelt-Level abgeschlossen ist, werden seine Münzen dem Realwelt-Gesamtstand hinzugefügt.

---

#### Quest-System
Quests sind als `Resource`-Dateien in `quests/` definiert. Sie verfolgen den Fortschritt durch Szenenübergänge und Interaktionen.
- `QuestData`: Basis-Ressource für alle Quests.
- Das Auslösen einer Quest speichert deren ID im `SaveManager`.
<img width="275" height="215" alt="image" src="https://github.com/user-attachments/assets/d663050c-ed31-4606-bae7-cad9edd9548e" />
<img width="193" height="120" alt="image" src="https://github.com/user-attachments/assets/132782ff-b034-4ac4-a037-fe6d8262f069" />

Autor: Dennis Strutmann

---

#### Persistenz (`SaveManager`)
Der `SaveManager` stellt sicher, dass der Spielfortschritt über Sitzungen hinweg erhalten bleibt.
- **Dateipfad**: `user://game_save.dat`
- **Gespeicherte Daten**: Münzen, freigeschaltete Level, Spieler-Upgrades und Audio-Einstellungen.
