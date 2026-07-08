# Ejercicio 2: Formulario de Contacto Interactivo ✉️

El objetivo de este ejercicio es aprender a estructurar formularios web correctos, accesibles y con la validación nativa que ofrece HTML5.

## 🎯 Objetivo de Aprendizaje
* Utilizar la etiqueta `<form>` y sus atributos fundamentales (`action`, `method`).
* Asociar etiquetas `<label>` a campos de entrada `<input>` usando el atributo `for` e `id`.
* Trabajar con diversos tipos de entrada: `text`, `email`, `tel`, `checkbox`, `radio` y `select`.
* Emplear la etiqueta `<textarea>` para textos largos.
* Implementar validaciones básicas nativas (`required`, `minlength`, `maxlength`).

## 📋 Instrucciones de la Actividad

1. **Abre `index.html`** e implementa un formulario de contacto.
2. Asegúrate de incluir los siguientes campos:
   * **Nombre completo:** Entrada de texto, obligatorio.
   * **Correo electrónico:** Entrada de tipo email, obligatorio.
   * **Teléfono:** Entrada de tipo tel (opcional).
   * **Asunto o Motivo del contacto:** Un elemento `<select>` con al menos 3 opciones (Soporte, Ventas, Otro).
   * **Mensaje:** Un área de texto (`<textarea>`) obligatoria con un mínimo de 10 caracteres.
   * **Términos y Condiciones:** Un checkbox de aceptación, obligatorio.
   * **Botón de Envío:** Un botón de tipo `submit`.
3. Abre el archivo en tu navegador e intenta enviar el formulario vacío para comprobar que las validaciones del navegador funcionan.
4. **Dale estilo en `styles.css`:** Haz que los campos tengan un ancho uniforme, agrega espaciado (padding) y cambia los colores del borde cuando el usuario haga foco (`:focus`) en un campo.

## 💡 Conceptos Clave
* **Asociación Label-Input:** Siempre debes vincular tu `<label>` con el `<input>` usando `for="ID_DEL_INPUT"` e `id="ID_DEL_INPUT"`. Esto permite que al hacer clic en el texto de la etiqueta, el foco se mueva automáticamente al campo correspondiente, mejorando enormemente la accesibilidad.
* **Validación Nativa:** HTML5 permite validar que los correos electrónicos tengan el formato `@`, que los campos obligatorios no estén vacíos y controlar longitudes mínimas sin usar JavaScript.

¡Completa la lista del `README.md` principal una vez que lo logres!
