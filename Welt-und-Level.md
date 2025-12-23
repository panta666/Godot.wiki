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
