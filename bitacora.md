# Bitácora de Mejoras Futuras para el Editor de Glifos

Este archivo contiene una lista de posibles mejoras y funcionalidades para futuras versiones del editor, basadas en un análisis detallado.

## 1. Mejoras en el Lienzo (EditorCanvas.vue)

- **Feedback Visual:**
  - Cambiar el cursor a `grabbing` durante el arrastre de un glifo.
  - Añadir un borde o resplandor al glifo seleccionado para que sea más evidente.
- **Escalado y Rotación:**
  - Añadir una opción para bloquear la relación de aspecto (aspect ratio) al cambiar el tamaño.
- **Posicionamiento y Rejilla:**
  - Centrar el glifo en el cursor al momento de soltarlo en el lienzo.
  - Implementar una función de "snap-to-grid" (ajuste a la rejilla) para facilitar la alineación.
- **Zoom y Paneo:**
  - Considerar añadir controles de zoom y paneo si el lienzo se vuelve muy complejo.

## 2. Mejoras en el Panel de Control (ControlPanel.vue)

- **Inputs de Precisión:**
  - Añadir campos de texto numéricos para editar los valores `x` e `y` directamente.
- **Mejoras de Z-Index:**
  - Añadir botones "Traer al frente" y "Enviar al fondo" para mover un glifo directamente al inicio o fin de la pila.
  - Deshabilitar los botones si el elemento ya está en el extremo correspondiente.
- **Deshacer / Rehacer (Undo/Redo):**
  - Implementar un historial de cambios para poder deshacer y rehacer acciones.
- **Validación de Entradas:**
  - Limitar los valores de los inputs (ej. tamaño mínimo, rotación máxima).

## 3. Mejoras Generales y de Usabilidad

- **Persistencia de Datos:**
  - Guardar el estado del lienzo (la lista de glifos) en el `localStorage` del navegador para que el trabajo no se pierda al recargar la página.
- **Exportar Lienzo:**
  - Añadir un botón para exportar el contenido del SVG como una imagen `.png` o `.svg`.
- **Rendimiento:**
  - Si la lista de glifos crece mucho, considerar "virtual scrolling" para no impactar el rendimiento.
- **Diseño Responsivo:**
  - Mejorar la visualización en dispositivos móviles.
- **Accesibilidad:**
  - Añadir atributos ARIA y navegación por teclado.

## 4. Manejo de Formatos de Imagen

- **Unificación a SVG:**
  - Considerar convertir todos los glifos a formato SVG para consistencia y calidad vectorial.
- **Fallback de Imagen:**
  - Mostrar una imagen genérica o un indicador si la ruta de un glifo está rota.
