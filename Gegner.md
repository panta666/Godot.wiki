### Gegner-Übersicht

In unserem Projekt basieren alle Gegner auf einer Basis namens **Generic Enemy** (Generischer Gegner). Diese Struktur ermöglicht ein modulares Design, bei dem Kernverhalten wie Bewegung, Spielererkennung und Gesundheitsverwaltung zentral gesteuert werden, während spezifische Gegnertypen (Boss, Ente, Käfer) ihre eigenen einzigartigen Angriffe und visuellen Merkmale definieren.

---

[English Version](Enemies-EN)

### Generischer Gegner (`Generic_Enemy.tscn`)

Der `Generic_Enemy` ist die Basisvorlage. Er verwendet die Klasse `Enemy`, die in `scripts/generic_enemy.gd` definiert ist.

#### Konfigurationsvariablen
- **`attacks: Array[Attack]`**: Array der Nahkampfangriffe des Gegner
- **`range_attacks: Array[Range_Attack]`**: Array der Fernangriffe des Gegners
- **`health_bar_position: Vector2`**: Position der Lebensanzeige relativ zum Gegner
- **`SPEED`**: Normale Laufgeschwindigkeit
- **`DASH_SPEED`**: Dash-Geschwindigkeit
- **`STUN_TIME`**: Zeit die der Gegner handlungsunfähig nach einem Treffer des Spielers ist
- **`ATTACK_RANGE_FAR`**: Ab welcher Distanz der Gegner Fernangriffe startet
- **`ATTACK_RANGE_NEAR`**: Ab welcher Distanz der Gegner Nahkampfangriffe startet

#### Schlüsselkomponenten:
- **`CharacterBody2D`**: Verarbeitet physische Bewegung und Kollisionen.
- **`Health`**: Ein Komponenten-Node, der die HP des Gegners verwaltet.
- **`HurtBox`**: Erkennt Schaden vom Spieler (Layer 32, Mask 16).
- **`HitBox`**: Fügt dem Spieler bei Nahkampfangriffen Schaden zu (Layer 12, Mask 13).
- **`Vision RayCasts`**: `Vision_Front` und `Vision_Back` zur Erkennung des Spielers in Reichweite.
- **`RayCasts für Navigation`**: `RaycastDownRight` und `RayCastRight`, um zu verhindern, dass der Gegner von Kanten stürzt oder gegen Wände läuft.
- **`Tracking_Box`**: Eine `Area2D`, die Spieler in einem größeren Radius erkennt, um über die direkte Erkennung hinaus zu gewärleisten, dass der Spieler noch vom Gegner erkannt wird, auch wenn er aus dem direkten Sichtfeld (Vision Raycasts) verschwunden ist. Wenn der Spieler springt oder auf einer Platform über oder unter dem Gegner ist, so greift der Gegner nicht an und hat keine aktive Verfolgung mehr

#### Kern-Zustandsfunktionen:
- `_physics_process(delta)`: Verwaltet Gravitation und Bewegung.
- `_on_hurt_box_received_damage(damage, pos)`: Berechnet Knockback-Richtung und löst die `flash`-Animation aus.
- `_start_attack()`: Wählt zufällig einen Angriff aus den Arrays `attacks` oder `range_attacks` aus.
- `_on_health_depleted()`: Bereinigt den Gegner und erzeugt Effekte.

#### Bewegung & Navigation:
Der Gegner patrouilliert standardmäßig und nutzt Raycasts, um auf Plattformen zu bleiben. Es wird beim Erkennen einer Wand oder einer Kante die ganze Szene, nicht nur der Sprite, gedreht. Dadurch werden alle Komponenten inklusive Sprite gespiegelt.
```gdscript
func _handle_navigation() -> void:
	if not ray_down.is_colliding() or ray_forward.is_colliding():
		_flip_direction()

func _flip_direction() -> void:
	direction *= -1
	transform.x = Vector2(direction * abs(scale.x), 0)
```
Hier ist die grundsätzlichste Bewegung. Befindet sich der Gegner nicht auf dem Boden, wird die Graviation angewendet. Ist er auf dem Boden, wird die Ausrichtung ggf. korrigiert, aufgrund von Spielerbewegung oder Hindernissen. Am Ende wird die Bewegung nach vorne (positive x-Richtung relativ zum Gegner) gesetzt
```gdscript
func _apply_gravity(delta: float) -> void:
	if not is_on_floor():
		velocity += get_gravity() * delta

func _process_movement() -> void:
	if not is_on_floor() or is_stunned:
		return

	if not is_attacking:
		_handle_navigation()
		_handle_player_logic()

	velocity.x = _get_horizontal_speed()
```
Das Dashing funktioniert im wesentlichen mit einer Variable: `is_dashing`. Diese ist vom Typ bool. Beim Anfang eines Dash wird sie auf True gesetzt. Solange sie True ist, kann kein neuer Dash begonnen werden. Viele andere Funktionen, wie das Player-Tracking und Angreifen sind dann auch ausgesetzt. Eine Komponente namens `Dash-Timer` startet. Ist dieser beendet, wird `is_dashing` wieder auf False gesetzt. 
```gdscript
func _start_dash() -> void:
	if is_dashing:
		return
	is_dashing = true
	dashing_timer.start()
```
Eine Dash-Geschwindigkeit `DASH_SPEED` wird während is_dashing True ist genutzt, statt der normalen Geschwindigkeit.

