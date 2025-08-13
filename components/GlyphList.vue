<template>
  <div class="glyph-list-wrapper">
    <h3>Glifos</h3>
    <input type="text" v-model="searchTerm" placeholder="Buscar glifos..." class="search-input"/>
    <div class="glyph-grid">
      <div v-for="glyph in filteredGlyphs" :key="glyph.ruta" class="glyph-item" :title="glyph.nombre">
        
        <img 
          v-if="glyph.ruta.endsWith('.png')"
          :src="glyph.ruta" 
          :alt="glyph.nombre" 
          @dragstart="onDragStart($event, glyph.ruta)" 
          draggable="true" 
          width="50" 
        />

        <object 
          v-else-if="glyph.ruta.endsWith('.svg')"
          :data="glyph.ruta" 
          type="image/svg+xml" 
          width="50" 
          height="50"
          class="draggable-svg-container"
          @mousedown="onDragStart($event, glyph.ruta)" 
          draggable="true"
        ></object>

        <span>{{ glyph.nombre }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
// Direct import of the JSON data. This is processed at build time.
import glyphsData from '~/data/glyphs.json';

const emit = defineEmits(['add-glyph']);
const allGlyphs = ref(glyphsData || []);
const searchTerm = ref('');

const filteredGlyphs = computed(() => {
  if (!searchTerm.value) {
    return allGlyphs.value;
  }
  return allGlyphs.value.filter(glyph => 
    glyph.nombre.toLowerCase().includes(searchTerm.value.toLowerCase())
  );
});

const onDragStart = (event, path) => {
  event.dataTransfer.setData('text/plain', path);
};
</script>

<style scoped>
.glyph-list-wrapper {
  padding: 10px;
  display: flex;
  flex-direction: column;
  height: 100%;
}
.search-input {
  width: 100%;
  padding: 8px;
  margin-bottom: 10px;
  box-sizing: border-box;
}
.glyph-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(80px, 1fr));
  gap: 15px;
  overflow-y: auto;
  flex-grow: 1;
}
.glyph-item {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  cursor: grab;
}
.glyph-item img,
.glyph-item object {
  margin-bottom: 5px;
  pointer-events: none; /* Prevent the image/object from capturing mouse events */
}
.glyph-item span {
  font-size: 12px;
  word-break: break-word;
}
</style>
