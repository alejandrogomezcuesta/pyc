# Cámara

Abrimos el personaje y le añadimos un nodo llamado `Camera2D`.

Ajusta el zoom y listo. Se puede ver el zoom con un cuadro morado que ahora tiene el personaje.

## Ajuste de la cámara en el salto

La cámara sigue al personaje al saltar y es algo molesto. Una posible solución es esto:

**Activar Drag Vertical Enabled y ampliar los márgenes superior e inferior**

- En el Inspector (panel derecho) → Drag, despliega la sección `Drag` (Arrastre) en el Inspector
- Marca la casilla Vertical Enabled (Habilitado en vertical)
- Sube los valores de Top Margin (Margen superior) y Bottom Margin (Margen inferior) de 0.2 a 0.8 o 1.0.

En el visor 2D aparece un rectángulo verde/morado interior que llega casi hasta los bordes superior e inferior del encuadre de la cámara.

!!!info "Acerca de este cambio"
    Si tu nivel tiene plataformas muy altas a las que subes más arriba del borde superior de la pantalla, este ajuste permite que la cámara siga sin moverse en saltos normales y solo suba cuando el personaje trepe de verdad hasta la parte alta del nivel. Si prefieres que la altura sea 100 % fija pase lo que pase, también se puede bloquear el eje Y poniendo Limit Top y Limit Bottom iguales a la altura de tu pantalla.