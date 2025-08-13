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
import { ref } from 'vue';
import GlyphList from '~/components/GlyphList.vue';
import EditorCanvas from '~/components/EditorCanvas.vue';
import ControlPanel from '~/components/ControlPanel.vue';

const glyphs = ref([]);
const selectedGlyph = ref(null);
let idCounter = 0;

const addGlyph = (glyphData) => {
  glyphs.value.push({
    id: idCounter++,
    src: glyphData.src,
    x: glyphData.x || 50,
    y: glyphData.y || 50,
    width: 100,
    height: 100,
    rotation: 0,
  });
  console.log('Estructura de Glifos en el Lienzo:', glyphs.value);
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
