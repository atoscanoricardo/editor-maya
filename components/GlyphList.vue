<template>
  <div class="glyph-list-wrapper">
    <h3>Glifos</h3>
    <input type="text" v-model="searchTerm" placeholder="Buscar glifos..." class="search-input"/>
    <div class="glyph-grid">
      <!-- The drag logic is now on the parent div -->
      <div 
        v-for="glyph in filteredGlyphs" 
        :key="glyph.ruta" 
        class="glyph-item" 
        :title="glyph.nombre"
        draggable="true"
        @dragstart="onDragStart($event, glyph)"
      >
        <img 
          v-if="glyph.ruta.endsWith('.png')"
          :src="glyph.ruta" 
          :alt="glyph.nombre" 
          width="50" 
          class="glyph-image"
        />
        <object 
          v-else-if="glyph.ruta.endsWith('.svg')"
          :data="glyph.ruta" 
          type="image/svg+xml" 
          width="50" 
          height="50"
          class="glyph-image"
        ></object>

        <span>{{ glyph.nombre }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';

import glyphsData from '~/data/glyphs.json';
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

const onDragStart = (event, glyph) => {
  event.dataTransfer.setData('application/json', JSON.stringify(glyph));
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
  padding: 5px;
  border-radius: 4px;
}
.glyph-item:hover {
  background-color: #f0f0f0;
}
.glyph-image {
  margin-bottom: 5px;
  /* This is crucial so the parent div's drag event can fire */
  pointer-events: none; 
}
.glyph-item span {
  font-size: 12px;
  word-break: break-word;
  pointer-events: none; /* Also disable pointer events on the text */
}
</style>