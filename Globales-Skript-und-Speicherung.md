### Globales Skript (`global.gd`)

Das `Global`-Skript ist ein **Autoload (Singleton)**, das als zentrales Rückgrat des Projekts fungiert. Es koordiniert Szenenübergänge, das Spawnen von Spielern und überbrückt die Kommunikation zwischen der Spiellogik und der Persistenzschicht.

---

[English Version](Global-Script-and-Persistence-EN)

### Kernaufgaben

#### 1. Szenen- & Spieler-Management
Das Global-Skript verwaltet den Lebenszyklus des Spielercharakters und Szenenwechsel.
- **Dynamisches Spawnen**: `spawn_player()` lädt `player_realworld.tscn` und fügt es dem aktuellen Szenen-Node hinzu.
- **Szenen-Persistenz**: Es verwaltet `current_scene`, `previous_scene` und `next_scene`, um komplexe Übergänge zu handhaben.
- **Rekursive Suche**: Verwendet `_find_animated_sprite()`, um Animations-Nodes innerhalb der Spieler-Hierarchie sicher zu lokalisieren und sicherzustellen, dass Standardanimationen nach dem Laden einer Szene korrekt abgespielt werden.

#### 2. Signalgesteuerte Architektur
Um eine Entkopplung zu gewährleisten, verwendet das Global-Skript Signale, auf die UI-Komponenten (wie das HUD) hören:
- `coin_collected(level_name, total_coins)`
- `realworld_coins_update(value)`
- `tutorial_toggled(is_enabled)`

#### 3. Wirtschaftssystem
Es verfolgt die Münzstände für beide Welten in einem einheitlichen Dictionary:
```gdscript
var coins = {"realworld": 0, "oop_level_one": [], "oop_level_two":[]}
```
- **Realwelt**: Einzelne Ganzzahl, die die Währung darstellt.
- **Traumwelt**: Arrays mit Namen gesammelter Münzen, um ein doppeltes Sammeln im selben Level zu verhindern.

---

### Persistenzschicht (`SaveManager.gd`)

Der `SaveManager` kümmert sich um die Low-Level-Datenoperationen und stellt sicher, dass der Fortschritt in `user://game_save.dat` gespeichert wird.

#### Datenstruktur:
Das `save_data`-Dictionary ist in drei Hauptkategorien unterteilt:
1. **`game_progress`**: Szenenpfade, gesammelte Münzen, aktive Quests und freigeschaltete Türen.
2. **`audio_settings`**: Lautstärkepegel und Stummschaltungsstatus für Master-, Musik- und SFX-Busse.
3. **`player_stats`**: Boolean-Flags für freigeschaltete Fähigkeiten (Dash, Doppelsprung, etc.).

#### Hauptmerkmale:
- **Datenvalidierung**: Die Funktion `validate_data()` vergleicht die geladene Speicherdatei rekursiv mit `default_values`. Wenn Schlüssel fehlen (aufgrund eines Updates), werden sie automatisch mit Standardwerten gefüllt, und Typkonflikte (wie Float zu Int) werden korrigiert.
- **Audio-Anwendung**: `apply_audio_settings()` bildet Dictionary-Werte beim Start direkt auf die `AudioServer`-Busse ab.
- **Automatisches Speichern**: Die meisten Setter (wie `set_quest_triggered` oder `unlock_door`) lösen automatisch einen `save_game()`-Aufruf aus, um Datenverlust zu minimieren.

---

### Logikfluss-Beispiel: Kauf eines Upgrades

1. **Spieler** interagiert mit einem Shop in der Realwelt.
2. **Global** ruft `decrease_realworld_coins(price)` auf.
3. **Global** informiert den **SaveManager** über den neuen Münzstand.
4. **SaveManager** setzt ein Fähigkeits-Flag in `player_stats` (z.B. `dash = true`) und speichert auf die Festplatte.
5. Beim nächsten Start einer **Traumwelt**-Szene liest der **Traumwelt-Spieler** `SaveManager.save_data["player_stats"]["dash"]` und ruft `activate_dash()` auf.

---

### Systemintegrationstabelle

| Funktion | Datei | Beschreibung |
| :--- | :--- | :--- |
| `change_scene()` | `global.gd` | Bereinigt die alte Szene, lädt die neue und verschiebt den Spieler. |
| `save_coin()` | `save_manager.gd` | Fügt einen Münznamen der Liste eines Levels hinzu und speichert. |
| `load_game()` | `save_manager.gd` | Liest JSON von der Festplatte und führt es mit den aktuellen `save_data` zusammen. |
| `update_bus_volume()` | `save_manager.gd` | Aktualisiert die Audio-Einstellungen und speichert sie sofort. |
