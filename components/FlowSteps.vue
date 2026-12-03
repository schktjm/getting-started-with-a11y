<script setup lang="ts">
defineProps<{
  steps: { title: string, body?: string }[]
}>()
</script>

<template>
  <!-- list-style: none にすると Safari + VoiceOver が一覧として扱わなくなるので、role="list" で戻している -->
  <ol role="list" class="!list-none !p-0 !m-0 grid grid-flow-col auto-cols-fr gap-10">
    <li
      v-for="(step, index) in steps"
      :key="step.title"
      class="!m-0 !p-0 !text-base !leading-normal"
    >
      <div class="flex items-center gap-4">
        <!-- 順番は ol が読み上げで伝えるので、見た目の番号は重複しないよう隠す -->
        <span aria-hidden="true" class="sub text-[2.75rem] leading-none font-light tabular-nums">{{ index + 1 }}</span>
        <!-- 矢印を列の間の余白まで伸ばし、次の番号の手前で止める -->
        <span v-if="index < steps.length - 1" aria-hidden="true" class="sub flex-1 flex items-center -mr-6">
          <span class="flex-1 border-t-[1.5px] border-current" />
          <svg class="w-2.5 h-3.5 -ml-2" viewBox="0 0 10 14" fill="none" stroke="currentColor" stroke-width="1.5">
            <polyline points="1,1 9,7 1,13" />
          </svg>
        </span>
      </div>
      <div class="mt-3 text-[1.5rem] font-bold leading-snug">
        {{ step.title }}
      </div>
      <div v-if="step.body" class="mt-2 text-lg leading-relaxed">
        {{ step.body }}
      </div>
    </li>
  </ol>
</template>
