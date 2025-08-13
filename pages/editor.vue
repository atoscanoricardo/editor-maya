<template>
  <div class="editor-layout">
    <aside class="glyph-list-container">
      <GlyphList />
    </aside>
    <main class="editor-canvas-container">
      <EditorCanvas :glyphs="glyphs" :selectedGlyphId="selectedGlyph ? selectedGlyph.id : null" @select-glyph="selectGlyph" @add-glyph="addGlyph" />
    </main>
    <aside class="control-panel-container">
      <ControlPanel
        v-if="selectedGlyph"
        :glyph="selectedGlyph"
        :allGlyphs="glyphs"
        @update-glyph="updateGlyph"
        @delete-glyph="deleteGlyph"
      />
    </aside>
  </div>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue';
import GlyphList from '~/components/GlyphList.vue';
import EditorCanvas from '~/components/EditorCanvas.vue';
import ControlPanel from '~/components/ControlPanel.vue';

const STORAGE_KEY = 'maya-editor-glyphs';

const glyphs = ref([]);
const selectedGlyph = ref(null);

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
  glyphs.value.push({
    id: nextId(),
    src: glyphData.ruta,
    x: glyphData.x || 50,
    y: glyphData.y || 50,
    width: 100,
    height: 100,
    rotation: glyphData.giro || 0, // Use giro from glyphData or default to 0
  });
  if (process.env.NODE_ENV === 'development') {
    console.log('Estructura de Glifos en el Lienzo:', glyphs.value);
  }
};

const selectGlyph = (glyph) => {
  selectedGlyph.value = glyph;
};

const updateGlyph = (updatedGlyph) => {
  const index = glyphs.value.findIndex(g => g.id === updatedGlyph.id);
  if (index === -1) return;

  if (updatedGlyph.zIndex) {
    const [item] = glyphs.value.splice(index, 1);
    if (updatedGlyph.zIndex === 'forward') {
      // Move to front
      glyphs.value.push(item);
    } else if (updatedGlyph.zIndex === 'backward') {
      // Move to back
      glyphs.value.unshift(item);
    }
    delete updatedGlyph.zIndex; // We don't need to store this property
  } else {
    // Update other properties
    glyphs.value[index] = updatedGlyph;
  }
};

const deleteGlyph = (glyphId) => {
  glyphs.value = glyphs.value.filter(g => g.id !== glyphId);
  if (selectedGlyph.value && selectedGlyph.value.id === glyphId) {
    selectedGlyph.value = null;
  }
};

// Persistence: Load from localStorage on mount
onMounted(() => {
  const storedGlyphs = localStorage.getItem(STORAGE_KEY);
  if (storedGlyphs) {
    glyphs.value = JSON.parse(storedGlyphs);
    // Ensure idCounter continues from the highest ID
    const maxId = glyphs.value.reduce((max, glyph) => Math.max(max, glyph.id), -1);
    nextId.setCounter(maxId + 1); // Call the method to set the internal counter
  }
});

// Persistence: Save to localStorage whenever glyphs change
watch(glyphs, (newGlyphs) => {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(newGlyphs));
}, { deep: true });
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
}
</style>
