### Shop-System

Das Shop-System ermöglicht es Spielern, in der Realwelt und Traumwelt gesammelte Münzen auszugeben, um permanente Upgrades für den Traumwelt-Spieler zu erwerben.

[English Version](Shop-System-EN)

---

### Überblick: Komponenten

Das Shop-System besteht aus drei Kernbestandteilen:
1. **Shop-Objekt (`shop.gd`)**  
   Interaktives Objekt in der Welt, das den Shop öffnen/schließen kann.
2. **Shop-Items als Resource (`shop_data.gd`)**  
   Jedes kaufbare Upgrade ist als `ShopData` definiert (Name, Preis, Icon, Beschreibung, PowerUp-Key).
3. **ShopUI (`shop_ui.gd`)**  
   Grafische Oberfläche zum Durchblättern und Kaufen von Items inkl. Bestätigungs-Popup.

--- 

### Shop-Struktur (`shop.gd`)

Ein Shop ist ein Objekt in der Welt, mit dem Spieler interagieren können. Er besteht aus:
- **`Interactable`**: Eine `Area2D`, die den Spieler erkennt und die Interaktionsaufforderung anzeigt ("um den Shop zu öffnen").
- **`ShopUI`**: Ein `CanvasLayer`, das die grafische Oberfläche zum Durchsuchen und Kaufen von Gegenständen bereitstellt.

#### Shop-Freischaltung
Shops sind nicht immer verfügbar. Sie prüfen über den `SaveManager`, ob sie aktiv sein sollten:
```gdscript
interactable.is_interactable = SaveManager.is_shop_unlocked()
```

#### Das Shop Objekt:
`Shop` ist das interaktive Weltobjekt. Es:
- verknüpft Interaktion mit dem Spieler
- verhindert Öffnen, falls der Shop noch gesperrt ist
- setzt den Spieler in den „Shop-Zustand“ (Movement/Interaktion aus)
- öffnet/schließt das UI inkl. Übergangsanimation

#### Öffnen/Schließen Interaktion:
```
func _on_interact() -> void:
	if not SaveManager.is_shop_unlocked():
		return
	
	var player = GlobalScript.player
	if not player:
		return

	if not player.is_shopping:
		player.open_shop()
		interactable.is_interactable = false

		shop_ui.open_shop_ui()
		get_node("ShopUI/AnimationPlayer").play("transition_in")
	else:
		player.close_shop()
		interactable.is_interactable = true

		get_node("ShopUI/AnimationPlayer").play("transition_out")
```
Der Player nutzt dabei sein eigenes State-System (`open_shop() / close_shop()`), damit keine Bewegung während des Einkaufs möglich ist.

---

### Shop-Item als Ressource (`shop_data.gd`):
Items sind als `ShopData` Resources gespeichert, `resources/shop_items/`  
<img width="282" height="359" alt="image" src="https://github.com/user-attachments/assets/410f793f-b86e-473f-b7b0-5c150faa5313" />  

```
extends Resource
class_name ShopData

@export var item_name: String
@export var texture: Texture2D
@export var price: int
@export var description: String
@export var powerup_name: String   # z.B. "double_jump", "dash", "range_attack"
```
`powerup_name` ist der Schlüssel, der im `SaveManager` unter `player_stats` gespeichert wird.
Damit erkennt das Spiel dauerhaft, ob ein Upgrade bereits gekauft wurde.

---

### Shop-UI & Kauflogik (`shop_ui.gd`)

Das ShopUI ist zuständig für:
- Item-Anzeige (Icon, Name, Beschreibung)
- Navigation (Prev/Next)
- Kaufbutton + Kauf-Validierung
- Bestätigungs-Popup (AcceptDialog)
- Ausblenden bereits gekaufter Items

#### Filtern gekaufter Gegenstände
Der Shop blendet automatisch Gegenstände aus, die der Spieler bereits gekauft hat, indem er die `player_stats` im `SaveManager` prüft:
```gdscript
func update_shop_items() -> void:
    shop.shop_items = shop.shop_items.filter(func(item: ShopData) -> bool:
        var key = item.powerup_name
        return not SaveManager.save_data["player_stats"].get(key, false)
    )
```
**Vorteil:** Spieler sieht nur noch wirklich relevante Items.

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
- **Heilung**: Schaltet die Fähigkeit zum Heilen frei. Man aktiviert diese mit der Taste `V` und muss diese für einige Sekunden **gedrückt halten**.
- **Erhöhung Heilung**: Fügt dem Heilungssystem eine weitere Ladung hinzu.

---

### Wirtschaftliche Integration
Während Münzen in einzelnen Leveln (Traumwelt) gesammelt werden können, werden sie in einem zentralen "Realwelt"-Münzzähler zusammengefasst, wenn ein Level abgeschlossen oder ein Boss besiegt wurde. Dieser Gesamtstand wird vom Shop für Transaktionen verwendet und schlägt so die Brücke für den Fortschritt zwischen den beiden Welten.

Autor: Dennis Strutmann
