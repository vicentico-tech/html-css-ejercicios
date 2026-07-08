# Ejercicio 3: Tarjeta de Producto Elegante (CSS Flexbox) 🏷️

El objetivo de este ejercicio es aplicar CSS Flexbox para estructurar, alinear y distribuir elementos dentro de un componente tipo "tarjeta de producto" (product card).

## 🎯 Objetivo de Aprendizaje
* Entender el concepto de contenedor flexible (`display: flex`) y elementos flexibles (flex items).
* Usar propiedades de Flexbox como `flex-direction`, `justify-content` y `align-items`.
* Manejar el espaciado interno (`padding`) y externo (`margin`) para dar un aspecto premium.
* Agregar sombras (`box-shadow`), bordes redondeados (`border-radius`) y transiciones de hover para dinamismo.

## 📋 Instrucciones de la Actividad

1. **Abre `index.html`** y revisa la estructura del HTML. Contiene un contenedor de tarjeta (`.product-card`) que agrupa una imagen, un cuerpo con el título, descripción y precio del producto, y un botón de compra.
2. **Edita `styles.css`** para aplicar Flexbox:
   * Convierte la tarjeta en un contenedor Flex con dirección de columna (`flex-direction: column`) para estructurar los elementos verticalmente.
   * Asegúrate de que el precio y el botón de compra estén alineados y distribuidos proporcionalmente (puedes agruparlos en un contenedor horizontal y usar `display: flex; justify-content: space-between; align-items: center`).
   * Añade una sombra suave (`box-shadow: 0 4px 10px rgba(0,0,0,0.1)`) y haz que la tarjeta se eleve un poco y aumente la sombra en estado de hover (`:hover`).
   * Agrega un efecto hover al botón de compra que cambie su color de fondo con una transición suave (`transition: background-color 0.3s ease`).

## 💡 Conceptos Clave
* **Flexbox Eje Principal y Cruzado:** El eje principal está determinado por `flex-direction` (fila por defecto, o columna). `justify-content` alinea a lo largo del eje principal, mientras que `align-items` lo hace a lo largo del eje cruzado.
* **Transiciones (CSS Transitions):** Permiten que los cambios de estado (como pasar el mouse por encima) ocurran de forma fluida y no abrupta. Ejemplo: `transition: transform 0.3s, box-shadow 0.3s;`.

¡Aplica tus habilidades y marca este ejercicio como completado en el `README.md` general al terminar!
