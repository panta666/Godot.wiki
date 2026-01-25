### Spieler-Systeme

Das Spiel verfügt über zwei verschiedene Spielermodi, abhängig von der aktuellen Welt: den **Realwelt-Spieler** (Top-Down) und den **Traumwelt-Spieler** (2D-Side-Scroller).

---

[English Version](Players-EN)

### Realwelt-Spieler (`player_realworld.gd`)

Der Realwelt-Spieler (`PlayerRealworld`) ist in der Realworld aktiv (z.B. Klassenzimmer, Flure, Zuhause).
Hier liegt der Fokus auf Erkundung, Story, Interaktion mit NPCs, sowie Zugriff auf Shops / Menüsysteme.

#### Kernmechaniken:
Das Script erweitert `CharacterBody2D` und sorgt für:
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

#### Bewegung und Animation (`_physics_process`):
Der Spieler nutzt eine klassische Top-Down Bewegungslogik mit 4 Richtungen:
```
var input_vector := Vector2(
	Input.get_action_strength("move_right") - Input.get_action_strength("move_left"),
	Input.get_action_strength("move_down") - Input.get_action_strength("move_up")
).normalized()
```
**Idle Animation**
Wenn keine Eingabe vorhanden ist (`Vector2.ZERO`), wird abhängig von `facing_direction` eine Idle-Animation abgespielt:
- idle_up
- idle_down
- idle_side

**Walk Animation**
Wenn Bewegung aktiv ist, werden je nach Richtung Animationen gespielt:
- walk_side (+ flip_h je nach links/rechts)
- walk_up
- walk_down

**Interaktion: NPC ansehen:**
NPCs können dieses Script nutzen, um den Player „zum NPC drehen“ zu lassen.
```
func _face_npc(npc_position: Vector2) -> void:
	var dir = npc_position - global_position
	if abs(dir.x) > abs(dir.y):
		facing_direction = "side"
		animated_sprite_2d.flip_h = dir.x < 0
		animated_sprite_2d.play("idle_side")
	else:
		if dir.y > 0:
			facing_direction = "down"
			animated_sprite_2d.play("idle_down")
		else:
			facing_direction = "up"
			animated_sprite_2d.play("idle_up")
```

Autor: Dennis Strutmann
---

### Traumwelt-Spieler (`player_dreamworld.gd`)

**Allgemeines**

Während der Plattform-Level spielt man als Dreamworld Player. Diese Version des Spielers verfügt über Grundangriffe und Bewegungen, sowie verschiedene zusätzliche Fähigkeiten, die man sich im Shop kaufen kann. Bei sämtlichen Fähigkeiten wird die entsprechende Animation (z.B. "idle", "run", "jump") angezeigt. Um zu verhindern, dass Animationen sich gegenseitig überschreiben hat jede Bewegung zu der eine Animation gehört eine Variable (is_bewegung/aktion). Anhand dessen werden in der Methode "update_animation" die Prioritäten geregelt, damit die Animationen richtig abgespielt werden.

#### Fortgeschrittene Fähigkeiten:

**Jump/ Double Jump**

Mithilfe des `jump_count`, werden Sprünge in der Luft verfolgt und maximal zwei Sprünge zugelassen. Sollte man in der Luft sein, ohne einen vorherigen Sprung gemacht zu haben ist lediglich ein Luft-Sprung erlaubt. Sobald man wieder auf dem Boden ist wird der 'jump_count' zurückgesetzt. Eine 0.1s Coyote-Time, erlaubt das Springen kurz nach dem Verlassen einer Plattform und macht so das Spielgefühl angenehmer.

**Dash**

Der Dash eine kurzzeitige Geschwindigkeitserhöhung (`DASH_SPEED = 700.0`), währenddessen keine anderen Bewegungseingaben akzeptiert werden. Außerdem verleiht er Unverwundbarkeit, indem die `HurtBox` deaktiviert wird. Zusätzlich dazu wird mithilfe der Node 'GPUParticles2D' ein Ghosting-Effekt des Spielers dargestellt, bei dem eine etwas durchsichtigere Silhouette hinter dem Spieler erscheint und nach kurzer Zeit immer wieder verschwindet. Dafür wird die Lebenszeit des Nodes auf 0.5 Sekunden gestellt, die 'Visibility' auf 'true' und die Farbe wird etwas durchsichtiger gemacht.
<p align="center">
<img width="281" height="111" alt="image" src="https://github.com/user-attachments/assets/045510a0-18e1-4bf8-b2e4-842b7428d5ec" />
</p>

**Crouching**

Wenn man sich duckt wird die Form der Collision-Shape des Spielers verkleinert um auch durch engere Passagen des Levels zu kommen. Auch die Position der Collision-Shape muss angepasst werden, um einen kleinen Fall beim Initialen Crouching zu verhindern. Falls die Taste "S" zum Ducken losgelassen wird, testet ein Raycast, ob über dem Spieler ein Objekt ist und hält den Spieler geduckt, um zu verhindern, dass man z.B. in Wänden stecken bleibt.

**Heal-Ability**

Indem man "V" gedrückt hält kann man sich heilen. Dabei wird darf der Spieler sich nicht bewegen, angegriffen werden, oder und der Luft sein, da die Fähigkeit sonst abgebrochen wird. Sobald der Heilprozess beginnt, wird die Variable 'is_healing' auf 'true' gesetzt und ein Timer startet für zwei Sekunden. Bei Ablauf des Timers wird der Spieler um 15 Health geheilt. Ähnlich wie beim Dash werden mithilfe von "GPUParticles2D" zwei Nachbilder Links und Rechts vom eigentlichen Spieler angezeigt, um deutlich zu machen, dass dieser gerade heilt. 
<p align="center">
<img width="199" height="212" alt="image" src="https://github.com/user-attachments/assets/eccff092-2116-4d12-996e-9d6ca70392c6" />
</p>

