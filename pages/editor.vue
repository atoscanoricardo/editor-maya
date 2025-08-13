<template>
  <div class="editor-layout">
    <aside class="glyph-list-container">
      <GlyphList />
    </aside>
    <main class="editor-canvas-container">
      <EditorCanvas 
        :glyphs="glyphs" 
        :selectedGlyphId="selectedGlyph ? selectedGlyph.id : null" 
        :showGrid="showGrid"
        :snapToGrid="snapToGrid"
        :gridSize="gridSize"
        @select-glyph="selectGlyph" 
        @add-glyph="addGlyph" 
        @deselect-glyph="deselectGlyph" 
      />
    </main>
    <aside class="control-panel-container">
      <ControlPanel
        v-if="selectedGlyph"
        :glyph="selectedGlyph"
        :allGlyphs="glyphs"
        @update-glyph="updateGlyph"
        @delete-glyph="deleteGlyph"
      />
      <GridSettingsPanel
        :showGrid="showGrid"
        :snapToGrid="snapToGrid"
        :gridSize="gridSize"
        @update-grid-settings="handleGridSettingsUpdate"
      />
    </aside>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue';
import GlyphList from '~/components/GlyphList.vue';
import EditorCanvas from '~/components/EditorCanvas.vue';
import ControlPanel from '~/components/ControlPanel.vue';
import GridSettingsPanel from '~/components/GridSettingsPanel.vue';

const GLYPHS_STORAGE_KEY = 'maya-editor-glyphs';
const GRID_STORAGE_KEY = 'maya-editor-grid-settings';

const glyphs = ref([]);
const selectedGlyph = ref(null);

// Grid settings state
const showGrid = ref(true); // Default to true
const snapToGrid = ref(true); // Default to true
const gridSize = ref(50); // Default grid size

// Function to create a mutable ID generator
const createIdGenerator = () => {
  let counter = 0;
  const generator = () => counter++;
  generator.setCounter = (newCounter) => {
    counter = newCounter;
  };
  return generator;
};

const nextId = createIdGenerator(); // Initialize the generator

const addGlyph = (glyphData) => {
  // Apply snap-to-grid on initial placement if enabled
  const finalX = snapToGrid.value ? Math.round(glyphData.x / gridSize.value) * gridSize.value : glyphData.x;
  const finalY = snapToGrid.value ? Math.round(glyphData.y / gridSize.value) * gridSize.value : glyphData.y;

  glyphs.value.push({
    id: nextId(),
    src: glyphData.ruta,
    x: finalX || 50,
    y: finalY || 50,
    width: 100,
    height: 100,
    rotation: glyphData.giro || 0, 
  });
  if (process.env.NODE_ENV === 'development') {
    console.log('Estructura de Glifos en el Lienzo:', glyphs.value);
  }
};

const selectGlyph = (glyph) => {
  selectedGlyph.value = glyph;
};

const deselectGlyph = () => {
  selectedGlyph.value = null;
};

const updateGlyph = (updatedGlyph) => {
  const index = glyphs.value.findIndex(g => g.id === updatedGlyph.id);
  if (index === -1) return;

  // Apply snap-to-grid on update if enabled and it's a position change
  if (snapToGrid.value && (updatedGlyph.x !== glyphs.value[index].x || updatedGlyph.y !== glyphs.value[index].y)) {
    updatedGlyph.x = Math.round(updatedGlyph.x / gridSize.value) * gridSize.value;
    updatedGlyph.y = Math.round(updatedGlyph.y / gridSize.value) * gridSize.value;
  }

  if (updatedGlyph.zIndex) {
    const [item] = glyphs.value.splice(index, 1);
    if (updatedGlyph.zIndex === 'forward') {
      glyphs.value.push(item);
    } else if (updatedGlyph.zIndex === 'backward') {
      glyphs.value.unshift(item);
    }
    delete updatedGlyph.zIndex; 
  } else {
    glyphs.value[index] = updatedGlyph;
  }
};

const deleteGlyph = (glyphId) => {
  glyphs.value = glyphs.value.filter(g => g.id !== glyphId);
  if (selectedGlyph.value && selectedGlyph.value.id === glyphId) {
    selectedGlyph.value = null;
  }
};

// Handle grid settings updates from ControlPanel
const handleGridSettingsUpdate = (settings) => {
  console.log('pages/editor.vue: Recibiendo actualización de rejilla:', settings);
  showGrid.value = settings.showGrid;
  snapToGrid.value = settings.snapToGrid;
  gridSize.value = settings.gridSize;
};

// Persistence: Load from localStorage on mount
onMounted(() => {
  const storedGlyphs = localStorage.getItem(GLYPHS_STORAGE_KEY);
  if (storedGlyphs) {
    glyphs.value = JSON.parse(storedGlyphs);
    const maxId = glyphs.value.reduce((max, glyph) => Math.max(max, glyph.id), -1);
    nextId.setCounter(maxId + 1); 
  }

  const storedGridSettings = localStorage.getItem(GRID_STORAGE_KEY);
  if (storedGridSettings) {
    const settings = JSON.parse(storedGridSettings);
    showGrid.value = settings.showGrid;
    snapToGrid.value = settings.snapToGrid;
    gridSize.value = settings.gridSize;
  }
});

// Persistence: Save glyphs to localStorage whenever they change
watch(glyphs, (newGlyphs) => {
  localStorage.setItem(GLYPHS_STORAGE_KEY, JSON.stringify(newGlyphs));
}, { deep: true });

// Persistence: Save grid settings to localStorage whenever they change
watch([showGrid, snapToGrid, gridSize], ([newShowGrid, newSnapToGrid, newGridSize]) => {
  localStorage.setItem(GRID_STORAGE_KEY, JSON.stringify({
    showGrid: newShowGrid,
    snapToGrid: newSnapToGrid,
    gridSize: newGridSize
  }));
});
</script>

<style scoped>
.editor-layout {
  display: flex;
  height: 100vh;
}

.glyph-list-container {
  width: 250px;
  border-right: 1px solid #ccc;
  overflow-y: auto;
}

.editor-canvas-container {
  flex-grow: 1;
}

.control-panel-container {
  width: 250px;
  border-left: 1px solid #ccc;
  display: flex; /* Use flexbox for vertical stacking of panels */
  flex-direction: column;
  padding: 10px;
  gap: 20px; /* Space between the two control panels */
}
</style>
