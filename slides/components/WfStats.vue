<template>
  <div class="ws-top">
    <span class="wf-brand">Pit Assistant</span>
    <span class="r"><span class="wf-meta">Verlauf</span><span class="wf-meta">Einstellungen</span></span>
  </div>
  <div class="stats">
    <div class="stat" :class="{ on: active === 'all' }"><span class="num">6</span><span class="lbl">Stehen an</span></div>
    <div class="stat"><span class="num">2</span><span class="lbl"><i style="background:#86efac" />Bestätigt</span></div>
    <div class="stat"><span class="num">3</span><span class="lbl"><i style="border:1.5px solid #c8c8c8;box-sizing:border-box" />Noch anfragen</span></div>
    <div class="stat"><span class="num">2</span><span class="lbl"><i style="border:1.5px dashed #c4b5fd;box-sizing:border-box" />Vorschläge</span></div>
  </div>
</template>

<script setup lang="ts">
withDefaults(defineProps<{ active?: string }>(), { active: 'all' })
</script>
