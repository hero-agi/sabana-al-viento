# Sábana al viento

**Demo:** https://hero-agi.github.io/sabana-al-viento/

Una página HTML viva dibujada sobre una tela que ondea al viento, con botones que funcionan. Un solo archivo, sin dependencias ni build.

![Vista previa](docs/preview.jpg)

Usa la API [HTML-in-Canvas](https://developer.chrome.com/docs/web-platform/html-in-canvas) para que el navegador pinte el DOM como textura de WebGL, y una simulación de tela con partículas.

## Probarlo

Abre `index.html` en el navegador, o sírvelo en local:

```bash
npx serve .
```

## Hacerlo tuyo

| Qué quieres cambiar | Dónde |
|---|---|
| El contenido de la tela | El bloque `<div class="hp-page" id="page">` |
| Los estilos de la tela | El bloque `<style id="sheet-css">`, siempre bajo la clase `.hp` |
| Los colores de la escena | Las variables de `:root` en el primer `<style>` |
| Viento, gravedad, malla y pinzas | Las funciones `buildCloth()` y `step()` del script |
| El envío del formulario de ejemplo | La función `send()` |

### Botones sobre la tela

Añade uno de estos atributos a cualquier elemento dentro de `#page`:

- `data-go="id-de-seccion"`: desplaza la página hasta esa sección.
- `data-href="https://..."` y `data-name="Nombre"`: abre la dirección en otra pestaña.
- `data-tab="n"`: muestra el bloque `data-panel="n"` y oculta los demás.
- `data-input`: campo de texto que recibe el foco al hacer clic.
- `data-send`: llama a `send()`.

### Una regla para los estilos de la tela

En `sheet-css` no uses los caracteres `<` ni `&`. En modo compatibilidad ese CSS se copia dentro de un SVG y esos caracteres lo rompen.

## Cómo funciona

1. **El HTML vive dentro del canvas.** `<canvas content="drawable">` contiene un elemento con el atributo `drawable`. El navegador lo maqueta como DOM normal.
2. **El DOM se sube como textura.** En cada evento `paint`, `gl.texElementSubImage2D()` copia el elemento a una textura de WebGL2. Si el DOM cambia, el evento se dispara solo.
3. **La tela es una malla de partículas.** Integración de Verlet con restricciones de distancia, gravedad y un viento que empuja cada punto según cuánto le da de frente. Algunas partículas del borde superior están fijas: son las pinzas.
4. **Los clics se traducen.** Se proyecta la malla a la pantalla, se busca el triángulo bajo el cursor, se interpola su coordenada de textura y con ella se encuentra el elemento HTML que está en ese punto.

## Compatibilidad

- **Con HTML-in-Canvas:** DOM vivo sobre la tela. El indicador dice "HTML-in-Canvas nativo".
- **Sin la API:** captura SVG del mismo HTML, sin fuentes web. El indicador dice "Modo compatibilidad". En Safari esa captura puede bloquearse; no está probado.
- **Sin WebGL2:** la página plana, sin tela.

La API es reciente. Revisa en la documentación enlazada arriba en qué versiones de Chrome viene activa y si tu dominio necesita un token de prueba de origen.

Probado en Chromium con la API nativa. Sin probar en Safari, Firefox y móviles.

## El prompt y la explicación

El efecto nació de una conversación con Claude. El prompt para recrearlo está en [`PROMPT.md`](PROMPT.md), y el paso a paso de cómo funciona en [`docs/como-se-hizo.md`](docs/como-se-hizo.md).

## Créditos y licencia

Efecto creado por [HERO IA](https://www.hero.com.pe). Licencia MIT: úsalo, cámbialo y publícalo.

¿Quieres que lo adaptemos a tu sitio? Escríbenos desde hero.com.pe.
