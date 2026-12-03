<script setup lang="ts">
defineProps<{
  kind: 'screenreader' | 'lowvision'
}>()
</script>

<template>
  <SketchSvg box="0 0 160 110">
    <template v-if="kind === 'screenreader'">
      <path d="M28 14 C60 13 100 13.5 128 14.5 C128.5 34 128.3 54 127.5 74 C100 74.5 60 74.3 28.5 74 C28 54 28.3 34 28 14 Z" />
      <path d="M16 80 C60 79 100 79.5 140 80.5 L136 90 C100 90.5 60 90.3 20 90 Z" />
      <path d="M40 30 C60 29.5 80 30.5 100 30" />
      <path d="M40 42 C62 41.5 88 42.5 112 42" />
      <path d="M40 54 C54 53.5 70 54.5 86 54" />
      <g stroke="#00c4cc">
        <path d="M138 32 C144 38 144.5 46 138.5 52" />
        <path d="M146 25 C155 35 155.5 49 146.5 59" />
      </g>
    </template>
    <template v-else>
      <path d="M18 10 C60 9 100 9.5 142 10.5 C142.5 35 142.3 60 141.5 84 C100 85 60 84.5 18.5 84 C18 60 18.3 35 18 10 Z" />
      <path d="M72 85 L70 96 M88 85 L90 96" />
      <path d="M60 97.5 C74 96.5 88 97 100 98" />
      <path d="M30 26 C42 25.7 56 26.3 70 26" />
      <path d="M30 38 C40 37.7 54 38.3 66 38" />
      <path d="M30 50 C44 49.7 58 50.3 72 50" />
      <path d="M30 62 C38 61.7 50 62.3 60 62" />
      <path d="M80 46 C80 32 91 22 104 22 C117.5 22.5 128 33 128 46 C127.5 59.5 117 70 104 70 C90.5 69.5 80 59 80 46 Z" />
      <text x="104" y="57" text-anchor="middle" style="font-size: 30px; font-weight: 700" fill="currentColor" stroke="none">あ</text>
      <path d="M121 63 C126 68 131 73 137 79" />
    </template>
  </SketchSvg>
</template>
