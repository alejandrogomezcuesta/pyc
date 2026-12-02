# Gravedad y salto en un juego de plataformas

En los juegos de plataformas, la gravedad no es más que una aceleración constante hacia abajo (eje Y positivo en 2D) que se suma a la velocidad vertical en cada fotograma de física (`_physics_process`).

Vamos a implementar una escena sencilla donde tendremos a un objeto que salta. La estructura de la escena final tiene que ser como la siguiente:

```text linenums="1"
Node2D
├── CharacterBody2D  (Escena + Script)
│   ├── Sprite2D
│   └── CollisionShape2D
└── StaticBody2D     (Escena)
    ├── CollisionShape2D
    └── ColorRect
``` 

## Personaje `CharacterBody2D`

En primer lugar, crea una escena principal con un nodo raíz `Node2D`. Después añade un nodo hijo  `CharacterBody2D`. A este, añádele un hijo `CollisionShape2D` (con forma rectangular o cápsula) y un `Sprite2D`.

Adjunta el siguiente script al nodo `CharacterBody2D`:

```gdscript linenums="1"
extends CharacterBody2D

const SPEED = 300.0
const JUMP_VELOCITY = -450.0

func _physics_process(delta: float) -> void:
	# 1. Aplicar gravedad cuando está en el aire
	if not is_on_floor():
		velocity += get_gravity() * delta

	# 2. Saltar continuamente mientras se mantenga pulsada la tecla (Espacio, Enter, W o Flecha Arriba)
	var jump_held := (
		Input.is_action_pressed("ui_accept")
		or Input.is_action_pressed("ui_up")
		or Input.is_key_pressed(KEY_W)
	)
	if jump_held and is_on_floor():
		velocity.y = JUMP_VELOCITY

	# 3. Movimiento izquierda y derecha (Flechas o teclas A / D)
	var direction := Input.get_axis("ui_left", "ui_right")
	if direction == 0:
		if Input.is_key_pressed(KEY_A):
			direction = -1.0
		elif Input.is_key_pressed(KEY_D):
			direction = 1.0

	if direction:
		velocity.x = direction * SPEED
	else:
		velocity.x = move_toward(velocity.x, 0, SPEED)

	# 4. Aplicar el movimiento final
	move_and_slide()
```

Verás que el personaje se sale de la pantalla. Necesitamos añadir un objeto que haga de suelo.

## Suelo

Añade un objeto `StaticBody2D` dentro del nodo raíz:

```text linenums="1" hl_lines="5-7"
Node2D
├── CharacterBody2D  (Escena + Script)
│   ├── Sprite2D
│   └── CollisionShape2D
└── StaticBody2D     (Escena)
    ├── CollisionShape2D
    └── ColorRect
``` 

El `CollisionShape2D` y el `ColorRect` tiene que ser igual de grandes.


## Tarea

Utiliza la IA para implementar diferentes tipos de saltos:

- Doble salto.
- Salto que al llegar, hay un cierto rebote.