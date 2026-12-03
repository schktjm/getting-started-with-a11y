<script setup lang="ts">
withDefaults(defineProps<{
  box?: string
  strokeWidth?: number
}>(), {
  box: '0 0 120 96',
  strokeWidth: 2.5,
})
</script>

<!--
  挿絵の共通の土台。線の色・太さ・端の形をここでそろえる。
  どの挿絵も本文に同じことが書いてあるので、読み上げでは重ねないよう aria-hidden にしている。
  線はわざと少し揺らして描いている。整った図形にすると汎用アイコンの並びに見えてしまうため。
  アクセントの #00c4cc は、スライド1枚につき1か所までにしている。
-->
<template>
  <svg
    aria-hidden="true"
    :viewBox="box"
    fill="none"
    stroke="currentColor"
    :stroke-width="strokeWidth"
    stroke-linecap="round"
    stroke-linejoin="round"
    class="block h-auto shrink-0"
  >
    <slot />
  </svg>
</template>