Da es zu stark wäre sich dauerhaft heilen zu können wurden die erlaubten Heilungen limitiert. Um diese Limitierung auch anzeigen zu können wird ein 'TextureButton' mit einer 'TextureProgressBar' und einem 'Label' genutzt, welche anzeigt wie viele Aufladungen man hat und wie weit die nächsten Aufladung entfernt ist.

<p align="center">
<img width="78" height="61" alt="image" src="https://github.com/user-attachments/assets/fca825a7-c00a-4182-b08d-d560d73e9427" />
</p>

Die Aufladung der Heal-Fähigkeit erreicht man indem man Schaden an Gegnern macht. Dafür wird bei einem Treffer auf einen Gegner ein Signal ('signal damaged(amount)') ausgelöst, welches den 'amount' an Schaden an den Spieler weitergibt und somit berechnet, wieviel Schaden noch gemacht werden muss um eine neue Aufladung zu erhalten. Eine höhere Maximale Anzahl an Heilungen kann im Shop gekauft werden.

**Leitern & Wasser**

Enthält spezifische Logik zum Klettern und zum Erleiden von periodischem Schaden im Wasser.

#### Kampfsystem:

**Nahkampfangriffe**

Für die Nahkampfangriffe gibt es vier verschiedene Hitboxen (HitBoxRight, HitBoxLeft, HitBoxDown, HitBoxUp) welche Standardmäßig deaktiviert sind. Wenn nun ein Angriff stattfindet (Linksklick wird gedrückt) wird erst getestet ob die "S" oder "W" gedrückt ist, da dann 'HitBoxDown' oder HitBoxUp' aktiviert wird. Ansonsten wird die HitBox aktiviert, welche in die Richtung zeigt in die der Spieler schaut. Um einen Angriff zu zeigen wird gleichzeitig der AnimatedSprite2D der HitBox sichtbar gemacht und die Angriffsanimation wird abgespielt.

<p align="center">
<img width="200" height="194" alt="image" src="https://github.com/user-attachments/assets/938ad2a8-1ad4-41af-a93f-5cda54ba98af" />
</p>

Nach der Animation wird die HitBox wieder deaktiviert und unsichtbar gemacht. Zusätzlich dazu startet ein Kurzer Timer ('attack_timer') währenddessen kein neuer Angriff gestartet werden kann. Sollte der Spieler einen Gegner in der Luft mit einem Abwärtshieb treffen, prallt er nach oben ab.

**Fernkampfangriff (Feuerball)**

Der Fernkampfangriff verwendet die extra Szene 'fireball.tscn', welche einfach nur eine HitBox, einen AnimatedSprite2D und ein CollisionShape hat. Sobald der Fernkampfangriff gestartet wird, wird die Szene neben dem Spieler und angepasst daran in welche Richtung man schaut instanziiert und fliegt dann in die gewünschte Richtung. Abhängig vom Namen der aktuellen Szene wird festgemacht in welchem Level man ist (OOP, Mathe, Tutorial) und die Attacke hat dann entsprechend eine andere Animation (Kapsel, Taschenrechner, Feuerball). Wenn das Projektil eine Wand oder einen Gegner trifft wird die 'die' Animation abgespielt und das Projektil wird mit 'queue_free()' aus der Szene befreit.

<p align="center">
<img width="523" height="204" alt="image" src="https://github.com/user-attachments/assets/de677979-bd72-4cd5-ac05-951b1ea27d79" />
</p>

Genau wie bei der Heal-Fähigkeit wird im Spiel angezeigt wie viele Aufladungen die Fernkampfattacke hat mit dem einzigen Unterschied, dass diese sich mit der Zeit wieder auflädt und nicht mit gemachtem Schaden. So hat der Angriff am Anfang zwei maximale Aufladungen und die Abklingzeit einer Aufladung liegt bei 5 Sekunden. Im Shop können mehr Aufladungen gekauft werden.
<p align="center">
<img width="80" height="72" alt="image" src="https://github.com/user-attachments/assets/79e7103b-3074-4dd1-a768-80be10694bf6" />
</p>

#### Schaden & Feedback:
Sollte man von einem Gegner getroffen werden, spielt eine kurze 'hit_flash' Animation und es startet eine kurzer Unverwundbarkeitszeit, in der man nicht getroffen werden kann. Außerdem wird man vom Gegner der dich getroffen hat weggestoßen und es gibt ein kurzes Kameraschütteln. 
<p align="center">
<img width="176" height="193" alt="image" src="https://github.com/user-attachments/assets/8ea2e830-d81e-4d07-ba6c-2fb72e05db0e" />
</p>

#### Healthwave:
Die Healthwave zeigt an wie viele Lebenspunkte der Spieler noch hat. Um diese darzustellen wird mit der von Godot gegebenen Methode 'draw_polyline' eine Kurve gezeichnet, welche mit den aktuellen Lebenspunkten berechnet wird. Dabei verändert sich der verlauf der Kurve immer stärker, desto weniger Lebenspunkten man hat. Zu beginn ist sie blau und relativ flach, doch desto weniger Leben man hat desto schneller, höher und rötlicher wird sie.

<p align="center">
<img width="165" height="96" alt="image" src="https://github.com/user-attachments/assets/76a9820e-7c35-4b33-9ec0-bdc37f8703e1" />
</p>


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




Autor: David Otten