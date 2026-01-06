<script setup>
import AudioVisualizer from './components/AudioVisualizer.vue'
</script>

<template>
  <AudioVisualizer />
</template>

<style>
/* 全局样式重置 */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  -webkit-tap-highlight-color: transparent;
}

body {
  font-family: -apple-system, system-ui, sans-serif;
  background: linear-gradient(135deg, #FFB6C1 0%, #FFC0CB 50%, #FFE4E1 100%);
  min-height: 100vh;
  color: #8B4513;
  overflow-x: hidden;
}

#app {
  min-height: 100vh;
}
</style>
