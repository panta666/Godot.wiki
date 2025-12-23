### Entwicklung und Export

Diese Seite erklärt, wie das Spiel gebaut und exportiert wird.

---

[English Version](Development-and-Export-EN)

#### Export-Prozess
Das Projekt ist für den Export für Windows, Linux und MacOS konfiguriert.
1. Öffnen Sie das **Export**-Menü in Godot (`Projekt -> Exportieren`).
2. Wählen Sie das gewünschte Preset aus (Windows, Linux oder MacOS).
3. Stellen Sie sicher, dass die Verzeichnisstruktur unter `export/` existiert.

#### CI/CD mit GitHub Actions
Wir verwenden GitHub Actions, um unsere Builds zu automatisieren.
- **Workflows**: Befinden sich in `.github/workflows/`.
- **build_debug.yml**: Erstellt bei jedem Push in den Haupt-Branch einen Debug-Build.
- **build_release.yml**: Kann manuell für Produktions-Builds ausgelöst werden.

#### Verzeichnisstruktur für den Export:
- `export/Linux/`
- `export/Windows/`
- `export/MacOS/`
Jedes Verzeichnis enthält eine `.gitkeep`-Datei, um sicherzustellen, dass der Ordner auch dann verfolgt wird, wenn er leer ist.