```gdscript
func _get_horizontal_speed() -> float:
	if not is_walking:
		return 0.0
	return direction * (DASH_SPEED if is_dashing else SPEED)
```

#### Spielererkennung & Verfolgung:
Die Erkennung des Spielers erfolgt über Vision-Raycasts und eine flächenbasierte Tracking-Box. 
```gdscript
func _detect_player() -> bool:
	var collider := _get_visible_player()
	if collider:
		player = collider
		return true
	return false

func _get_visible_player() -> CharacterBody2D:
	for ray in [vision_front, vision_back]:
		if ray.is_colliding():
			var collider = ray.get_collider()
			
			if collider == null:
				continue
				
			if collider.is_in_group("player"):
				return collider
	return null

func _is_player_in_tracking_box() -> bool:
	return player and player in tracking_box.get_overlapping_bodies()
```
Wird der Spieler direkt durch die `Vision-Raycasts` erkannt (in direkter Sichtlinie), richtet sich der Gegner zum Spieler aus (track_player) und versucht einen Angriff zu starten. Wird der Spieler nicht (mehr) direkt erkannt, wird dieser in der `Tracking-Box` gesucht. Wird er gefunden, so bleibt das Tracking des Spielers erhalten und die Variable gesetzt, aber es wird kein Angriff mehr ausgeführt und sich auch nicht mehr auf den Spieler zu bewegt. Dies wird getan, damit der Gegner den Spieler nicht sofort "vergisst", wenn er kurz aus der Sichtlinie oder nur leicht aus dem direkten Sichtbereich des Gegners verschwunden ist. Der Gegner bleibt in solchen Situationen also alarmiert, greift aber nicht mehr direkt an. Wenn sich der Spieler auch außerhalb der `Tracking-Box` befindet, dann geht der Gegner wieder ins Patrouillieren über.
```gdscript
func _handle_player_logic() -> void:
	if _detect_player():
		is_walking = true
		sprite.play("walk")
		_start_attack()
		if not is_dashing:
			_track_player()
	else:
		if _is_player_in_tracking_box():
			if not is_dashing:
				is_walking = false
				sprite.play("idle")
				sound_player.stop_move_sound()
		else:
			player = null
			is_walking = true
			sprite.play("walk")
			sound_player.play_sound(Enemysound.soundtype.WALK)
```
#### Angriffslogik:
Wenn der Spieler sich in einer bestimmten Angriffsdistanz befindet und im direkten Sichtfeld ist, so wird ein Angriff initiiert. 
```gdscript
func _start_attack() -> void:
	if not attack_allowed or is_attacking or not player:
		return
		
	if attacks.is_empty() and range_attacks.is_empty():
		return

	attack_allowed = false
	sound_player.play_sound(Enemysound.soundtype.ATTACK)

	var distance := player.global_position.distance_to(global_position)

	if attacks.is_empty():
		_range_attack(_random_range_attack())
	elif range_attacks.is_empty():
		_attack(_random_melee_attack())
	if not attacks.is_empty() and not range_attacks.is_empty():
		if distance > ATTACK_RANGE_FAR:
			_range_attack(_random_range_attack())
		else:
			_attack(_random_melee_attack())
```
Es werden nun mehrere Variablen abgefragt, um zu prüfen, ob ein Angriff erlaubt ist. Danach wird gesetzt, dass kein Angriff mehr möglich ist, bis zum Ende dieses Angriffs, um Überlagerungen zu vermeiden. Hierauf werden zwei Arrays mit den Nahkampfangriffen und den Fernkampfangriffen abgefragt. Wenn eines keine Elemente hat, wird zufällig einer aus dem Array gewählt, der Angriffe hat. Wenn beide Arrays leer sind, wird kein Angriff durchgeführt. Sind beide gefüllt, wird die Nähe des Spielers geprüft. Ab einer bestimmten Entfernung werden Nahkampfangriffe gewählt, bei einer größeren Fernkampfangriffe. Die Angriffe in den Arrays, wenn mehr als eine brohanden, werden immer zufällig gewählt.

