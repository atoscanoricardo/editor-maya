<template>
  <svg class="editor-canvas" @dragover.prevent @drop="onDrop" @click="deselectGlyph">
    <!-- Grid Lines -->
    <g v-if="showGrid" class="grid-lines">
      <line 
        v-for="x in gridXLines" 
        :key="'x-' + x" 
        :x1="x" :y1="0" :x2="x" :y2="canvasHeight" 
        stroke="#ccc" stroke-width="1" 
      />
      <line 
        v-for="y in gridYLines" 
        :key="'y-' + y" 
        :x1="0" :y1="y" :x2="canvasWidth" :y2="y" 
        stroke="#ccc" stroke-width="1" 
      />
    </g>

    <!-- Glyphs -->
    <g 
      v-for="glyph in glyphs" 
      :key="glyph.id"
      :class="{ 'selected-glyph': selectedGlyphId === glyph.id }"
      class="glyph-group"
    >
      <image
        :href="glyph.src"
        :x="glyph.x"
        :y="glyph.y"
        :width="glyph.width"
        :height="glyph.height"
        :transform="`rotate(${glyph.rotation} ${glyph.x + glyph.width / 2} ${glyph.y + glyph.height / 2})`"
        @mousedown="startDrag(glyph, $event)"
        @click.stop="selectGlyph(glyph)" 
      />
    </g>
  </svg>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted, watch } from 'vue';

const props = defineProps({
  glyphs: Array,
  selectedGlyphId: [Number, null],
  showGrid: Boolean,
  snapToGrid: Boolean,
  gridSize: Number
});

const emit = defineEmits(['select-glyph', 'add-glyph', 'deselect-glyph']);

const draggingGlyph = ref(null);
const offset = ref({ x: 0, y: 0 });

// Canvas dimensions for grid drawing
const canvasWidth = ref(0);
const canvasHeight = ref(0);
const svgElement = ref(null); // Ref to the SVG element

const updateCanvasDimensions = () => {
  if (svgElement.value) {
    const rect = svgElement.value.getBoundingClientRect();
    canvasWidth.value = rect.width;
    canvasHeight.value = rect.height;
    // console.log('EditorCanvas: Dimensiones del lienzo actualizadas:', canvasWidth.value, 'x', canvasHeight.value);
  }
};

onMounted(() => {
  svgElement.value = document.querySelector('.editor-canvas');
  updateCanvasDimensions();
  window.addEventListener('resize', updateCanvasDimensions);

  // Initial log of props
  // console.log('EditorCanvas: Props iniciales:', {
  //   showGrid: props.showGrid,
  //   snapToGrid: props.snapToGrid,
  //   gridSize: props.gridSize
  // });
});

onUnmounted(() => {
  window.removeEventListener('resize', updateCanvasDimensions);
});

// Watch props for changes and log them
// watch(() => props.showGrid, (newVal) => console.log('EditorCanvas: showGrid cambió a', newVal));
// watch(() => props.snapToGrid, (newVal) => console.log('EditorCanvas: snapToGrid cambió a', newVal));
// watch(() => props.gridSize, (newVal) => console.log('EditorCanvas: gridSize cambió a', newVal));

// Computed properties for grid lines
const gridXLines = computed(() => {
  const lines = [];
  if (props.showGrid && props.gridSize > 0) {
    for (let i = 0; i < canvasWidth.value; i += props.gridSize) {
      lines.push(i);
    }
  }
  // console.log('EditorCanvas: gridXLines generadas:', lines.length);
  return lines;
});

const gridYLines = computed(() => {
  const lines = [];
  if (props.showGrid && props.gridSize > 0) {
    for (let i = 0; i < canvasHeight.value; i += props.gridSize) {
      lines.push(i);
    }
  }
  // console.log('EditorCanvas: gridYLines generadas:', lines.length);
  return lines;
});

const snap = (value) => {
  return Math.round(value / props.gridSize) * props.gridSize;
};

const startDrag = (glyph, event) => {
  draggingGlyph.value = glyph;
  offset.value.x = event.clientX - glyph.x;
  offset.value.y = event.clientY - glyph.y;
  document.body.style.cursor = 'grabbing';
  window.addEventListener("mousemove", onDrag);
  window.addEventListener("mouseup", stopDrag);
};

const onDrag = (event) => {
  if (draggingGlyph.value) {
    let newX = event.clientX - offset.value.x;
    let newY = event.clientY - offset.value.y;

    if (props.snapToGrid) {
      newX = snap(newX);
      newY = snap(newY);
    }

    draggingGlyph.value.x = newX;
    draggingGlyph.value.y = newY;
  }
};

const stopDrag = () => {
  draggingGlyph.value = null;
  document.body.style.cursor = 'default';
  window.removeEventListener("mousemove", onDrag);
  window.removeEventListener("mouseup", stopDrag);
};

const selectGlyph = (glyph) => {
  emit("select-glyph", glyph);
};

const deselectGlyph = () => {
  emit("deselect-glyph");
};

const onDrop = (event) => {
  event.preventDefault();
  const glyphDataString = event.dataTransfer.getData('application/json');
  if (glyphDataString) {
    const glyphData = JSON.parse(glyphDataString);
    const svgRect = event.currentTarget.getBoundingClientRect();
    let x = event.clientX - svgRect.left;
    let y = event.clientY - svgRect.top;

    // Center glyph on cursor
    x -= (glyphData.width || 100) / 2;
    y -= (glyphData.height || 100) / 2;

    if (props.snapToGrid) {
      x = snap(x);
      y = snap(y);
    }

    emit('add-glyph', { ...glyphData, x, y });
  }
};
</script>

<style scoped>
.editor-canvas {
  width: 100%;
  height: 100%;
  border: 1px solid #000;
  cursor: grab; /* Default cursor for the canvas */
}

.editor-canvas .glyph-group {
  cursor: grab; /* Cursor for individual glyphs */
}

/* Highlight for selected glyph */
.editor-canvas .selected-glyph image {
  filter: drop-shadow(0 0 8px rgba(0, 123, 255, 0.8)); /* Blue glow */
}
</style>