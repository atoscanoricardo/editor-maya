<template>
  <div v-if="glyph" class="control-panel">
    <h4>Editar Glifo</h4>
    <div>
      <label>X:</label>
      <input type="number" v-model.number="editableGlyph.x" @input="update" />
    </div>
    <div>
      <label>Y:</label>
      <input type="number" v-model.number="editableGlyph.y" @input="update" />
    </div>
    <div>
      <label>Ancho:</label>
      <input type="number" v-model.number="editableGlyph.width" @input="update" />
    </div>
    <div>
      <label>Alto:</label>
      <input type="number" v-model.number="editableGlyph.height" @input="update" />
    </div>
    <div>
      <label>Rotación:</label>
      <input type="range" min="0" max="360" v-model.number="editableGlyph.rotation" @input="update" />
      <span>{{ editableGlyph.rotation }}°</span>
    </div>
    <div>
      <button @click="bringForward" :disabled="isAtFront">Traer Adelante</button>
      <button @click="sendBackward" :disabled="isAtBack">Enviar Atrás</button>
      <button @click="deleteGlyph">Eliminar</button>
    </div>
  </div>

  <div class="control-panel">
    <h4>Configuración de Rejilla</h4>
    <div>
      <input type="checkbox" id="showGrid" v-model="gridSettings.showGrid" @change="updateGrid" />
      <label for="showGrid">Mostrar Rejilla</label>
    </div>
    <div>
      <input type="checkbox" id="snapToGrid" v-model="gridSettings.snapToGrid" @change="updateGrid" />
      <label for="snapToGrid">Ajustar a Rejilla</label>
    </div>
    <div>
      <label for="gridSize">Espaciado:</label>
      <input type="number" id="gridSize" v-model.number="gridSettings.gridSize" @input="updateGrid" min="10" step="10" />
    </div>
  </div>
</template>

<script setup>
import { ref, watch, computed } from 'vue';

const props = defineProps({
  glyph: Object,
  allGlyphs: Array,
  // New props for grid settings
  showGrid: Boolean,
  snapToGrid: Boolean,
  gridSize: Number
});

const emit = defineEmits(['update-glyph', 'delete-glyph', 'update-grid-settings']);

const editableGlyph = ref(null);

// Reactive state for grid settings
const gridSettings = ref({
  showGrid: props.showGrid,
  snapToGrid: props.snapToGrid,
  gridSize: props.gridSize
});

// Watch for changes in props and update local gridSettings
watch(() => props.showGrid, (newVal) => { gridSettings.value.showGrid = newVal; });
watch(() => props.snapToGrid, (newVal) => { gridSettings.value.snapToGrid = newVal; });
watch(() => props.gridSize, (newVal) => { gridSettings.value.gridSize = newVal; });

watch(() => props.glyph, (newGlyph) => {
  editableGlyph.value = { ...newGlyph };
}, { immediate: true });

const update = () => {
  emit('update-glyph', editableGlyph.value);
};

const updateGrid = () => {
  emit('update-grid-settings', gridSettings.value);
};

const bringForward = () => {
  emit('update-glyph', { ...editableGlyph.value, zIndex: 'forward' });
};

const sendBackward = () => {
  emit('update-glyph', { ...editableGlyph.value, zIndex: 'backward' });
};

const deleteGlyph = () => {
  emit('delete-glyph', editableGlyph.value.id);
};

// Computed properties to determine if buttons should be disabled
const isAtFront = computed(() => {
  if (!props.glyph || !props.allGlyphs || props.allGlyphs.length === 0) return true;
  const index = props.allGlyphs.findIndex(g => g.id === props.glyph.id);
  return index === props.allGlyphs.length - 1; // Is it the last element?
});

const isAtBack = computed(() => {
  if (!props.glyph || !props.allGlyphs || props.allGlyphs.length === 0) return true;
  const index = props.allGlyphs.findIndex(g => g.id === props.glyph.id);
  return index === 0; // Is it the first element?
});

</script>

<style scoped>
.control-panel {
  padding: 10px;
  margin-bottom: 20px; /* Add some space between panels */
  border: 1px solid #eee; /* Add a subtle border to separate sections */
  border-radius: 5px;
}
.control-panel h4 {
  margin-top: 0;
  padding-bottom: 5px;
  border-bottom: 1px solid #eee;
  margin-bottom: 10px;
}
.control-panel div {
  margin-bottom: 10px;
  display: flex;
  align-items: center;
}
.control-panel label {
  margin-right: 10px;
  min-width: 80px; /* Align labels */
}
.control-panel input[type="number"],
.control-panel input[type="range"] {
  flex-grow: 1;
}
.control-panel input[type="checkbox"] {
  margin-right: 5px;
  min-width: unset; /* Override min-width for checkboxes */
}
.control-panel button {
  margin-right: 5px;
  padding: 8px 12px;
  cursor: pointer;
}
</style>