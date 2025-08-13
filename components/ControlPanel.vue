<template>
  <div v-if="glyph" class="control-panel">
    <h4>Edit Glyph</h4>
    <div>
      <label>Width:</label>
      <input type="number" v-model.number="editableGlyph.width" @input="update" />
    </div>
    <div>
      <label>Height:</label>
      <input type="number" v-model.number="editableGlyph.height" @input="update" />
    </div>
    <div>
      <label>Rotation:</label>
      <input type="range" min="0" max="360" v-model.number="editableGlyph.rotation" @input="update" />
      <span>{{ editableGlyph.rotation }}°</span>
    </div>
    <div>
      <button @click="bringForward">Bring Forward</button>
      <button @click="sendBackward">Send Backward</button>
      <button @click="deleteGlyph">Delete</button>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue';

const props = defineProps({
  glyph: Object,
});

const emit = defineEmits(['update-glyph', 'delete-glyph']);

const editableGlyph = ref(null);

watch(() => props.glyph, (newGlyph) => {
  editableGlyph.value = { ...newGlyph };
}, { immediate: true });

const update = () => {
  emit('update-glyph', editableGlyph.value);
};

const bringForward = () => {
  // This will be handled in the parent component by reordering the array
  // For now, we just emit an event
  emit('update-glyph', { ...editableGlyph.value, zIndex: 'forward' });
};

const sendBackward = () => {
  // This will be handled in the parent component by reordering the array
  // For now, we just emit an event
  emit('update-glyph', { ...editableGlyph.value, zIndex: 'backward' });
};

const deleteGlyph = () => {
  emit('delete-glyph', editableGlyph.value.id);
};

</script>

<style scoped>
.control-panel {
  padding: 10px;
}
.control-panel div {
  margin-bottom: 10px;
}
</style>