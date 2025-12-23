### Shop-System

Das Shop-System ermöglicht es Spielern, in der Realwelt und Traumwelt gesammelte Münzen auszugeben, um permanente Upgrades für den Traumwelt-Spieler zu erwerben.

---

[English Version](Shop-System-EN)

### Shop-Struktur (`shop.gd`)

Ein Shop ist ein Objekt in der Welt, mit dem Spieler interagieren können. Er besteht aus:
- **`Interactable`**: Eine `Area2D`, die den Spieler erkennt und die Interaktionsaufforderung anzeigt ("um den Shop zu öffnen").
- **`ShopUI`**: Ein `CanvasLayer`, das die grafische Oberfläche zum Durchsuchen und Kaufen von Gegenständen bereitstellt.

#### Shop-Freischaltung
Shops sind nicht immer verfügbar. Sie prüfen über den `SaveManager`, ob sie aktiv sein sollten:
```gdscript
interactable.is_interactable = SaveManager.is_shop_unlocked()
```

---

### Shop-UI & Kauflogik (`shop_ui.gd`)

Das `ShopUI` verwaltet die Anzeige von Gegenständen mithilfe von `ShopData`-Ressourcen.

#### Filtern gekaufter Gegenstände
Der Shop blendet automatisch Gegenstände aus, die der Spieler bereits gekauft hat, indem er die `player_stats` im `SaveManager` prüft:
```gdscript
func update_shop_items() -> void:
    shop.shop_items = shop.shop_items.filter(func(item: ShopData) -> bool:
        var key = item.powerup_name
        return not SaveManager.save_data["player_stats"].get(key, false)
    )
```

#### Der Kaufprozess
1. **Validierung**: Prüft, ob der Spieler genug "Realwelt"-Münzen hat.
2. **Bestätigung**: Zeigt ein Popup an, um versehentliche Käufe zu verhindern.
3. **Ausführung**:
    - Zieht Münzen über `GlobalScript.decrease_realworld_coins()` ab.
    - Aktualisiert `SaveManager.save_data["player_stats"]` mit dem neuen Fähigkeits-Flag.
    - Speichert den Spielzustand auf die Festplatte.
    - Entfernt den Gegenstand aus der aktuellen Shop-Ansicht.

---

### Verfügbare Upgrades

Upgrades sind im Verzeichnis `shop_items/` als Ressourcen gespeichert. Standard-Upgrades umfassen:
- **Dash**: Schaltet die Hochgeschwindigkeits-Dash-Fähigkeit frei.
- **Doppelsprung**: Ermöglicht einen zweiten Sprung in der Luft.
- **Fernkampfangriff**: Schaltet die Fähigkeit frei, Projektile (Feuerbälle) abzufeuern.
- **Erhöhung Fernkampfangriff**: Fügt dem Projektilsystem weitere Ladungen hinzu.
- **Ducken (Crouching)**: Schaltet die Fähigkeit frei, sich zu ducken und durch kleine Lücken zu bewegen.

---

### Wirtschaftliche Integration
Während Münzen in einzelnen Leveln (Traumwelt) gesammelt werden können, werden sie in einem zentralen "Realwelt"-Münzzähler zusammengefasst, wenn ein Level abgeschlossen oder ein Boss besiegt wurde. Dieser Gesamtstand wird vom Shop für Transaktionen verwendet und schlägt so die Brücke für den Fortschritt zwischen den beiden Welten.
