# TileMapLayer

## Crear una escena con un nodo `TileMapLayer`

Creamos una escena con un nodo `TileMapLayer` que sea hijo de un `Node2D` y le vamos a poner de nombre `TileMapLayer1`.

```text
Node2D_Pantalla
└── TileMapLayer
```

Aparece el nodo `TileMapLayer` en el árbol de escenas y se abren dos nuevas pestañas en el panel inferior del editor: `TileSet` y `TileMap`.

![Panel inferior](image-1.png)

## Crear el recurso `TileSet` y fijar el tamaño de cuadrícula

Con el nodo `TileMapLayer` seleccionado, ve al Inspector (panel derecho), haz clic en `Tile Set (<vacío>)` y selecciona `TileSet`. 

Verás que en la parte inferior de godot se abre una nueva opción que dice `Fuentes de Tile`.

![Fuentes de Tile](image-3.png)

Haz clic en el icono `+`, después en **Atlas** y selecciona el fichero [tiles.png](Tiles.png) que puedes descargar desde aquí.

Cuando aparezca la pregunta a continuación, pulsa que sí:

![](image-4.png)

## Agrupación de tiles

Verás que toda la imagen de tiles está en cuadritos chicos. Tenemos que agrupar aquellos que tienen sentido que estén juntos. En este ejemplo únicamente son los cuatro árboles que existen.

Por tanto, vamos a la herramienta **Seleccionar** y seleccionamos ahora los tiles de los árboles, dale botón derecho y borrar.

Vuelve a **Configuración** para marcar los árboles presionando la tecla de la mayúscula para que queden agrupados. En la imagen siguiente tienes cómo debería verse el primer árbol.

![alt text](image-5.png)

Fíjate que el árbol tiene un cuadrito en el centro. Eso indica que cuando lo pongamos en una pantalla, se va tomar ese cuadro como el lugar donde se coloca el árbol. Esto hará que no se pinte bien. Tenemos que poner ese cuadrito en la base del árbol. 

Asi que en **Pintar** elegimos ahora la opción **Origent de textura** y en la **y** ponemos `-8` para indicar que baje ese cuadro y así quede el árbol de esta manera:

![alt text](image-10.png)

## Asignar las colisiones a los bloques sólidos (suelo y paredes)

Antes de pintar el nivel, indica qué bloques son obstáculos para que el personaje no caiga al vacío:

- Selecciona tu `TileMapLayer` en el árbol de escenas.
- Ve al Inspector (panel derecho), haz clic sobre tu recurso `TileSet` para desplegarlo, busca `Physics Layers` (iconito azul).

!!!warning "Iconito azul"
    Marca el iconito azul que hay a la izquierda de la selección que has hecho:
    ![Cuadrito azul](image-2.png)



![alt text](image-6.png)

Pulsa `Añadir elemento` y debería quedarte algo así:

![alt text](image-7.png)

Ahora vamos de nuevo al panel inferior de la edición de tiles y le damos a *Pintar* y en las opciones del menú desplegabale elegimos *Capa física 0*. Ahora podemos elegir qué teselas pertenece a esta capa física. Los que pertenecea a ella se ponen un poquito más azules.

![alt text](image-8.png)

No pintes de azul el cielo ni los árboles si quieres que el personaje pueda pasar por delante de ellos.

# Crear varias capas

Para ello vamos a duplicar el objeto `TileMapLayer`. Los puedes renombrar como aparecen aquí.

```text
Node2D_Pantalla
├── TileMapLayer1 <-- Este esl TileMapLayer original.
├── TileMapLayer2 <-- Selecciona el anterior y pulsa Control+D para duplicar.
└── TileMapLayer3
```

Haz doble clic sobre sus nombres y ordénalos de arriba abajo como Fondo, Decoracion y Terreno.

```text
Node2D_Pantalla
├── Fondo
├── Decoracion
└── Terreno
```

Ahora elegimos el TileMapLayer **Fondo** y en el panel inferior elegimos **TileMap**. Ponemos a godot en modo **2D** (se selecciona en la parte superior). Y ahora podemos ir poniendo en cada capa los elementos que queramos.

En el fondo, podemos poner elementos de fondo. En *Decoracion* árboles y en *Terreno* los elementos que añadimos a la capa física 0, que son los que chocarán con nuestro personaje.

![alt text](image-11.png)
