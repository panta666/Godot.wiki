# Benutzeroberfläche und HUD

Das Spiel nutzt verschiedene UI-Ebenen, um dem Spieler Zustand, Gesundheit und Fortschritt mitzuteilen. Diese sind in allgemeine Menüs und welt-spezifische HUDs unterteilt.

---

[English Version](UI-and-HUD-EN)

## Globale UI-Elemente

#### 1. Hauptmenü (`main_menu.gd`)
Der Einstiegspunkt des Spiels. Es verwaltet:
- **Neues Spiel starten**: Setzt den `SaveManager` zurück und lädt das Tutorial-Level.
- **Fortsetzen**: Lädt die zuletzt gespeicherte Szene aus dem `SaveManager`.
- **Optionen**: Direkter Zugriff auf Audio- und Videoeinstellungen.

#### 2. ESC-Menü (`esc_menu.gd`)
Fast jederzeit zugänglich (außer während Zwischensequenzen oder beim Einkaufen).
- **Mobiltelefon-Animation**: Beim Öffnen in der Realwelt spielt der Spielercharakter eine "Handy"-Animation ab.
- **Fortsetzen/Optionen/Beenden**: Standard-Menüfunktionen.
- **Audio-Slider**: Direkt mit dem `SaveManager` verknüpft, um Lautstärkepegel zu aktualisieren und zu speichern.

---

## Realwelt-HUD

Aktiv in der Hubwelt, konzentriert auf Quests und Wirtschaft.
- **`HudCoin`**: Zeigt die insgesamt für Einkäufe verfügbaren "Realwelt"-Münzen an.
- **`QuestHUD`**: Zeigt das aktuelle Quest-Ziel an.
- **`QuestArrow`**: Eine Führung in der Welt, die zum nächsten Ziel zeigt.

### 1. The Hint Arrow (Quest Direction)

* **Szene:** `src/shared/ui/quest_arrow.tscn`
* **Funktionsweise:** Der Pfeil berechnet den Vektor zwischen dem Spieler und dem aktuellen Ziel (z.B. nächster NPC oder Ausgang). Er rotiert um den Spieler herum und zeigt in Richtung des Ziels.
* **Integration:** Wird über den `QuestManager` gesteuert, sobald ein neues Ziel aktiv ist.

### 2. Tutorial & Interaction Hints (`key_visuals.tscn`)

Ein flexibles, wiederverwendbares System, um Objekte in der Welt hervorzuheben oder Input-Prompts anzuzeigen.

* **Funktionsweise:**
    Eine Node2D-Szene, die als Kind-Objekt zu jedem beliebigen Node (z.B. NPCs, Türen, interactables) hinzugefügt werden kann.
* **Visualisierung:**
    Nutzt ein `Sprite2D` mit Shader-Material, um Aufmerksamkeit zu erregen (Blinken).
    * **Modi:** Kann zwischen verschiedenen Icons umgeschaltet werden (per `@export_enum` im Editor):
        * `Kreis`: Für generelle Points of Interest.
        * `Pfeil`: Um auf spezifische Richtungen oder Objekte zu deuten.
* **Settings-Integration:**
    Das System respektiert die globale Einstellung für Tutorials. Wenn der Spieler in den Optionen "Tutorials" deaktiviert, blenden sich alle diese Hinweise automatisch aus.

**Code-Beispiel (Global Signal Connection):**
```gdscript
func _ready() -> void:
    # Initialer Status basierend auf Global Settings
    enable_tutorial(GlobalScript.tutorial_on)
    
    # Lauscht auf Änderungen in den Settings (Runtime-Update)
    GlobalScript.tutorial_toggled.connect(set_blinking_on)
    
    # Lädt die im Editor gewählte Textur (Kreis oder Pfeil)
    var current_texture = load(possible_types[chosen_type])
    sprite_2d.texture = current_texture
```
---

## Traumwelt-HUD

Aktiv in den Plattform-Leveln, konzentriert auf Kampf und Überleben.
- **`HealthWave`**: Ein Gesundheitsbalken im Flüssigkeitsstil, der die verbleibenden HP des Spielers visuell darstellt.
- **`RangeAttackCharges`**: Zeigt die Anzahl der verfügbaren Feuerball-Ladungen und deren Aufladefortschritt an.
- **`HudCoinDreamworld`**: Zeigt die *innerhalb des aktuellen Levels* gesammelten Münzen an.
- **`HudKeyFragments`**: Zeigt die *innerhalb des aktuellen Levels* gesammelten Schlüssel an.

---

### UI-Implementierungsdetails

#### Responsive Layouts
Die meisten UI-Elemente verwenden Godots **Control**-Nodes mit Ankern und Containern (HBox/VBox), um sicherzustellen, dass sie bei verschiedenen Auflösungen (von 800x600 bis 4K) korrekt skalieren.

#### Audio-Feedback
Buttons und Slider sind oft so konfiguriert, dass sie Soundeffekte über den `MusicManager` oder `AudioServer` abspielen, was ein taktiles Feedback für UI-Interaktionen bietet.

#### Animationen
Wir nutzen den `AnimationPlayer`-Node intensiv für UI-Übergänge (z.B. Einblenden des Shops, Erscheinen des Death Screens). Dies ermöglicht polierte, nicht-instantanierte Übergänge, die sich wie Teil der Spielewelt anfühlen.
