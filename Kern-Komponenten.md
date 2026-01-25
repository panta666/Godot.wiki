### Kern-Komponenten

Um eine saubere und modulare Codebasis zu erhalten, verwenden wir wiederverwendbare Komponenten für gängige Spiellogik wie Gesundheit, Schaden und visuelle Effekte.

---

[English Version](Core-Components-EN)

### Gesundheits-Komponente (`health.gd`)

Ein spezialisierter Node, der die HP für Spieler und Gegner verwaltet. Er hat Signale dafür wenn die Lebenspunkte sich verändern ('health_changed`) oder das Leben auf oder unter 0 sinkt (`health_depleted`). D

---

### Kampf-Komponenten

#### 1. Hitbox (`hitbox.gd`)
Eine `Area2D`, die die "Quelle" eines Angriffs darstellt. Sie speichert wie viel Schaden der Angriff macht.

#### 2. Hurtbox (`hurtbox.gd`)
Eine `Area2D`, die den "Empfänger" eines Angriffs darstellt. Diese hat eine Verbindung zum Health Node und wird genutzt um den eingehenden Schaden zu berechnen. Hier wird auch ein Signal ausgelöst, welches die Position des Angreifers sowie den Schaden beinhaltet. Außerdem beinhaltet sie die zugehörige Gruppe ("player oder "enemy") welche wichtig ist um das Knockback vom Player und der Gegner zu berechnen.

---

### Visuelle Effekt-Komponenten

#### 1. Blink Overlay (`blink_overlay.gd`)
Wird für Szenenübergänge und "Aufwach"-Effekte verwendet.
- Verwendet einen **Shader** (`blink_overlay.gdshader`), um einen Augenschließ-/Öffnungseffekt zu erzeugen.
- Koordiniert mit `GlobalScript`, um die Szene in der Mitte der Animation zu wechseln.

#### 2. Death Screen (`death_screen.gd`)
Ein `CanvasLayer`, der erscheint, wenn die Gesundheit des Spielers Null erreicht. Er verwaltet die "Game Over"-UI und ermöglicht das Respawning oder die Rückkehr zum Hub.

#### 3. Hit-Flash-Shader
Viele Entitäten (Spieler, Gegner) verwenden eine `FlashAnimation` (`AnimationPlayer`), die einen Shader-Parameter `flash_value` umschaltet. Dies erzeugt ein kurzes weißes oder rotes Aufblinken bei Schadenserhalt und gibt sofortiges visuelles Feedback.

---

### Interaktionskomponenten der Realwelt

#### 1. Tür (`door.gd`)
Handhabt Übergänge zwischen verschiedenen Räumen oder Welten.
- **Shader-Übergang**: Verwendet einen Circle-Mask-Shader (`door_transition.gdshader`), um beim Eintreten auszublenden (Iris-Out).
- **Sperrlogik**: Kann standardmäßig gesperrt sein und erfordert, dass eine bestimmte `door_id` im `SaveManager` auf `true` gesetzt ist.

### Interaktionskomponenten der Traumwelt

#### 1. Münzen (`coin.gd`)
Sammelbare Gegenstände in der Traumwelt.
- **Eindeutige Identifizierung**: Jede Münze hat einen eindeutigen Namen.
- **Persistenz**: Vor dem Spawnen prüft eine Münze `SaveManager.coin_is_collected()`, um sicherzustellen, dass sie nicht erneut erscheint, wenn sie bereits gesammelt wurde.

#### 2. Tür zum Bossraum (`boss_door.gd`)
Tür, welche den Eingang zum Bossraum versperrt. Es werden Schlüssel benötigt, um diese zu öffnen.
`var is_open = false`speichert den Zustand der Tür.
Durch die Funktion `open_door()` kann die Tür geöffnet werden. Dazu wird das Sprite ausgeblendet und die Kollision entfernt.
```gdscript
func open_door():
	is_open = true
	sprite_2d.visible = false
	$CollisionShape2D.queue_free()
```


