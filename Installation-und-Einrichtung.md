### Installation und Einrichtung

Folgen Sie diesen Schritten, um die Entwicklungsumgebung für dieses Projekt einzurichten.

### Gebautes Artefakt zum dirket spielen

- Im Actions Tag den letzten release build auswählen: https://github.com/panta666/Godot/actions
- Bei den Artifacts das passende Betriebssystem auswählen
- Entpacken
- Losspielen

[English Version](Installation-and-Setup-EN)

#### 1. Godot herunterladen
- Besuchen Sie die [Godot Engine Webseite](https://godotengine.org/download/).
- Laden Sie die Standardversion (nicht .NET) für Ihr Betriebssystem herunter.
- Dieses Projekt wurde mit Godot 4.x erstellt.

#### 2. Repository klonen
- Klonen Sie das Projekt auf Ihren lokalen Rechner:
  ```bash
  [git clone https://github.com/panta666/Godot.git](git clone https://github.com/panta666/Godot.git)
  ```

#### 3. Projekt öffnen
- Starten Sie die Godot Engine.
- Klicken Sie auf **Importieren** und navigieren Sie zum Projektordner.
- Wählen Sie die Datei `project.godot` aus und klicken Sie auf **Öffnen**.

#### 4. Projektstruktur
- `src/`: Enthält alle Grundfunktionalitäten des Spiels.
- `export/`: Ordner in dem regulär die spielbaren Dateien für die OS kommen.
- `assets/`: Texturen, Audio und andere Rohdaten.
- `addons/`: Drittanbieter-Plugins wie Dialogic.
- `resources`: Enthält benutzerdefinierte Datensätze (.tres) für Spielinhalte wie Quests, Items und NPC-Konfigurationen.