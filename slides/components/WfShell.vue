<script setup lang="ts">
// Wireframes are laid out at a real desktop size (1280x600) and scaled down to fit the slide.
const props = withDefaults(defineProps<{ width?: number }>(), { width: 836 })
const scale = props.width / 1280
</script>

<template>
  <div :style="{ width: width + 'px', height: 600 * scale + 'px' }">
    <div class="wf-scale" :style="{ transform: `scale(${scale})` }">
      <div class="wf">
        <slot />
      </div>
    </div>
  </div>
</template>
