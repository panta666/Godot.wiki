### Gegner-Übersicht

In unserem Projekt basieren alle Gegner auf einer Basis namens **Generic Enemy** (Generischer Gegner). Diese Struktur ermöglicht ein modulares Design, bei dem Kernverhalten wie Bewegung, Spielererkennung und Gesundheitsverwaltung zentral gesteuert werden, während spezifische Gegnertypen (Boss, Ente, Käfer) ihre eigenen einzigartigen Angriffe und visuellen Merkmale definieren.

---

[English Version](Enemies-EN)

### Generischer Gegner (`Generic_Enemy.tscn`)

Der `Generic_Enemy` ist die Basisvorlage. Er verwendet die Klasse `Enemy`, die in `scripts/generic_enemy.gd` definiert ist.

#### Schlüsselkomponenten:
- **`CharacterBody2D`**: Verarbeitet physische Bewegung und Kollisionen.
- **`Health`**: Ein Komponenten-Node, der die HP des Gegners verwaltet.
- **`HurtBox`**: Erkennt Schaden vom Spieler (Layer 32, Mask 16).
- **`HitBox`**: Fügt dem Spieler bei Nahkampfangriffen Schaden zu (Layer 12, Mask 13).
- **`Vision RayCasts`**: `Vision_Front` und `Vision_Back` zur Erkennung des Spielers in Reichweite.
- **`RayCasts für Navigation`**: `RaycastDownRight` und `RayCastRight`, um zu verhindern, dass der Gegner von Kanten stürzt oder gegen Wände läuft.
- **`Tracking_Box`**: Eine `Area2D`, die Spieler in einem größeren Radius erkennt, um die Verfolgung auszulösen.

#### Bewegung & Navigation:
Der Gegner patrouilliert standardmäßig und nutzt Raycasts, um auf Plattformen zu bleiben.
```gdscript
func _handle_navigation() -> void:
	if not ray_down.is_colliding() or ray_forward.is_colliding():
		_flip_direction()

func _flip_direction() -> void:
	direction *= -1
	transform.x = Vector2(direction * abs(scale.x), 0)
```

#### Spielererkennung & Verfolgung:
Die Erkennung erfolgt über Vision-Raycasts und eine flächenbasierte Tracking-Box.
```gdscript
func _detect_player() -> bool:
	if vision_front.is_colliding():
		var collider = vision_front.get_collider()
		if collider and collider.is_in_group("player"):
			player = collider
			return true
	# ... prüft auch vision_back und tracking_box
	return false

func _handle_player_logic() -> void:
	if _detect_player():
		is_walking = true
		sprite.play("walk")
		# Bestimmen, ob der Spieler in Reichweite für einen Angriff ist
		var dist = global_position.distance_to(player.global_position)
		if dist < ATTACK_RANGE:
			is_walking = false
			_start_attack()
```

---

### Spezifische Gegnertypen

Alle spezifischen Gegner erben von `Generic_Enemy.tscn`, überschreiben jedoch ihre Arrays **Attacks** (Nahkampf) und **Range Attacks** (Fernkampf) mit spezifischen `Attack`- oder `Range_Attack`-Ressourcen.

#### 1. Der Käfer (Bug - Nahkampfspezialist)
Der Käfer ist ein bodengebundener Gegner, der sich auf Nahkampfhiebe konzentriert.
- **Wichtige Variablen**: Hohe Geschwindigkeit, um Lücken zu schließen.
- **Angriffe**: Verwendet typischerweise `Attack`-Ressourcen.
- **Bewegung**: Standard-Patrouille und Verfolgung.

#### 2. Die Ente (Duck - Fernkampfspezialist)
Die Ente hält Abstand und feuert Projektile ab.
- **Wichtige Variablen**: Höhere `ATTACK_RANGE_FAR` (166.0), um Distanz zu wahren.
- **Angriffe**: Verwendet `Range_Attack`-Ressourcen, um Projektile zu erzeugen.
- **Angriffslogik**: Instanziiert eine Projektil-Szene und setzt deren Richtung.
```gdscript
func _spawn_projectile(attack: Range_Attack) -> void:
	var proj = projectile_scene.instantiate()
	get_parent().add_child(proj)
	proj.global_position = global_position
	# Logik zum Zielen auf den Spieler oder Nutzung der aktuellen Richtung
	proj.set_direction(direction) 
```

#### 3. Der Boss
Der Boss ist eine größere Version des generischen Gegners mit Mehrphasen-Logik.
- **Besondere Merkmale**: Verwendet spezialisierte Gesundheitsbalken und hohe Schadenswerte.
- **Persistenz**: Der Tod des Bosses löst oft `SaveManager.save_coins_for_level()` aus.

---

### Wichtige Variablen & Konstanten

| Variable | Typ | Beschreibung |
| :--- | :--- | :--- |
| `SPEED` | `const` | Patrouillen-Geschwindigkeit (Standard: 50.0). |
| `DASH_SPEED` | `const` | Verfolgungs-/Angriffsgeschwindigkeit (Standard: 300.0). |
| `ATTACK_RANGE` | `const` | Allgemeine Reichweite zur Einleitung der Angriffslogik (260.0). |
| `is_stunned` | `bool` | Verhindert Bewegung/Angriffe bei Schadenserhalt. |
| `attack_allowed` | `bool` | Gesteuert durch den `Attack_Cooldown`-Timer (2.0s). |

#### Kern-Zustandsfunktionen:
- `_physics_process(delta)`: Verwaltet Gravitation und Bewegung.
- `_on_hurt_box_received_damage(damage, pos)`: Berechnet Knockback-Richtung und löst die `flash`-Animation aus.
- `_start_attack()`: Wählt zufällig einen Angriff aus den Arrays `attacks` oder `range_attacks` aus.
- `_on_health_depleted()`: Bereinigt den Gegner und erzeugt Effekte.
