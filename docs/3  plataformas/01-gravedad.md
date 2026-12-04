# Gravedad y salto en un juego de plataformas

En los juegos de plataformas, la gravedad no es más que una aceleración constante hacia abajo (eje Y positivo en 2D) que se suma a la velocidad vertical en cada fotograma de física (_physics_process).

Para implementarlo, crea una escena con un nodo raíz CharacterBody2D, añádele un hijo CollisionShape2D (con forma rectangular o cápsula) y un Sprite2D. Adjunta el siguiente script al nodo raíz:

```gdscript linenums="1"
extends CharacterBody2D

@export var speed: float = 220.0
@export var jump_velocity: float = -420.0
@export var gravity: float = 980.0

func _physics_process(delta: float) -> void:
	# 1. Aplicar gravedad si el personaje está en el aire
	if not is_on_floor():
		velocity.y += gravity * delta

	# 2. Saltar solo si está tocando el suelo
	if Input.is_action_just_pressed("ui_accept") and is_on_floor():
		velocity.y = jump_velocity

	# 3. Movimiento horizontal (izquierda / derecha)
	var direction := Input.get_axis("ui_left", "ui_right")
	if direction:
		velocity.x = direction * speed
	else:
		velocity.x = move_toward(velocity.x, 0, speed)

	# 4. Ejecutar el movimiento y resolver colisiones
	move_and_slide()
```

## Claves del código
* **delta**: Representa el tiempo transcurrido desde el último fotograma de física. Multiplicar la gravedad por delta asegura que el personaje caiga a la misma velocidad sin importar si el juego corre a 30 o 144 FPS.
* **Valores negativos hacia arriba**: En Godot 2D, el origen (0, 0) está en la esquina superior izquierda. Por eso jump_velocity es negativo (-420.0) y gravity es positivo (980.0).
* **`move_and_slide()`**: Calcula automáticamente las colisiones y actualiza el estado de funciones como is_on_floor().