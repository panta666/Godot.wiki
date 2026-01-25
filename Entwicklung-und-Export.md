### Entwicklung und Export

Diese Seite erklärt, wie das Spiel gebaut und exportiert wird.

---

[English Version](Development-and-Export-EN)

# Projektmanagement & Workflow

Die Organisation des Projekts folgte agilen Prinzipien, um die Zusammenarbeit im Team effizient zu gestalten und die Code-Qualität hochzuhalten.

## Git & Version Control Strategie

Wir haben einen strikten **Feature-Branch-Workflow** verwendet, um Konflikte zu minimieren:

1. **Main Branch:** Enthält nur stabilen, präsentierbaren Code (Production Ready).

2. **Develop Branch:** Der Integrations-Branch für neue Features.

3. **Feature Branches:** Jeder Task (z.B. `feature/jump-mechanic` oder `fix/save-bug`) wurde in einem eigenen Branch bearbeitet.

### Pull Requests & Code Review

Direkte Pushes auf `main` waren verboten. Änderungen mussten über **Pull Requests (PRs)** eingereicht werden.

* **Konfliktlösung:** Um die Stabilität des Codes zu gewährleisten und komplexe Überschneidungen sicher zu handhaben, wurde das **Lösen von Merge-Konflikten** zentral von dem Git-Verantwortlichen übernommen.

* **Merge:** Die Zusammenführung erfolgte nach Prüfung der Konflikte und Code-Qualität meist durch den Git-Verantwortlichen.

## CI/CD & Build-Pipeline

Um "Entwicklung und Export" zu automatisieren, setzen wir GitHub Actions ein. Diese erstellen bei Änderungen automatisch spielbare Artefakte für **Windows, Linux und macOS**.

* **Debug-Builds (`develop`):**
  Der Workflow `.github/workflows/build_debug.yml` wird auf dem `develop`-Branch getriggert. Er baut eine Debug-Version des Spiels, die für internes Testing und Fehlersuche genutzt wird.

* **Release-Builds (`main`):**
  Der Workflow `.github/workflows/build_release.yml` läuft auf dem `main`-Branch. Dieser erstellt die optimierten Release-Versionen für die Abgabe und Präsentation.

## Qualitätssicherung & Test-Strategie (GUT)

Im Rahmen der Qualitätssicherung wurde der Einsatz des **GUT (Godot Unit Test)** Frameworks intensiv evaluiert und beforscht.

* **Forschung & Setup:** Die technische Integration wurde erfolgreich getestet. Ein entsprechender Workflow (`.github/workflows/pr_tests.yml`) und Beispieltests liegen im Branch `tests` für zukünftige Entwicklungen bereit.

* **Entscheidung gegen strikte Tests:**
  Für den Scope und die Zeitrahmen dieses Semesterprojekts wurde entschieden, automatisierte Tests nicht als blocker für Merges zu erzwingen, da der Aufwand für die Wartung der Tests bei sich schnell ändernden Gameplay-Mechaniken unverhältnismäßig hoch war.

* **Status:** Die Branch Protection Rule existiert, wurde aber bewusst deaktiviert, um eine agile Entwicklung nicht durch Wartungsaufwand an der Test-Suite auszubremsen.

## Projektsteuerung

* **Wöchentliche Sprints:** Vorstellung des aktuellen Stands in wöchentlichen Meetings.

* **Issue Tracking:** Aufgaben und Bugs wurden über GitHub Issues verwaltet, priorisiert und zugewiesen.

* **Organisation:** Vorbereitung der Issue-Listen und Moderation der Meetings lagen in der Verantwortung der Git-Verantwortlichen.

#### Verzeichnisstruktur für den Export:
- `export/Linux/`
- `export/Windows/`
- `export/MacOS/`
Jedes Verzeichnis enthält eine `.gitkeep`-Datei, um sicherzustellen, dass der Ordner auch dann verfolgt wird, wenn er leer ist.

Author: Sebastian Rindfleisch
