# Animaciones

!!!warning "Si no tienes un proyecto donde haya un personaje saltando"
    Entonces, descarga este proyecto: [juego-plataformas01](juego-plataformas-01.zip)

## Nosotros vamos a usar este fichero

[Descarga este fichero de sprites](Standard%20sprites%20upd.png).

Cambia en el personaje el objeto `Sprite` por un `AnimatedSprite2D` y crea tres sprite frames:

- **idle**: animación cuando el personaje no está haciendo nada.
- **movement**: animación cuando el personaje está en movimiento
- **jump**: animación para cuando el personaje está saltando.


Como el personaje es muy pequeño, haz la escala desde el objeto `CharacterBody2D` y modifica el `CollisionShape2D` haciendo más grande su escala. Por ejemplo, dale el valor 5.

## Tarea

Crea las animaciones, poniendo correctamente los títulos y añade este código al final de la función `_physics_process` del `CharacterBody2D`.

```gdscript
	if direction != 0.0:
		animated_sprite.flip_h = direction < 0.0

	var target_animation: StringName
	if not is_on_floor():
		target_animation = &"jump"
	elif direction != 0.0:
		target_animation = &"movement"
	else:
		target_animation = &"idle"

	if animated_sprite.animation != target_animation:
		animated_sprite.play(target_animation)
	elif not animated_sprite.is_playing():
		animated_sprite.play()
```