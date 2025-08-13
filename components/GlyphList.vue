<template>
  <div class="glyph-list-wrapper">
    <h3>Glifos</h3>
    <input type="text" v-model="searchTerm" placeholder="Buscar glifos..." class="search-input"/>
    <div class="glyph-grid">
      <div v-for="glyph in filteredGlyphs" :key="glyph.ruta" class="glyph-item" :title="glyph.nombre">
        <img 
          :src="glyph.ruta" 
          :alt="glyph.nombre" 
          @dragstart="onDragStart($event, glyph.ruta)" 
          draggable="true" 
          width="50" 
        />
        <span>{{ glyph.nombre }}</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';

const emit = defineEmits(['add-glyph']);
const allGlyphs = ref([]);
const searchTerm = ref('');

onMounted(async () => {
  console.log("GlyphList: Montando componente. Intentando cargar /glyphs.json...");
  try {
    const { data, error } = await useFetch('/glyphs.json');
    console.log("GlyphList: La petición Fetch ha finalizado.");

    if (error.value) {
      console.error("GlyphList: Error al cargar glyphs.json:", error.value);
      return;
    }
    
    if (data.value) {
      console.log("GlyphList: Datos recibidos de glyphs.json:", data.value);
      allGlyphs.value = data.value;
    } else {
      console.warn("GlyphList: No se recibieron datos de glyphs.json, pero no hubo un error explícito.");
    }
  } catch (e) {
    console.error("GlyphList: Ocurrió una excepción en el bloque try/catch:", e);
  }
});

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
}
.glyph-item img {
  cursor: grab;
  margin-bottom: 5px;
}
.glyph-item span {
  font-size: 12px;
  word-break: break-word;
}
</style>