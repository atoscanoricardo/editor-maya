<template>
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
import { ref, watch } from 'vue';

const props = defineProps({
  showGrid: Boolean,
  snapToGrid: Boolean,
  gridSize: Number
});

const emit = defineEmits(['update-grid-settings']);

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

const updateGrid = () => {
  console.log('GridSettingsPanel: Emitiendo actualización de rejilla:', gridSettings.value);
  emit('update-grid-settings', gridSettings.value);
};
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
