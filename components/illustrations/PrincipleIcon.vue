<script setup lang="ts">
defineProps<{
  kind: 'perceivable' | 'operable' | 'understandable' | 'robust'
}>()
</script>

<!-- 4つ並べて使うので、アクセントの色は使わない -->
<template>
  <SketchSvg box="0 0 56 40" :stroke-width="2.4">
    <template v-if="kind === 'perceivable'">
      <path d="M4 20 C12 9.5 26 8 34 20 C26 32 12 31 4 20 Z" />
      <path d="M14 20 C14 16.5 16.5 15 19 15 C22 15 24 17 24 20 C24 23 21.5 25 19 25 C16.5 25 14 23 14 20 Z" />
      <path d="M40 13.5 C44 17 44.3 23 40.5 27" />
      <path d="M46 9 C52.5 15 52.8 25.5 46.5 31.5" />
    </template>
    <template v-else-if="kind === 'operable'">
      <path d="M3 17 C14 16.5 26 16.5 36 17.5 C36.5 23 36 28 35.5 33 C25 33.5 14 33.3 3.5 33 C3 28 3.5 22 3 17 Z" />
      <path d="M8 23 L11 23 M16 23 L19 23.2 M24 23 L27 23 M31 23 L31.5 23" />
      <path d="M12 28.5 C17 28.3 22 28.6 27 28.4" />
      <path d="M42 16 C42 11 52 11 52 16 L52 30 C52 36 42 36 42 30 Z" />
      <path d="M47 12 L47 19" />
      <path d="M47 11.5 C47 6 44 4 40 4.5" />
    </template>
    <template v-else-if="kind === 'understandable'">
      <path d="M4 9 C18 8.5 34 8.7 48 9.5 C48.3 13.5 48 17 47.5 21 C34 21.5 18 21.3 4.5 21 C4 17 4.3 13 4 9 Z" />
      <path d="M6 27 L6 32" />
      <path d="M6 36.5 L6 36.7" />
      <path d="M12 31.5 C22 31 32 32 42 31.5" />
    </template>
    <template v-else>
      <path d="M3 6 C14 5.5 26 5.5 34 6.5 C34.3 15 34 24 33.5 32 C24 32.5 13 32.3 3.5 32 C3 23 3.3 14 3 6 Z" />
      <path d="M3.5 13 C14 12.5 24 13.5 33.8 13" />
      <path d="M7.5 9.5 L7.6 9.5 M11.5 9.5 L11.6 9.5" />
      <path d="M8 20 L22 20 M8 26 L18 26.3" />
      <path d="M38.5 29 C37.5 14 54 14 53 29" />
      <path d="M36.5 27.5 L40.5 27.5 L40.5 37 L36.5 37 Z" />
      <path d="M51 27.5 L55 27.5 L55 37 L51 37 Z" />
    </template>
  </SketchSvg>
</template>
