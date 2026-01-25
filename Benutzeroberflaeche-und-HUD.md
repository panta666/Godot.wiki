### Benutzeroberfläche und HUD

Das Spiel nutzt verschiedene UI-Ebenen, um dem Spieler Zustand, Gesundheit und Fortschritt mitzuteilen. Diese sind in allgemeine Menüs und welt-spezifische HUDs unterteilt.

---

[English Version](UI-and-HUD-EN)

### Globale UI-Elemente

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

### Realwelt-HUD

Aktiv in der Hubwelt, konzentriert auf Quests und Wirtschaft.
- **`HudCoin`**: Zeigt die insgesamt für Einkäufe verfügbaren "Realwelt"-Münzen an.
- **`QuestHUD`**: Zeigt das aktuelle Quest-Ziel an.
- **`QuestArrow`**: Eine Führung in der Welt, die zum nächsten Ziel zeigt.

---

### Traumwelt-HUD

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
