<script setup lang="ts">
import { useSlideContext } from '@slidev/client'
import { computed } from 'vue'

// 章番号は global-top の章ラベルと同じ数え方（section レイアウトの出現順）にそろえる。
// export ではスライドごとに描画されるので、useNav() ではなく描画ごとに provide される $nav を使う
const { $nav, $page } = useSlideContext()

const chapterNumber = computed(() => {
  const index = $nav.value.slides
    .filter(route => route.meta.layout === 'section')
    .findIndex(route => route.no === $page.value)
  return index < 0 ? '' : String(index + 1).padStart(2, '0')
})
</script>

<template>
  <div class="slidev-layout section chapter-door w-full h-full grid">
    <div class="my-auto">
      <p class="chapter-door__number">
        {{ chapterNumber }}
      </p>
      <slot />
    </div>
  </div>
</template>
