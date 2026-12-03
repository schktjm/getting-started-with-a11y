<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(defineProps<{
  kind: 'inquiry' | 'requirements' | 'users'
  accent?: boolean
}>(), {
  accent: true,
})

// 3つを並べるスライドでは、アクセントが1枚に3か所になってしまうので消せるようにしている
const accentColor = computed(() => props.accent ? '#00c4cc' : 'currentColor')
</script>

<template>
  <SketchSvg>
    <template v-if="kind === 'inquiry'">
      <path d="M14 44 C34 43 56 43.5 76 44.5 C76.5 57 76 70 75.5 82 C55 83 33 82.5 14.5 82 C14 70 14.5 57 14 44 Z" />
      <path d="M14.5 45.5 C27 55 37 62 45 64.5 C53 62 63 55 75.5 46" />
      <path d="M63 10 C78 8.5 97 9 108 11 C109.5 20 109 29 108 37 C99 38 90 38 82 37.5 L72 43 L75 37 C70.5 37 66.5 37 63.5 36.5 C62 28 62 18 63 10 Z" />
      <g :stroke="accentColor">
        <path d="M80 19 C80 13.5 92 12.5 92 18.5 C92 22.5 86 23 86 27.5" />
        <path d="M86 32 L86 32.3" />
      </g>
    </template>
    <template v-else-if="kind === 'requirements'">
      <path d="M31 8 C48 7 64 7.5 78 8.5 L90 20 C90.5 42 90 66 89.5 88 C70 89 49 88.5 31.5 88 C31 62 30.5 34 31 8 Z" />
      <path d="M78 8.5 C78 13 78.5 17 78.5 20.5 C82 20.5 86 20.2 90 20" />
      <path d="M39 29 L47 29.5 L46.5 37 L39.5 37 Z" />
      <path d="M39 47 L47 47.5 L46.5 55 L39.5 55 Z" />
      <path d="M39 65 L47 65.5 L46.5 73 L39.5 73 Z" />
      <path d="M54 33.5 C62 33 72 33.5 80 33" />
      <path d="M54 51.5 C61 51 68 51.5 76 51" />
      <path d="M54 69.5 C62 69 70 69.5 79 69" />
      <!-- アクセントはチェックの印の1か所。済んだ項目を示す -->
      <g :stroke="accentColor">
        <path d="M40 32 L43 35.5 L50 25" />
        <path d="M40 50 L43 53.5 L50 43" />
      </g>
    </template>
    <template v-else>
      <path d="M15.5 42.5 C15.5 37 19.5 33.5 24.5 34 C29.5 34.5 32.5 38 32 43 C31.5 47.5 28 50.5 23.5 50 C19 49.5 15.5 47 15.5 42.5 Z" />
      <path d="M9 80 C9 65.5 16 57.5 24 57.5 C32.5 57.5 39 65 39 80" />
      <path d="M50 31.5 C50 24.5 55 20.5 60.5 21 C66.5 21.5 70.5 25.5 70 31.5 C69.5 37.5 65 41 59.5 40.5 C54 40 50 36.5 50 31.5 Z" />
      <path d="M43 80 C43.5 60 51 49 60 49 C69.5 49 77 60 77 80" />
      <path d="M88 46.5 C88 41.5 91.5 38 96.5 38.5 C101 39 104 42 103.5 47 C103 51.5 99.5 54 95.5 53.5 C91 53 88 50.5 88 46.5 Z" />
      <path d="M82 80 C82 67 88.5 60.5 96 60.5 C104 60.5 110.5 67 110 80" />
      <!-- アクセントは3人の足元をつなぐ線の1か所。特定の誰かだけを色で目立たせない -->
      <path :stroke="accentColor" d="M6 85 C40 84 80 86 114 84.5" />
    </template>
  </SketchSvg>
</template>
