<script setup lang="ts">
import { useNav, useSlideContext } from '@slidev/client'
import { computed } from 'vue'

const { prev, next } = useNav()

// export（PDF / PNG）では global-top がスライドごとに描画されるが、useNav() は常に 1 ページ目を指したままになる。
// そのスライド自身の位置は、描画ごとに provide される $nav からしか取れないので、章の判定とページ番号はこちらを使う。
const { $nav } = useSlideContext()

// 章扉の見出しには <span> や <br/> が混ざるので、DOMParser でタグを落としつつ実体参照も戻す。
// <br/> は textContent に何も残さないので、日本語がそのままつながる。
function toPlainText(html: string) {
  return new DOMParser().parseFromString(html, 'text/html').body.textContent?.trim() ?? ''
}

// slides.md に章名を二重に書かなくて済むよう、章扉の見出しから作る。
// build 時は meta.slide の本文（content / raw）が空になるが、title は残るのでそれを使う。
const chapters = computed(() =>
  $nav.value.slides
    .filter(route => route.meta.layout === 'section')
    .map((route, index) => ({
      no: route.no,
      number: String(index + 1).padStart(2, '0'),
      title: toPlainText(route.meta.slide.title ?? ''),
    })),
)

const currentChapter = computed(() => {
  const { currentLayout, currentSlideNo } = $nav.value
  if (currentLayout === 'section' || currentLayout === 'end')
    return undefined
  return chapters.value.findLast(chapter => chapter.no < currentSlideNo)
})

// 章の中の「どの場合の話か」は章扉から作れないので、スライドごとに frontmatter の case で指定する。
// build 時に空になるのは本文だけで、frontmatter は残る
const currentCase = computed(() => {
  const { slides, currentSlideNo } = $nav.value
  const value = slides.find(route => route.no === currentSlideNo)?.meta.slide?.frontmatter?.case
  return typeof value === 'string' && value !== '' ? value : undefined
})
</script>

<template>
  <button class="absolute left-0 inset-y-0 w-16 cursor-pointer" @click="prev()">
    <span class="sr-only">
      前のスライドへ
    </span>
  </button>
  <button class="absolute right-0 inset-y-0 w-16 cursor-pointer" @click="next()">
    <span class="sr-only">
      次のスライドへ
    </span>
  </button>
  <!-- 章の扉は地色が濃いグレーなので、ページ番号も白にする。
       opacity で薄めるとコントラスト比が下がる（白地で約 4.9:1）ので、薄めずに色で指定している（白地 #5c5c5c で約 6.7:1、ダーク #121212 地の #bdbdbd で約 10:1） -->
  <div class="absolute bottom-12 right-4 text-sm text-[#5c5c5c] dark:text-[#bdbdbd]" :class="{ '!text-white': $nav.currentLayout === 'section' }">
    {{ $nav.currentPage }}
  </div>
  <Transition name="chapter-label">
    <div v-if="currentChapter" :key="currentChapter.no" class="chapter-label">
      <span class="chapter-label__chapter">
        <span class="chapter-label__number">{{ currentChapter.number }}</span>
        <span class="chapter-label__title">{{ currentChapter.title }}</span>
      </span>
      <template v-if="currentCase">
        <span aria-hidden="true" class="chapter-label__separator">/</span>
        <span class="chapter-label__case">{{ currentCase }}</span>
      </template>
    </div>
  </Transition>
</template>

<style scoped>
.chapter-label {
  --chapter-label-text: #5c5c5c;
  /* 本文の .marker と同じ青緑。帯の上に章名の文字が載るので、文字とのコントラスト比 4.5:1 を保てる濃さにしている（ライト 4.77:1） */
  --chapter-label-marker: rgb(0 196 204 / 0.4);

  position: absolute;
  top: 1.25rem;
  left: 3.5rem;
  display: flex;
  align-items: baseline;
  gap: 0.625rem;
  max-width: calc(100% - 7rem);
  line-height: 1;
  /* 左端の「前のスライドへ」ボタンと重なるため、クリックを下に通す */
  pointer-events: none;
}

/* マーカーは章番号と章名だけにかける。幅が足りないときに縮むのもこちらで、ケースの表示は切らない */
.chapter-label__chapter {
  display: flex;
  align-items: baseline;
  gap: 0.5rem;
  min-width: 0;
  padding-inline: 0.125rem;
  background-image: linear-gradient(transparent 50%, var(--chapter-label-marker) 50%);
}

.chapter-label__separator,
.chapter-label__case {
  flex: none;
  color: var(--chapter-label-text);
  font-size: 0.875rem;
  white-space: nowrap;
}

:global(.dark .chapter-label) {
  /* 章名はマーカーの上に載るので、マーカーを重ねた地（約 #0d484a）でも 7:1 を超える明るさにしている（約 7.1:1、マーカーのない所では約 12.9:1） */
  --chapter-label-text: #d6d6d6;
  /* ダークでは本文の 0.4 だと章名とのコントラスト比が下がるので、マーカーを薄くしている */
  --chapter-label-marker: rgb(0 196 204 / 0.3);
}

.chapter-label__number {
  flex: none;
  color: var(--chapter-label-text);
  font-size: 0.875rem;
  font-weight: 700;
  font-variant-numeric: tabular-nums;
}

.chapter-label__title {
  min-width: 0;
  overflow: hidden;
  color: var(--chapter-label-text);
  font-size: 0.875rem;
  font-weight: 700;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.chapter-label-enter-active,
.chapter-label-leave-active {
  transition: opacity 0.3s ease;
}

.chapter-label-enter-from,
.chapter-label-leave-to {
  opacity: 0;
}
</style>