### Modularität der Angriffe
Bevor erläutert wird, wie genau die Angriffe ablaufen, sollte zunächst die Struktur der Angriffe verteift werden. Nachdem ein Angriff aus einem Array gewählt wurde, wird dieser ausgeführt. Die Angriffe selber sind dabei Ressourcen. Sie werden permanent im Godot-Projekt gespeichert und können geladen werden. Sie sind sehr modular aufgebaut. Zur Verdeutlichung schauen wir uns einen Nahkampfangriff an. Die Ressource heißt Attack. 
```gdscript
extends Resource
class_name Attack

enum movement_type {
	DASH,
	NONE,
	WALK
}

@export var damage: int
@export var pre_attack_duration: float
@export var post_attack_duration: float
@export var animation_name: String
@export var pre_animation_name: String
@export var post_animation_name: String
@export var movement: movement_type
@export var hitbox_offset: Vector2
@export var hitbox_size: Vector2

```
Die Ressource hat mehrere Attribute, deren Werte modular auf eine spezifische Attacke angepasst werden können. Ein Angriff benötigt eine pre-attack, vergleichbar mit dem Ausholen bei einem Faustschlag. Hierfür muss der Animationsname in das jeweilige Attribut gesetzt werden (pre_attack_animation_name). Zusätzlich muss die Länge der jeweiligen Schritte angegeben werden. Das ist die Grundstruktur einer Attacke: pre_attack (ausholen) --> attack (schlagen) --> post_attack (Faust wieder zum Körper ziehen). Jede dieser Schritte hat eine Animation und eine Länge. Außerdem wird die Hitbox-Position relativ zum Gegner, um dem Spieler an der richtigen Stelle, gemäß der Animation, Schaden zuzufügen, gesetzt. Dies sind die Variablen `hitbox_offset` und `hitbox_size`. Außerdem gibt es einen Angrifftypen, der durch ein enum-Datentyp repräsentiert wird. Dieser bestimmt die Bewegung eines Gegners während des Angriffs (Dash, Walk, None).

### Ausführung des Angriffs

Hier wird die eben erläuterte Struktur ausgeführt. Pre_Attack, Attack und Post_Attack Animationen werden mit jeweiliger Länge nacheinander abgespielt, dabei wird die Bewegung durchgeführt, die Hitboxgröße und Position gesetzt und die Hitbox während der `Attack`-Phase aktiviert. Außerdem gibt es einen Attack-Token. Dieser sorgt dafür, dass der Angriff zurückgesetzt wird, wenn der Gegner durch den Angriff des Spielers (stun) unterbrochen wurde. Zuletzt wird der Attack Cooldown Timer gestartet, um zu schnell aufeinanderfolgende Angriffe zu verhindern.
```gdscript
func _attack(attack: Attack) -> void:
	is_attacking = true
	is_walking = false
	
	var token := attack_token
	
	_prepare_hitbox(attack)
	_play_animation_scaled(attack.pre_animation_name, attack.pre_attack_duration)
	await get_tree().create_timer(attack.pre_attack_duration).timeout
	if token != attack_token:
		_end_attack()
		return

	_execute_attack_movement(attack)
	_play_animation_scaled(attack.animation_name, _get_attack_duration(attack))
	_enable_hitbox()
	await get_tree().create_timer(_get_attack_duration(attack)).timeout
	if token != attack_token:
		_end_attack()
		return

	_disable_hitbox()
	is_walking = false
	_play_animation_scaled(attack.post_animation_name, attack.post_attack_duration)
	await get_tree().create_timer(attack.post_attack_duration).timeout
	if token != attack_token:
		_end_attack()
		return

	_end_attack()
	attack_allowed = false
	attack_cooldown.start()
```
Der einzige Unterschied zum Fernkampfangriff besteht darin, dass es keine Animation für den Angriff an sich gibt. Es wird nur ein Projektil initialisiert.

