# El prompt

Pega esto en Claude y cambia lo que está entre corchetes.

```text
Crea una página web en un solo archivo HTML que use la API HTML-in-Canvas.

Quiero mi landing dibujada sobre una sábana que ondea al viento, colgada de
un cordel con pinzas. El contenido de la sábana debe ser HTML real, no una
imagen: [pega aquí la URL de tu landing o describe sus secciones y textos].

Requisitos:
1. Usa <canvas content="drawable"> con el contenido marcado como drawable, y
   súbelo como textura de WebGL2 con texElementSubImage2D en el evento paint.
   Antes de escribir código, busca la documentación actual de la API: ha
   cambiado de nombres varias veces.
2. Simula la tela con partículas (Verlet), gravedad y viento. Fondo oscuro y
   tela clara para que se lean los pliegues.
3. Los botones de la landing deben funcionar sobre la tela deformada: traduce
   el cursor al triángulo de la malla, de ahí a la coordenada de textura y de
   ahí al elemento HTML. Resalta el elemento bajo el cursor.
4. Permite desplazar la página dentro de la sábana con la rueda o arrastrando.
5. Controles fuera de la tela: fuerza del viento, una ráfaga y un recorrido
   automático.
6. Si el navegador no tiene la API, usa una captura SVG del mismo HTML y dilo
   en pantalla. Si no hay WebGL2, muestra la página plana.
7. Pruébalo y dime qué probaste y qué no.
```

## Peticiones que vinieron después

- "Mejórala a una versión con botones funcionales."
- "Añade un campo para dejar un correo."
- "Prepara todo para publicarlo en mi dominio."
