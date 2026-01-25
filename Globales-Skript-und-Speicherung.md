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

# Speichern, Laden & Einstellungen

Das Persistenz-System ist eine der kritischsten Komponenten für die User Experience (UX), da es den Fortschritt sichert und individuelle Anpassungen ermöglicht.

## SaveManager (`src/core/save_manager.gd`)

Der `SaveManager` fungiert als zentrale Schnittstelle für alle permanenten Daten. Er ist als Autoload (Singleton) implementiert, um von überall im Spiel erreichbar zu sein.

### Datenstruktur
Die Daten werden in einem Dictionary `save_data` gehalten. Besonders hervorzuheben ist die verschachtelte Struktur für den Spielstatus und die Inventarverwaltung von Münzen pro Level.

1.  **game_progress:** Speichert die aktuelle Szene (`current_scene_path`), freigeschaltete Türen/Level und den Status von Quests.
    * *Besonderheit Coins:* Coins werden nicht als einfache Summe, sondern pro Level (`oop_level_one`, `math_level_one`) gespeichert, um den Sammelstatus einzelner Münzen persistent zu machen.
2.  **audio_settings:** Speichert Lautstärke und Mute-Status für Master, Music und SFX.
3.  **player_stats:** Hält freigeschaltete Fähigkeiten (`double_jump`, `dash`) als Booleans.

```gdscript
var save_data = {
    "game_progress": {
        "current_scene_path": "MainMenu",
        "coins": {
            "realworld": 0,
            "oop_level_one": [], # Speichert IDs der gesammelten Münzen
            "math_level_one": [],
        },
        "unlocked_levels": {0:1},
        # ...
    },
    "audio_settings": { ... },
    "player_stats": { ... }
}
```

### Technische Umsetzung & Validierung (`validate_data`)
Das Speichern erfolgt über JSON-Serialisierung in `user://game_save.dat`. Um die Integrität der Daten zu gewährleisten (z.B. bei Updates oder Engine-Eigenheiten), nutzt der `SaveManager` eine robuste Validierungslogik:

* **Rekursiver Abgleich:** Geladene Daten werden rekursiv mit `DEFAULT_VALUES` verglichen. Fehlende Keys (z.B. durch neue Features) werden automatisch ergänzt ("Zukunftssicherheit").
* **JSON-Key Fix:** Da JSON Dictionary-Keys technisch nur als Strings speichern kann (z.B. `"1": true`), Godot aber oft Integer-Keys verwendet, erkennt und repariert der Algorithmus diese Diskrepanz, indem er numerische Keys im `game_progress` zurück zu `int` konvertiert.
* **Type Safety (Float vs. Int):** JSON interpretiert Zahlen oft pauschal als `float`. Das Skript prüft gegen die Defaults und castet Werte bei Bedarf explizit zurück zu `int`, um Typfehler im Gameplay-Code zu verhindern.

```gdscript
func validate_data(target: Dictionary, defaults: Dictionary) -> void:
    # Fix: JSON speichert Keys immer als Strings. 
    # Wir konvertieren numerische Strings (z.B. "0") zurück zu Ints (0).
    for d_key in defaults.keys():
        if d_key is int:
            var s_key = str(d_key)
            if target.has(s_key) and not target.has(d_key):
                target[d_key] = target[s_key]
                target.erase(s_key)

    # Rekursive Prüfung aller Keys
    for key in defaults:
        if not target.has(key):
            # Ergänze fehlende Keys aus den Defaults (Zukunftssicherheit)
            target[key] = defaults[key]
        
        # Typ-Sicherheit: Erzwinge Int, wenn JSON Float geliefert hat
        elif typeof(defaults[key]) == TYPE_INT and typeof(target[key]) == TYPE_FLOAT:
            target[key] = int(target[key])
```

### Settings Management
Audio-Einstellungen werden beim Start durch `apply_audio_settings()` direkt auf den `AudioServer` angewendet. Dabei werden die gespeicherten dB-Werte (`set_bus_volume_db`) und der Mute-Status (`set_bus_mute`) für alle Busse gesetzt.

## Audio Architektur (`src/core/music_manager.gd` & Sound)

Das Audio-System trennt strikt zwischen **Hintergrundmusik (BGM)** und **Soundeffekten (SFX)**, um eine dynamische Mischung zu ermöglichen.

### Music Manager (Singleton)
Ein dedizierter Controller steuert die Hintergrundmusik über Szenenwechsel hinweg.

* **Enum-Basiert:** Nutzung eines `MusicType` Enums (`MENU`, `HUB`, `OOP`, `MATHE`) zur typsicheren Auswahl von Tracks.
* **Zustandsverwaltung:** Die Funktion `playMusic(music_type)` prüft, ob der angeforderte Track bereits läuft. Ist dies der Fall, wird der Neustart unterbunden, um Unterbrechungen im Musikfluss zu vermeiden.
* **Routing:** Der Player ist fest auf den Audio-Bus "Music" geroutet.

```gdscript
func playMusic(music_type: MusicType):
    if music_type == MusicType.NONE:
        stop_music()
        return

    # Verhindert Neustart des Tracks, wenn er schon läuft
    if isPlaying(music_type):
        return

    music_player.stream = TRACKS[music_type]
    music_player.play()
```

### SFX Implementierung
* **Lokalisierung:** Nutzung von `AudioStreamPlayer2D` Nodes für räumlichen Klang (z.B. Gegnergeräusche, Türen), die nur in Nähe der Quelle hörbar sind.
* **Variation:** Um auditive Repetition ("Maschinengewehr-Effekt") zu vermeiden, nutzen viele Skripte (wie Player-Footsteps oder Gegner-Attacken) Arrays von Sound-Samples, aus denen zufällig gewählt wird.

```gdscript
func play_sound(soundtype: Enemysound.soundtype):
    # Zufällige Auswahl eines Schrittgeräuschs aus dem Array
    if soundtype == Enemysound.soundtype.WALK:
        self.stream = sounds[soundtype][randi_range(0, 1)]
    self.play()
```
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

Author: Sebastian Rindfleisch
