# Benutzeroberfläche und HUD

Das Spiel nutzt verschiedene UI-Ebenen, um dem Spieler Zustand, Gesundheit und Fortschritt mitzuteilen. Diese sind in allgemeine Menüs und welt-spezifische HUDs unterteilt.

---

[English Version](UI-and-HUD-EN)

## Globale UI-Elemente

### 1. Hauptmenü (`main_menu.gd`)
Der Einstiegspunkt des Spiels. Es verwaltet:
- **Neues Spiel starten**: Setzt den `SaveManager` zurück und lädt das Tutorial-Level.
- **Fortsetzen**: Lädt die zuletzt gespeicherte Szene aus dem `SaveManager`.
- **Optionen**: Direkter Zugriff auf Audio- und Videoeinstellungen.

### 2. ESC-Menü (`esc_menu.gd`)
Fast jederzeit zugänglich (außer während Zwischensequenzen oder beim Einkaufen).
- **Mobiltelefon-Animation**: Beim Öffnen in der Realwelt spielt der Spielercharakter eine "Handy"-Animation ab.
- **Fortsetzen/Optionen/Beenden**: Standard-Menüfunktionen.
- **Audio-Slider**: Direkt mit dem `SaveManager` verknüpft, um Lautstärkepegel zu aktualisieren und zu speichern.

### Menü-System & Einstellungen (Options)

Das Einstellungsmenü ist modular aufgebaut und trennt strikt zwischen visuellen (`video_options_container.gd`) und auditiven (`options_container.gd`) Konfigurationen.

### Audio-Optionen (`options_container.gd`)

Der `OptionsContainer` verwaltet die Lautstärke-Mischung des Spiels. Er fungiert als Brücke zwischen der Benutzeroberfläche (Slider, Checkboxen), dem Godot `AudioServer` und dem `SaveManager`.

#### Features & Architektur

**Bus-System**: Steuert separat **Master**, **Music** und **SFX**.

**UI-Elemente**:
* **Slider (`HSlider`)**: Ermöglichen eine stufenlose Anpassung der Lautstärke für jeden Kanal (Master, Music, SFX).

* **Mute-Checkboxen (`CheckBox`)**: Jeder Kanal verfügt über eine dedizierte Checkbox, um ihn sofort stummzuschalten, ohne den Slider-Wert zu verlieren.

**Immediate Feedback**: Änderungen an Slidern (`value_changed`) werden direkt auf den `AudioServer` angewendet, damit der Spieler sofort hört, wie laut es ist.

**Smart Saving (Performance)**: Um Schreibzugriffe auf die Festplatte zu minimieren, wird der neue Wert erst im SaveManager gespeichert, wenn der Spieler den Slider loslässt (drag_ended), statt bei jedem Frame der Bewegung.

**Code-Auszug (Smart Saving)**:
```gdscript
# Speichert erst, wenn die Interaktion beendet ist
func _on_master_volume_drag_ended(_value_changed: bool) -> void:
    SaveManager.update_bus_volume(MASTER_BUS, master_volume.value)

# Wendet Lautstärke sofort an (Feedback)
func _on_master_volume_value_changed(value: float) -> void:
    AudioServer.set_bus_volume_db(MASTER_BUS, value)
```

### Video- & Gameplay-Optionen (`video_options_container.gd`)

Dieser Container verwaltet die Grafikeinstellungen und globale Spielhilfen.

#### Features

**Auflösung**: Liest verfügbare Auflösungen dynamisch aus `GlobalScript.resolutions` und füllt ein `OptionButton` Dropdown.

**Fenstermodus**: Ermöglicht das Umschalten zwischen "Windowed" und "Fullscreen" mittels `DisplayServer`.

Tutorial-System: Eine Checkbox steuert die globale Variable `GlobalScript.tutorial_on`. Diese Einstellung wird sofort an alle aktiven `key_visuals` (Hinweispfeile) im Spiel propagiert.

Code-Auszug (Auflösungs-Logik):
```gdscript
func update_Resolution_Button_value():
    # Ermittelt die aktuelle Fenstergröße und wählt den passenden Index im Dropdown
    var window_size_string = str(get_window().size.x, "x", get_window().size.y)
    var resolution_index = GlobalScript.resolutions.keys().find(window_size_string)
    resolution_button.selected = resolution_index

func _on_check_box_toggled(toggled_on: bool) -> void:
    if (toggled_on): 
        DisplayServer.window_set_mode(DisplayServer.WINDOW_MODE_FULLSCREEN)
    else:
        DisplayServer.window_set_mode(DisplayServer.WINDOW_MODE_WINDOWED)
```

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

### 2. Tutorial & Interaction Hints (`blinking.gd`)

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

Author: Sebastian Rindfleisch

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

---

#### HudKeyFragments
Dieses HUD-element besitzt die Besonderheit, dass es erst sichtbar wird, wenn der Dialog an der Bosstür ausgelöst wird. Über das Signal
`key_collected` wird die Funktion `update_keys` aufgerufen, welche die Anzahl der Keys verändert.
```gdscript
func update_keys(value: int):
	keys = value
	key_label.text = "Keys: " + str(value) + "/4"
```
Author: Jonas Holzem