### Schadenssystem
Wird ein Schaden an der HurtBox festgestellt, so wird der Schaden von den Lebenspunkten des Gegners abgezogen. Außerdem erfährt der Gegner einen Knockback, der ihn zurückwirft und er wird kurz rot aufleuchten, um dies dem Spieler visuell darzustellen.
```gdscript
func _on_hurt_box_received_damage(damage: int, attacker_pos: Vector2) -> void:
	flash_anim.play("flash")
	_apply_knockback(attacker_pos)
	healthbar.update()
	damaged.emit(damage)
	GlobalScript.enemy_damaged.emit(damage)
	_stun()
```
Außerdem gibt es ein Stun-System. Dieses soll den Gegner kurz aufhalten, wenn er vom Spieler Schaden erfährt. Ähnlich wie beim Dashen gibt es eine Variable `is_stunned`, die, wenn True, bestimmte Verhalten des Gegners stoppt. Es gibt eine `STUN_TIME`, die betimmt wie lange der Gegner handlungsunfähig ist. Außerdem wird ein Token beim Stun inkrementiert, der sicherstellen soll, dass ein Angriff zurückgesetzt wird.
```gdscript
func _stun() -> void:
	is_stunned = true
	attack_token += 1
	_play_animation_scaled("stun", STUN_TIME)
	await get_tree().create_timer(STUN_TIME).timeout
	is_stunned = false
```
---

### Gegner-bezogene Szenen

#### Healthbar
Die Lebensanzeige der Gegner wird durch die Szene `enemy_health_bar.tscn implementiert`. Diese befindet sich unter `res://src/features/enemies`.
Durch eine TexturedProgressbar wird der Wert der Lebenspunkte des Gegners repräsentiert. Der Gegner wird als ganzes gespiegelt, wenn er sichd reht, weswegen sich die Lebensanzeige auch spiegeln würde. Um dies zu verhindern, ist sie als seperate Szene implementiert. Dadurch entsteht auch mehr Modularität, sodass man eigene Lebensanzeigen einfügen kann. Der Geger initialisiert die Healthbar und übergibt die eigene Instanz als Referenz für dieselbige. 
```gdscript
func _spawn_healthbar() -> void:
	healthbar = healthbar_scene.instantiate()
	get_tree().root.add_child(healthbar)
	healthbar.setup(self)
```
Außerdem wird bei Schadenseinwirkung der Wert der Lebensanzeige verändert. 
```gdscript
func update():
	if health != null:
		health_bar.value = health.get_health() * 100 / health.get_max_health()
```
Die Lebensanzeige folgt mithilfe der Gegner-Referenz der Position des Gegners.
```gdscript
func _process(_delta: float) -> void:
	if enemy != null:
		global_position = enemy.global_position + enemy.health_bar_position
```

#### Projektil

### Spezifische Gegnertypen

Alle spezifischen Gegner erben von `Generic_Enemy.tscn`, überschreiben jedoch ihre Arrays **Attacks** (Nahkampf) und **Range Attacks** (Fernkampf) mit spezifischen `Attack`- oder `Range_Attack`-Ressourcen.

#### 1. Der Käfer (Bug - Nahkampfspezialist)
Der Käfer ist ein bodengebundener Gegner, der sich auf Nahkampfhiebe konzentriert.
- **Wichtige Variablen**: Hohe Geschwindigkeit, um Lücken zu schließen.
- **Angriffe**: Verwendet typischerweise `Attack`-Ressourcen. Nutzt also ausschließlich Nahkampfangriffe
- **Bewegung**: Standard-Patrouille und Verfolgung. Dash beim Angriff

#### 2. Die Ente (Duck - Fernkampfspezialist)
Die Ente hält Abstand und feuert Projektile ab.
- **Wichtige Variablen**: Höhere `ATTACK_RANGE_FAR` (166.0), um Distanz zu wahren.
- **Angriffe**: Verwendet `Range_Attack`-Ressourcen, um Projektile zu erzeugen.
- **Angriffslogik**: Instanziiert eine Projektil-Szene und setzt deren Richtung.

#### 3. Der OOP-Boss
Der Boss ist eine größere Version des generischen Gegners mit Mehrphasen-Logik. Er hat ein eigenes Skript, welches von `generic_enemy.gd` erbt.
Besondere Merkmale:
- **`Angriffe`**: Der Boss fügt einen höheren Schaden zu. Angriffe können aufgrund der Größe den Spieler nicht immer erreichen
- **`Leben`**: Eigene Lebensanzeige, die fest auf dem Bildschirm ist. De Boss hat mehrere Hurtboxen für jeweils Torso, Kopf und Beine. Erst wenn alle Lebenspunkte 0 sind ist der Boss besiegt
- **`Tracking`**: Statt Tracking Box hat der boss einen Trigger. Wenn man mit diesem kollidiert, verfolgt der Boss einen unabhängig von Sichtweite

#### 4. Der Geist

#### 5. Der Slime

---


