# Objetos dinámicos: monedas

No sé si existe ese concepto, pero voy a considerar por objeto dinámico aquellos elementos de una pantalla con los que se puede interactuar ya sea por bien o por mal.

- *Por bien*: extra de puntos, vidas, llaves,... etc etc
- *Por mal*: bombas, enemigos, pinchos...


## Creamos un script **autoload** llamado `Global.gd`

Se pueden tener unos scripts especiales llamadas **autoload** que se cargan cuando se inicia una aplicación y que siempre están disponibles. 

Es muy útil para guardar, por ejemplo:

- cuántos puntos tenemos
- cuántas vidas tenemos
- por qué fase vamos
- qué objetos hemos encontrado hasta el momento


Por ejemplo, para los puntos se puede tener un fichero que se llame `global.gd` con los puntos de la partida tal que así:

```gdscript
extends Node

var puntos: int = 0

func sumar_puntos(cantidad: int) -> void:
	puntos += cantidad
	print("Puntos totales: ", puntos)
```

Después, nos vamos al menú superior Proyecto → Configuración del proyecto → pestaña Globales (o Autoload).

En el campo Ruta, seleccionamos `global.gd`, dejamos el `Nombre` del nodo como `Global` y pulsamos `Añadir`.

![global.gd en autoload](image-12.png)

## Dibujo de la moneda

Usamos la imagen de las monedas que ya hemos visto anteriormente, que puedes descargar [aquí](MonedaD.png).

![moneda](MonedaD.png)

## Escena de una moneda con su código

Y con ella creamos una escena `Area2D` con su `AnimatedSprite2D` y `CollisionShape2D` como ya hemos hecho otras veces.

Al nodo `Area2D` le podemos poner este código. De esta forma, si *algo* toca la moneda y ese algo es un `CharacterBody2D`, se sumará un punto. Esta suma se hace gracias a la clase *autoload* llamada `Global` del paso anterior.

```gdscript
extends Area2D

@export var valor: int = 1

func _ready() -> void:
	# Conectamos la señal por código para que la escena sea 100% autocontenida
	body_entered.connect(_on_body_entered)

func _on_body_entered(body: Node2D) -> void:
	# Solo se activa si quien la toca es tu personaje
	if body is CharacterBody2D:
		Global.sumar_puntos(valor)
		queue_free() # Elimina únicamente esta moneda
```

No olvides marcar el botón de `Autoplay`.

![alt text](image-15.png)

Guardamos la escena como `moneda.tscn`. 

## Pintar monedas como un *tilemap*

Abrimos nuestro juego, la escena `tile_map_layer.tscn` e insertamos un nuevo `TileMapLayer` llamado `Interactivos`.

Podemos coger cualquier `TileMapLayer` anterior y guardar su `TileSet` como un fichero terminado en `.tres` para asignarlo a la propiedad `TileSet` de esta nueva capa `Interactivos`.

Seleccionamos la nueva capa y nos vamos al menú de edición de tiles (parte inferior) y en la opción `TileSet` creamos una `Colección de escenas`. Esta opción está donde le dimos anteriormente a *Atlas*, pero es la otra posibilidad. En el nuevo menú que se abre podemos elegir la escena *moneda.tscn* que acabamos de crear.


![alt text](image-13.png)

![alt text](image-14.png)

