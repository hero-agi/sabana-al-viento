# Cómo se hizo

Esto no es un video ni una imagen: es una página web colgada de un cordel. Cada texto, cada botón y el reloj son HTML de verdad.

## 1. El HTML vive dentro del canvas

HTML-in-Canvas es una API nueva de Chrome. Un `<canvas content="drawable">` puede contener elementos marcados con `drawable`; el navegador los maqueta como DOM normal, con tu CSS y tus fuentes, pero no los muestra hasta que tú los dibujas.

## 2. La página se convierte en textura

Cada vez que el contenido cambia, el canvas recibe un evento `paint`. Ahí se llama a `gl.texElementSubImage2D()`, que copia el elemento a una textura de WebGL2. Por eso el reloj avanza sobre la tela sin código extra: cambia el DOM, se dispara `paint`, se actualiza la textura.

## 3. La tela es una simulación

La sábana es una malla de más de mil partículas. Cada una se mueve con integración de Verlet: su posición nueva sale de la actual, la anterior y las fuerzas. Las fuerzas son la gravedad y un viento que empuja cada punto según cuánto le da de frente. Después, unas restricciones de distancia entre vecinas evitan que la tela se estire. Las partículas de las pinzas no se mueven.

## 4. Los botones siguen funcionando

Es la parte difícil, porque la tela se deforma. En cada movimiento del cursor:

1. Se proyecta la malla a coordenadas de pantalla.
2. Se busca el triángulo que queda bajo el cursor (el más cercano a la cámara, y solo si se ve por el derecho).
3. Se interpola la coordenada de textura en ese punto.
4. Esa coordenada equivale a una posición dentro de la página, y con ella se encuentra el elemento HTML.

Con eso hay resaltado al pasar el cursor, clics, pestañas y un campo de texto que recibe el foco.

## 5. Qué pasa en otros navegadores

- Sin HTML-in-Canvas: el mismo HTML se serializa dentro de un SVG y esa imagen se usa como textura. Pierde las fuentes web y la actualización es por capturas.
- Sin WebGL2: se muestra la página plana.

## 6. Con qué se construyó

Se construyó conversando con Claude y vive en un solo archivo, sin dependencias ni build. El prompt está en [`PROMPT.md`](../PROMPT.md).
