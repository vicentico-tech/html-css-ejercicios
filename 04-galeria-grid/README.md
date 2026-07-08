# Ejercicio 4: Galería de Mosaico Adaptable (CSS Grid) 🖼️

En este ejercicio aprenderás a utilizar CSS Grid Layout para construir una galería de fotos adaptable y auto-ajustable, sin necesidad de definir media queries complejas para las columnas.

## 🎯 Objetivo de Aprendizaje
* Entender la diferencia entre Flexbox (unidimensional) y Grid (bidimensional).
* Crear un grid con `display: grid`.
* Usar `grid-template-columns` con las funciones `repeat()`, `auto-fit` o `auto-fill`, y la unidad flexible `minmax()`.
* Añadir espacios entre filas y columnas con la propiedad `gap`.
* Aplicar hover animations y overlays en las imágenes de manera estética.

## 📋 Instrucciones de la Actividad

1. **Abre `index.html`** y observa la estructura. Hay un contenedor `.grid-gallery` que alberga varios elementos `.gallery-item`. Cada elemento tiene una imagen y un overlay con texto que aparecerá al hacer hover.
2. **Edita `styles.css`** para implementar CSS Grid:
   * Aplica `display: grid` al contenedor `.grid-gallery`.
   * Configura las columnas de forma dinámica. Queremos que la galería tenga columnas auto-adaptables con un ancho mínimo de `250px` y máximo de `1fr` (una fracción del espacio restante). Usa la siguiente sintaxis:
     `grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));`
   * Establece un espacio de `20px` entre cada elemento usando `gap: 20px`.
   * Estructura el hover de las imágenes para que haga un leve zoom (`transform: scale(1.1)`) y que el overlay sea visible con una opacidad que pasa de `0` a `1`.

## 💡 Conceptos Clave
* **auto-fit vs auto-fill:** `auto-fit` ajusta las columnas de tal forma que se estiren para llenar el espacio vacío restante en el contenedor del grid. `auto-fill` mantiene el tamaño mínimo y no las ensancha, dejando espacios vacíos si no hay más elementos.
* **minmax():** Una función CSS muy potente que define un tamaño mínimo y un tamaño máximo. Por ejemplo, `minmax(200px, 1fr)` garantiza que la columna nunca medirá menos de `200px` y que se expandirá tanto como pueda en pantallas grandes.

¡Manos a la obra y completa tu avance en el `README.md` general!
