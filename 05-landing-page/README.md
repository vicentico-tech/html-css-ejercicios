# Ejercicio 5: Landing Page Completa y Adaptable 📱💻

Este es el proyecto integrador del repositorio. Crearás una página de destino (landing page) simple pero profesional que se adaptará perfectamente a dispositivos móviles y de escritorio aplicando todos los conceptos anteriores.

## 🎯 Objetivo de Aprendizaje
* Combinar HTML semántico, Flexbox y Grid en una estructura real.
* Aprender a definir y utilizar variables en CSS (`--primary-color`, etc.).
* Crear un diseño adaptable (Responsive Design) utilizando CSS Media Queries (`@media`).
* Crear un menú de navegación básico que cambie de diseño en pantallas pequeñas.

## 📋 Instrucciones de la Actividad

1. **Abre `index.html`** e inspecciona las secciones:
   * **Navegación (`nav`):** Logo y enlaces de navegación.
   * **Hero Section (`section.hero`):** Título llamativo, descripción y un botón de llamada a la acción (CTA).
   * **Features Section (`section.features`):** Grid de características del producto/servicio.
   * **Footer:** Enlaces de copyright y redes.
2. **Edita `styles.css`**:
   * Define variables globales en `:root` para los colores de tu marca.
   * Implementa el diseño de escritorio por defecto.
   * Agrega un Media Query para pantallas pequeñas (ej. `@media (max-width: 768px)`):
     * Haz que el menú de navegación apile sus enlaces verticalmente.
     * Modifica la sección Hero para centrar el texto en móviles.
     * Cambia la sección Features para que pase de 3 columnas a 1 sola columna.
     * Asegúrate de que las fuentes y los espaciados (paddings) disminuyan ligeramente para pantallas de smartphone.

## 💡 Conceptos Clave
* **Variables CSS (Custom Properties):** Ayudan a mantener la consistencia de estilos y facilitan la edición del tema en un solo lugar. Ejemplo: `--primary: #3b82f6;`.
* **Mobile-First vs Desktop-First:** Puedes escribir tus estilos primero para móvil y usar `@media (min-width: 768px)` para expandirlos (Mobile-First), o escribir primero para escritorio y usar `@media (max-width: 768px)` para adaptarlo a móviles (Desktop-First). En este ejercicio aplicaremos Desktop-First.

¡Este es el desafío final! Una vez finalizado, marca la última tarea de la lista en el `README.md` principal y haz tu commit de victoria. 🎉
