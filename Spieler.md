### Spieler-Systeme

Das Spiel verfügt über zwei verschiedene Spielermodi, abhängig von der aktuellen Welt: den **Realwelt-Spieler** (Top-Down) und den **Traumwelt-Spieler** (2D-Side-Scroller).

---

[English Version](Players-EN)

### Realwelt-Spieler (`player_realworld.gd`)

Dieser Spieler ist in der Hubwelt aktiv (Klassenzimmer, Flure, Zuhause). Der Fokus liegt auf Erkundung, Interaktion mit NPCs und Fortschritt.

#### Kernmechaniken:
- **Bewegung**: Top-Down 4-Richtungs-Bewegung mit Schrittgeräuschen, die durch spezifische Animationsframes ausgelöst werden (`_on_animated_sprite_2d_frame_changed`).
- **Interaktion**: Der Spieler kann sich NPCs zuwenden, auf Stühlen sitzen (`sit_on_chair`) und Shops öffnen (`open_shop`).
- **Mobiltelefon**: Zugänglich über die ESC-Menülogik. Das Spieler-Skript verwaltet die spezifischen Animationen zum Hervorholen (`open_mobile`) und Wegstecken des Telefons (`close_mobile`).

#### Zustandsverwaltung:
Der Spieler verwendet Flags wie `can_move`, `can_interact` und `is_busy`, um widersprüchliche Aktionen während Dialogen oder Zwischensequenzen zu verhindern.

```gdscript
func sit_on_chair(target_pos: Vector2) -> void:
	global_position = target_pos
	sitting = true
	can_move = false
	can_interact = false
	is_busy = true
	velocity = Vector2.ZERO
	animated_sprite_2d.play("sit")
```

---

### Traumwelt-Spieler (`player_dreamworld.gd`)

Aktiv während der Plattform-Level. Diese Version des Spielers verfügt über ein komplexes Fähigkeiten-Set, das sich im Laufe des Spiels erweitert.

#### Fortgeschrittene Bewegungsmerkmale:
- **Dash**: Hochgeschwindigkeits-Sprint (`DASH_SPEED = 700.0`), der auch kurze Unverwundbarkeit gewährt, indem die `HurtBox` deaktiviert wird.
- **Doppelsprung**: Aktiviert über `is_double_jump_allowed`. Verwendet einen `jump_count`, um Sprünge in der Luft zu verfolgen.
- **Coyote Time**: Eine 0.1s Kulanzzeit (`coyote_timer`), die das Springen kurz nach dem Verlassen einer Plattform ermöglicht.
- **Leitern & Wasser**: Enthält spezifische Logik zum Klettern und zum Erleiden von periodischem Schaden im Wasser.

#### Kampfsystem:
- **Nahkampfangriffe**: Richtungshiebe (Oben, Unten, Seite).
  - **Abpraller bei Abwärtsangriff**: Wenn der Spieler einen Gegner in der Luft mit einem Abwärtshieb trifft, prallt er nach oben ab (`velocity.y = JUMP_VELOCITY`).
- **Fernkampfangriff (Feuerball)**: Verwendet ein Ladungssystem.
  - Maximale Ladungen können über Shop-Upgrades erhöht werden.
  - Ladungen laden sich automatisch über `RANGE_ATTACK_RECHARGE_TIME` (5.0s) wieder auf.

#### Schaden & Feedback:
- **Knockback**: Bei einem Treffer wird der Spieler von der `attacker_pos` weggestoßen.
- **Unverwundbarkeitsframes**: Kurzer Zeitraum nach dem Erleiden von Schaden, in dem der Spieler immun ist.
- **Kameraschütteln**: Ein prozeduraler Schütteleffekt, der bei Schaden ausgelöst wird, um die Wirkung zu verstärken.

```gdscript
func handle_jump():
	if is_on_floor() or coyote_timer > 0.0:
		velocity.y = JUMP_VELOCITY
		jump_count = 1
		coyote_timer = 0.0
	elif is_double_jump_allowed and jump_count < MAX_JUMPS:
		velocity.y = JUMP_VELOCITY
		jump_count = 2
		is_double_jumping = true
```

---

### Funktionsvergleich

| Merkmal | Realwelt-Spieler | Traumwelt-Spieler |
| :--- | :--- | :--- |
| **Perspektive** | Top-Down (ISO-ähnlich) | Side-Scroller (2D) |
| **Kampf** | Keiner | Richtungshiebe & Feuerbälle |
| **Gesundheit** | Nicht zutreffend | Komponentenbasierte HP mit UI |
| **Bewegung** | 4-Wege-Gehen | Laufen, Springen, Doppelsprung, Dash, Klettern |
| **Besonderes** | Mobiltelefon, Shops | Coyote Time, Abpraller bei Abwärtstreffer |

### Upgrades & Persistenz
Der Traumwelt-Spieler initialisiert seine Fähigkeiten in `_ready()` durch Auslesen der `SaveManager.save_data`.

```gdscript
func _ready() -> void:
	# ... Initialisierung ...
	if SaveManager.save_data["player_stats"]["double_jump"]:
		activate_double_jump()
	if SaveManager.save_data["player_stats"]["dash"]:
		activate_dash()
```
Dies stellt sicher, dass alle in der Hubwelt gekauften Upgrades sofort in der Traumwelt verfügbar sind.
