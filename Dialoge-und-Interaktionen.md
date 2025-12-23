### Interaktionen und Dialoge

Unser Projekt verfügt über ein robustes System zur Interaktion mit der Welt und NPCs, das für das Storytelling in das **Dialogic**-Addon integriert ist.

---

[English Version](Dialogue-and-Interactions-EN)

### Das Interaktionssystem

Interaktionen werden von zwei Hauptkomponenten verwaltet: `Interactable` (das Ziel) und `InteractingComponent` (das Werkzeug des Spielers).

#### 1. Interactable (`interactable.gd`)
Eine `Area2D`, die auf Objekten wie NPCs, Türen oder Shops platziert wird. Sie definiert:
- **`interact_name`**: Der im UI angezeigte Text (z.B. "um zu sprechen", "um sich zu setzen").
- **`interact`**: Eine `Callable`-Funktion, die ausgeführt wird, wenn der Spieler interagiert.

#### 2. InteractingComponent (`interacting_component.gd`)
Diese Komponente ist am Spieler befestigt und:
- Erkennt nahegelegene `Interactable`-Bereiche.
- Sortiert sie nach Entfernung, um das nächste Ziel zu finden.
- Verwaltet die **Interaktions-UI** (Tastensymbol und Beschriftung).
- Hört auf die Eingabe "interact" (Standardtaste 'E').

---

### NPC-System (`npc.gd`)

NPCs sind spezialisierte Interaktionsobjekte mit eigenen Verhaltensweisen und Dialoglogik.

#### NPC-Verhaltensweisen
NPCs können mit verschiedenen Bewegungstypen konfiguriert werden:
- **IDLE_TURN**: Ändert gelegentlich die Blickrichtung.
- **RANDOM_WALK**: Bewegt sich zu zufälligen Positionen in der Nähe.
- **PATROL**: Folgt einem vordefinierten `Path2D`.

#### Dialog-Integration
Wenn ein Spieler mit einem NPC interagiert:
1. Der Spieler wird auf `is_busy` gesetzt und `can_move = false`.
2. Der NPC wendet sich dem Spieler zu.
3. `Dialogic.start(timeline_path)` wird aufgerufen, um das Gespräch zu beginnen.
4. Das System wartet auf das Signal `timeline_ended`, um die Kontrolle an den Spieler zurückzugeben.

---

### Dialogic-Konfiguration

Wir verwenden **Dialogic** für alle textbasierten Interaktionen.
- **Timelines**: Befinden sich im Verzeichnis `dialog/` (z.B. `home_timeline.dtl`).
- **Charaktere**: Definiert in `dialog/characters/` (z.B. `dahm.dch`). Jeder Charakter kann mehrere Porträts und benutzerdefinierte Stile haben.
- **Benutzerdefinierte Stile**: Die Datei `plattformer_style.tres` sorgt für ein einheitliches Erscheinungsbild der Dialogboxen in beiden Welten.

---

### Interaktionsbeispiele

| Objekt | Interaktionsergebnis |
| :--- | :--- |
| **NPC** | Startet eine Dialogic-Timeline. |
| **Stuhl** | Spieler spielt eine "Sitzen"-Animation ab und wechselt in den Zustand `sitting`. |
| **Shop** | Öffnet die Shop-UI. |
| **Tür** | Löst einen Szenenübergang mit einem Shader-Effekt aus. |
| **Quest-Trigger** | Startet automatisch einen Dialog und weist eine Quest zu. |
