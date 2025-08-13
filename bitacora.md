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

## Logros y Funcionalidades Implementadas (Hasta la Fecha)

A continuación, se detalla un resumen de las funcionalidades y mejoras que han sido implementadas y verificadas en el editor de glifos maya:

### I. Funcionalidades Core del Editor

-   **Lienzo SVG Interactivo:**
    -   El editor se construye sobre un lienzo SVG, permitiendo la manipulación de elementos gráficos vectoriales.
-   **Añadir Glifos:**
    -   Funcionalidad de arrastrar y soltar glifos desde la lista lateral hacia el lienzo.
    -   Los glifos se añaden dinámicamente como elementos `<image>` dentro del SVG.
-   **Selección y Feedback Visual:**
    -   Los glifos pueden ser seleccionados con un clic.
    -   El glifo seleccionado se resalta visualmente con un resplandor.
    -   Al hacer clic fuera de un glifo seleccionado (en el lienzo), la selección se desactiva.
-   **Manipulación de Glifos en Lienzo:**
    -   **Traslación (Mover):** Los glifos pueden ser arrastrados y movidos libremente por el lienzo.
    -   **Rotación:** Control de rotación mediante un deslizador en el panel de control.
    -   **Tamaño (Ancho/Alto):** Controles numéricos para ajustar el ancho y alto de los glifos.
    -   **Profundidad (Z-Index):** Botones "Traer Adelante" y "Enviar Atrás" para cambiar el orden de apilamiento de los glifos. Los botones se deshabilitan si el glifo ya está en el extremo de la pila.
    -   **Eliminar Glifos:** Botón para eliminar el glifo seleccionado del lienzo.

### II. Gestión de Glifos y Datos

-   **Lista de Glifos Dinámica:**
    -   La lista de glifos disponibles se carga desde un archivo `glyphs.json` estático.
    -   Soporte para mostrar tanto imágenes `.png` como `.svg` en la lista lateral.
    -   Funcionalidad de búsqueda para filtrar glifos en la lista.
-   **Persistencia de Datos:**
    -   El estado del lienzo (glifos añadidos, sus posiciones, tamaños, etc.) se guarda automáticamente en el `localStorage` del navegador.
    -   El trabajo se recupera automáticamente al recargar la página o cerrar y abrir el navegador.
-   **Generación de IDs:**
    -   Sistema robusto para generar IDs únicos para cada glifo, asegurando la continuidad incluso después de cargar desde la persistencia.

### III. Mejoras de Usabilidad y Control

-   **Sistema de Rejilla Personalizable:**
    -   **Mostrar/Ocultar Rejilla:** Checkbox para alternar la visibilidad de la cuadrícula en el lienzo.
    -   **Ajustar a Rejilla (Snap-to-Grid):** Checkbox para activar/desactivar el ajuste automático de los glifos a la cuadrícula al moverlos o soltarlos.
    -   **Espaciado de Rejilla:** Campo numérico para definir el tamaño de las celdas de la cuadrícula.
    -   **Persistencia de Configuración de Rejilla:** Los ajustes de la rejilla también se guardan y cargan desde `localStorage`.
-   **Panel de Control Modular:**
    -   El panel de control se ha refactorizado en dos componentes separados: uno para la edición de glifos (visible al seleccionar un glifo) y otro para la configuración de la rejilla (siempre visible).
-   **Feedback Visual de Arrastre:**
    -   El cursor cambia a `grab` y `grabbing` al interactuar con los glifos en el lienzo.
-   **Posicionamiento Preciso:**
    -   Inputs numéricos para las coordenadas X e Y en el panel de control para un ajuste preciso.
    -   Los glifos se centran en el cursor al soltarlos en el lienzo.