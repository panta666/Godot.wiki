### Kern-Komponenten

Um eine saubere und modulare Codebasis zu erhalten, verwenden wir wiederverwendbare Komponenten für gängige Spiellogik wie Gesundheit, Schaden und visuelle Effekte.

---

[English Version](Core-Components-EN)

### Gesundheits-Komponente (`health.gd`)

Ein spezialisierter Node, der die HP für Spieler und Gegner verwaltet.
- **Signale**: `health_changed`, `max_health_changed` und `health_depleted`.
- **Funktionen**:
    - **Unsterblichkeit (Immortality)**: Ein Boolean-Flag, um eine Gesundheitsreduzierung zu verhindern.
    - **Temporäre Unsterblichkeit**: Eine Funktion, die Unverwundbarkeit für eine bestimmte Dauer gewährt (unter Verwendung eines internen `Timer`).
    - **Clamping**: Stellt automatisch sicher, dass die Gesundheit zwischen `0` und `max_health` bleibt.

---

### Kampf-Komponenten

#### 1. Hitbox (`hitbox.gd`)
Eine `Area2D`, die die "Quelle" eines Angriffs darstellt.
- **Schadenswert**: Speichert, wie viel Schaden verursacht werden soll.
- **Gruppenerkennung**: Prüft normalerweise auf `HurtBox`-Bereiche in spezifischen Gruppen (z.B. "player" oder "enemy").

#### 2. Hurtbox (`hurtbox.gd`)
Eine `Area2D`, die den "Empfänger" eines Angriffs darstellt.
- **Gesundheitsverbindung**: Verknüpft mit einer `Health`-Komponente.
- **Schadensverarbeitung**: Wenn eine `Hitbox` eintritt, berechnet die `HurtBox` den Schaden und wendet ihn auf den verknüpften `Health`-Node an. Sie sendet auch ein `received_damage`-Signal mit der Position des Angreifers für Knockback-Berechnungen.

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

### Interaktionskomponenten der Welt

#### 1. Tür (`door.gd`)
Handhabt Übergänge zwischen verschiedenen Räumen oder Welten.
- **Shader-Übergang**: Verwendet einen Circle-Mask-Shader (`door_transition.gdshader`), um beim Eintreten auszublenden (Iris-Out).
- **Sperrlogik**: Kann standardmäßig gesperrt sein und erfordert, dass eine bestimmte `door_id` im `SaveManager` auf `true` gesetzt ist.

#### 2. Münzen (`coin.gd`)
Sammelbare Gegenstände in der Traumwelt.
- **Eindeutige Identifizierung**: Jede Münze hat einen eindeutigen Namen.
- **Persistenz**: Vor dem Spawnen prüft eine Münze `SaveManager.coin_is_collected()`, um sicherzustellen, dass sie nicht erneut erscheint, wenn sie bereits gesammelt wurde.
