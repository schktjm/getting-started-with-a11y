<script setup lang="ts">
defineProps<{
  kind: 'scope' | 'pages' | 'environment'
}>()
</script>

<template>
  <SketchSvg box="0 0 48 48" :stroke-width="2.4">
    <template v-if="kind === 'scope'">
      <path stroke-dasharray="3.5 4" d="M4 13 C18 12.5 32 12.5 44 13.5 C44.5 24 44 34 43.5 44 C30 44.5 16 44.3 4.5 44 C4 34 4.3 24 4 13 Z" />
      <path d="M10 20 C14 19.8 18 19.8 22 20.2 L21.7 38 C18 38.2 14 38.1 10.3 38 Z" />
      <path d="M26 20 C30 19.8 34 19.8 38 20.2 L37.7 38 C34 38.2 30 38.1 26.3 38 Z" />
      <path d="M36 3 L36 16" />
      <path d="M36 3.5 C39 3 42 5 45.5 4 L44.5 10 C41.5 11 39 9 36 10" />
    </template>
    <template v-else-if="kind === 'pages'">
      <path d="M3 17 C6.5 16.8 10.5 16.8 14 17.2 L13.7 33 C10.5 33.2 6.5 33.1 3.3 33 Z" />
      <path d="M18.5 7 C22 6.8 26 6.8 29.5 7.2 L29.2 23 C26 23.2 22 23.1 18.8 23 Z" />
      <path d="M34 17 C37.5 16.8 41.5 16.8 45 17.2 L44.7 33 C41.5 33.2 37.5 33.1 34.3 33 Z" />
      <path d="M6 22 L11 22 M21.5 12 L26.5 12 M37 22 L42 22" />
      <path stroke="#00c4cc" d="M18 34 L22.5 38.5 L31 28" />
    </template>
    <template v-else>
      <path d="M5 10 C14 9.5 23 9.5 31 10.5 C31.3 17 31 23 30.5 29 C22 29.5 13 29.3 5.5 29 C5 23 5.3 16 5 10 Z" />
      <path d="M1.5 33 C12 32.5 23 32.5 34 33.5 L32 37 C23 37.5 12 37.5 3.5 37 Z" />
      <path d="M36.5 15 C40 14.8 43 14.8 46.5 15.2 C46.8 23 46.5 31 46 39 C43 39.2 40 39.2 37 39 C36.5 31 36.8 23 36.5 15 Z" />
      <path d="M40 35.5 L43 35.5" />
    </template>
  </SketchSvg>
</template>
