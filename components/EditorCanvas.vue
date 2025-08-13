<template>
  <svg class="editor-canvas" @dragover.prevent @drop="onDrop">
    <g v-for="glyph in glyphs" :key="glyph.id">
      <image
        :href="glyph.src"
        :x="glyph.x"
        :y="glyph.y"
        :width="glyph.width"
        :height="glyph.height"
        :transform="`rotate(${glyph.rotation} ${glyph.x + glyph.width / 2} ${
          glyph.y + glyph.height / 2
        })`"
        @mousedown="startDrag(glyph, $event)"
        @click="selectGlyph(glyph)"
      />
    </g>
  </svg>
</template>

<script setup>
// import { ref } from 'vue';

const props = defineProps({
  glyphs: Array,
});

const emit = defineEmits(['select-glyph', 'add-glyph']);

const draggingGlyph = ref(null);
const offset = ref({ x: 0, y: 0 });

const startDrag = (glyph, event) => {
  draggingGlyph.value = glyph;
  offset.value.x = event.clientX - glyph.x;
  offset.value.y = event.clientY - glyph.y;
  window.addEventListener("mousemove", onDrag);
  window.addEventListener("mouseup", stopDrag);
};

const onDrag = (event) => {
  if (draggingGlyph.value) {
    draggingGlyph.value.x = event.clientX - offset.value.x;
    draggingGlyph.value.y = event.clientY - offset.value.y;
  }
};

const stopDrag = () => {
  draggingGlyph.value = null;
  window.removeEventListener("mousemove", onDrag);
  window.removeEventListener("mouseup", stopDrag);
};

const selectGlyph = (glyph) => {
  emit("select-glyph", glyph);
};

const onDrop = (event) => {
  event.preventDefault();
  const path = event.dataTransfer.getData('text/plain');
  if (path) {
    const svgRect = event.target.getBoundingClientRect();
    const x = event.clientX - svgRect.left;
    const y = event.clientY - svgRect.top;
    emit('add-glyph', { src: path, x, y });
  }
};
</script>

<style scoped>
.editor-canvas {
  width: 100%;
  height: 100%;
  border: 1px solid #000;
}
</style>
