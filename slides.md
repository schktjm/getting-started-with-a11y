---
theme: default
htmlAttrs:
  lang: ja
favicon: ./public/profile-circle.png
title: 明日から始めるアクセシビリティ
class: text-center
drawings:
  persist: false
transition: slide-left
duration: 30min
download: false
record: false
selectable: true
timer: stopwatch
fonts:
  sans: Noto Sans JP
seoMeta:
  ogTitle: 明日から始めるアクセシビリティ
  ogDescription: MTDDC 2026 登壇スライド
  ogUrl: https://slides.schktjm.com/getting-started-with-a11y/
  ogImage: https://slides.schktjm.com/getting-started-with-a11y/og-image.png
  twitterCard: summary_large_image
  twitterSite: schktjm
  twitterImage: https://slides.schktjm.com/getting-started-with-a11y/og-image.png
---


<!-- タイトルとサブタイトルの塊は、下の帯を除いた範囲の上下中央に置く。登壇者の情報はその下にまとめて寄せる -->
<div class="absolute inset-x-0 top-0 bottom-[2.5rem] flex flex-col items-center justify-center">
<h1 class="!mb-0">明日から始めるアクセシビリティ</h1>
<p class="!text-[1.75rem] !mt-2 !mb-0 whitespace-nowrap">
〜クライアントに「いいかんじにしてください」と言われたら？〜
</p>
</div>

<div class="absolute inset-x-0 bottom-[4.5rem] flex flex-col items-center">
<p class="!my-0">SmartHR アクセシビリティエンジニア/アクセシビリティスペシャリスト</p>
<p class="!mt-1 !mb-0">たじまん</p>
<p class="!mt-1 !mb-0 !text-lg !font-normal">@MTDDC Meetup TOKYO 2026/12/05</p>
</div>





---
layout: center
---

<ul role="list" class="!list-none !p-0 !m-0 flex items-end justify-center gap-20">
<li class="!ml-0 !pl-0 flex flex-col items-center"><PhotoShareScene kind="camera" class="w-[13rem]" /><div class="mt-4 !text-[2rem] font-bold">写真撮影 OK</div></li>
<li class="!ml-0 !pl-0 flex flex-col items-center"><PhotoShareScene kind="sns" class="w-[13rem]" /><div class="mt-4 !text-[2rem] font-bold">SNS 投稿 OK</div></li>
</ul>

<!--
写真撮影、SNS への投稿は OK です。
-->


---
layout: two-cols-header
---

## 自己紹介

::left::

- たじまんです (tajiman, schktjm)
- SmartHR プロダクトデザイン統括本部 Accessibility部 推進ユニット長
- アクセシビリティスペシャリスト / アクセシビリティエンジニア
- Metaが出したMuseというAI Agentにドはまりし、全てを決めてもらっています

::right::

<figure class="!my-0">
  <!-- 本人の写真を手前に置き、インターネット上のすがた（アイコン）に少し重ねる -->
  <div class="relative w-[360px] h-[270px] mx-auto">
    <img
      src="./public/profile-circle.png"
      alt="インターネット上のすがた：猫耳のついたストロベリーアイスクリーム"
      class="absolute right-0 top-0 !w-[200px]"/>
    <img
      src="/images/tajiman-photo.jpg"
      alt="たじまんの写真"
      class="absolute left-0 bottom-0 w-[200px] h-[200px] rounded-full object-cover border-4 border-white dark:border-[#121212]"/>
  </div>
  <figcaption class="!text-center !mt-3">たじまんと、インターネット上のすがた</figcaption>
</figure>

<!--
目安 3分（はじめに全体：自己紹介〜専門用語について） / 話し手を知ってもらい、本編で使う言葉の前提をそろえる。

- 近況
-->

---

## 今日のゴール

クライアントから「アクセシビリティ対応してほしい」と言われた時に、<br/>何をすればいいかわかる！

<!--
医療モデルは、個人の心身機能の低下や疾患など、本人の側にあるとみなす考え方

社会モデルは、個人の特性そのものではなく、物理的・制度的・情報的・意識的なバリア（社会的障壁）とのミスマッチによって生じるとみなす考え方

この登壇では、
-->

---

## 社会モデルの考え方で “障害” と表現している

<!-- 見出しの上に見せるが、見出しを先頭の要素にしておかないと、テーマの余白の打ち消しが効かずスライド全体が下にずれる -->
<p class="sub absolute left-14 top-8 !m-0 !text-xl !font-bold">はじまるまえに</p>

<div class="grid grid-cols-2 mt-6">
<div class="pr-10">
<DisabilityModelScene kind="medical" class="w-[17rem]" />
<div class="mt-5 sub text-xl font-bold">医療モデル</div>
<div class="mt-2 text-[1.75rem] font-bold leading-snug">障害は個人の<br/>心身の機能にある</div>
<p class="sub !mt-3 !text-xl !font-normal !leading-normal">「歩けないこと」が問題とされ、<br/>治療やリハビリで本人が克服する</p>
</div>
<div class="pl-10 border-l border-[#949494] dark:border-[#8a8a8a]">
<DisabilityModelScene kind="social" class="w-[17rem]" />
<div class="mt-5 sub text-xl font-bold">社会モデル</div>
<div class="mt-2 text-[1.75rem] font-bold leading-snug">障害は社会の側にある<br/>障壁（バリア）から生まれる</div>
<p class="sub !mt-3 !text-xl !font-normal !leading-normal">「段差があること」が障壁で、<br/>社会が障壁を取り除く</p>
</div>
</div>

<!--
医療モデルは、個人の心身機能の低下や疾患など、本人の側にあるとみなす考え方

社会モデルは、個人の特性そのものではなく、物理的・制度的・情報的・意識的なバリア（社会的障壁）とのミスマッチによって生じるとみなす考え方

このスライドでは、社会モデルの考え方で「障害」という表現を使います。
-->

---

## このスライド内の用語について

<dl class="!m-0 !mt-4 border-b border-[#949494] dark:border-[#8a8a8a]">
<div class="grid grid-cols-[14rem_1fr] items-baseline py-5 border-t border-[#949494] dark:border-[#8a8a8a]">
<dt class="text-[1.375rem] font-bold">WCAG・JIS試験</dt>
<dd class="sub !m-0 text-base !leading-relaxed">どちらもアクセシビリティ品質を判定する品質基準。<br />W3Cという団体が作っている国際的な基準のWCAGと、日本産業規格JIS X 8341-3:2016<br/>（JIS は WCAG 2.0 と同じ内容）</dd>
</div>
<div class="grid grid-cols-[14rem_1fr] items-baseline py-5 border-t border-[#949494] dark:border-[#8a8a8a]">
<dt class="text-[1.375rem] font-bold">WAIC</dt>
<dd class="sub !m-0 text-base !leading-relaxed">ウェブアクセシビリティ基盤委員会。<br/>WCAGの日本語訳や、試験の進め方のガイドラインを公開している</dd>
</div>
<div class="grid grid-cols-[14rem_1fr] items-baseline py-5 border-t border-[#949494] dark:border-[#8a8a8a]">
<dt class="text-[1.375rem] font-bold">達成基準</dt>
<dd class="sub !m-0 text-base !leading-relaxed">満たすべき具体的な条件。JIS X 8341-3:2016 では61個<br/>（例：画像に代替テキストがある）</dd>
</div>
</dl>

<!--
- WCAG・JIS試験: 国際・日本の規格にそって行うアクセシビリティ試験のこと


- WAIC：WCAGの日本語訳をしてくれている団体

- 達成基準：満たすべき具体的な条件、たとえば「画像に代替テキストがある」などです。
-->

---
layout: section
---

# <span class="!text-[2rem]">クライアントから</span><br/>「アクセシビリティも気になります」<br/>と言われたら？

<!--
目安 2分 / 架空のクライアントとの会話から始め、「何から調べて、どう提案すればいいか」という問いを共有する。
-->

---

## とある打ち合わせ

<p class="!text-lg !font-normal !mt-0 !mb-5 text-[#5c5c5c] dark:text-[#b3b3b3]">企業サイトのリニューアルについて、あなたはクライアントと打ち合わせをしている。</p>

<v-clicks>

<ul role="list" class="!list-none !p-0 !m-0 flex flex-col gap-3">
<li class="!ml-0 !pl-0 !text-xl !leading-relaxed flex items-start gap-4"><b class="shrink-0 w-[7.5rem] mt-0.5 rounded-full py-0.5 text-center !text-base bg-[#ebebeb] text-[#333] dark:bg-[#3a3a3a] dark:text-[#eee]">クライアント<span class="sr-only">：</span></b><span>今回のリニューアル、アクセシビリティにも対応したいと思っています。</span></li>
<li class="!ml-0 !pl-0 !text-xl !leading-relaxed flex items-start gap-4"><b class="shrink-0 w-[7.5rem] mt-0.5 rounded-full py-0.5 text-center !text-base bg-[#00767c] text-white dark:bg-[#3fd6dc] dark:text-[#0b1f20]">あなた<span class="sr-only">：</span></b><span>承知しました。具体的には、どんな対応をイメージされていますか？</span></li>
<li class="!ml-0 !pl-0 !text-xl !leading-relaxed flex items-start gap-4"><b class="shrink-0 w-[7.5rem] mt-0.5 rounded-full py-0.5 text-center !text-base bg-[#ebebeb] text-[#333] dark:bg-[#3a3a3a] dark:text-[#eee]">クライアント<span class="sr-only">：</span></b><span>そこがまだよく分かっていないんですが、いいかんじにしてください。</span></li>
</ul>

</v-clicks>

<!--
場面： 企業サイトのリニューアルについて、制作会社とクライアントが打ち合わせをしている。

クライアント：今回のリニューアル、アクセシビリティにも対応したいと思っています。
あなた：承知しました。具体的には、どんな対応をイメージされていますか？
クライアント：そこがまだよく分かっていないんですが、いいかんじにしてください。
-->

---
layout: center
---

## 何から調べて、どう提案すればいいんだろう？

<!--
→ 何から調べて、どう提案すればいいんだろう？
-->


---
layout: section
---

# まず、アクセシビリティは<br/>誰のどんなことを扱うのか

<!--
目安 2分 / 定義と、スクリーンリーダーと入力欄の例で、アクセシビリティが誰のどんなことを扱うのかをつかむ。
-->


---

## アクセシビリティとは

<dl class="!m-0 flex flex-col gap-10">
<div>
<dt class="sub text-xl font-bold">簡単にいうと</dt>
<dd class="!m-0 mt-2 text-[2.25rem] font-bold leading-snug">使える状況の幅を増やすためのもの</dd>
</div>
<div>
<dt class="sub text-xl font-bold">ウェブアクセシビリティとは</dt>
<dd class="!m-0 mt-2 text-[2.25rem] font-bold leading-snug">ウェブサイトを、障害の有無に関係なく<br/>使えるようにすること</dd>
</div>
</dl>

<!--
- アクセシビリティっていうのは簡単にいうと使える状況の幅を増やすためのものだよ
- ウェブに置けるアクセシビリティは、そのウェブサイトを障害の有無に関係なく使えるようにするというやつだよ
-->

---

## たとえば、目が見えない人のウェブの使い方

<p class="!mt-0">目が見えない人の中には、スクリーンリーダーを使って<br/>ウェブサイトを操作する人がいる</p>

<p class="!mt-8 !text-[2.25rem] grid grid-cols-[auto_auto_auto_auto_auto] justify-start items-end gap-x-6">
<span class="flex flex-col items-center gap-3"><ScreenReaderScene kind="screen" class="w-[8.5rem]" />画面の情報を</span>
<span aria-hidden="true" class="sub !font-normal">→</span>
<span class="flex flex-col items-center gap-3"><ScreenReaderScene kind="voice" class="w-[8.5rem]" />音声で聞きながら</span>
<span aria-hidden="true" class="sub !font-normal">→</span>
<span class="flex flex-col items-center gap-3"><ScreenReaderScene kind="keyboard" class="w-[8.5rem]" />操作する</span>
</p>

<!--
- たとえば、目が見えない人の中には、スクリーンリーダーを使って、画面の情報を音声で聞きながらウェブサイトを操作する人がいます。
-->


---

## 入力欄に名前がないと…

<div class="grid grid-cols-2">
<div class="pr-10">
<div class="h-[4.75rem] flex flex-col justify-end" aria-hidden="true"><span class="flex items-center w-64 h-11 px-3 rounded border-2 border-[#767676] dark:border-[#8a8a8a]"><span class="w-[2px] h-6 bg-current"></span></span></div>
<p class="!mt-4 !mb-8 flex items-baseline gap-3"><span class="sub !text-base">読み上げ</span><span class="text-2xl font-bold">「編集」</span></p>
<div class="sub text-xl font-bold">ラベル（名前）がない</div>
<div class="mt-2 text-[1.75rem] font-bold leading-snug">何を入力する欄なのか<br/>分からない</div>
</div>
<div class="pl-10 border-l border-[#949494] dark:border-[#8a8a8a]">
<div class="h-[4.75rem] flex flex-col justify-end gap-1.5" aria-hidden="true"><span class="text-base font-bold leading-none">メールアドレス</span><span class="flex items-center w-64 h-11 px-3 rounded border-2 border-[#767676] dark:border-[#8a8a8a]"><span class="w-[2px] h-6 bg-current"></span></span></div>
<p class="!mt-4 !mb-8 flex items-baseline gap-3"><span class="sub !text-base">読み上げ</span><span class="text-2xl font-bold">「メールアドレス、編集」</span></p>
<div class="sub text-xl font-bold">ラベルや役割が伝わる</div>
<div class="mt-2 text-[1.75rem] font-bold leading-snug">入力しやすくなる</div>
</div>
</div>

<p class="sub !text-sm !mt-8">※ 読み上げは NVDA の場合</p>

<!--
入力欄にラベル（名前）がないと、何を入力する欄なのか分かりません。ラベルや役割が伝わるようにすると、入力しやすくなります。
-->

---
layout: section
---

# アクセシビリティは何をもって<br/>「対応する」と言えるの？

<!--
さて、アクセシビリティがざっくりわかったので、何といえば「対応する」といえるのか知っていきたいと思います
-->

---

## まず、クライアントの目的を確認する

<p class="!mt-0 !text-xl !font-normal">一口にアクセシビリティ対応といっても、<br/>何をしたいかは人によってさまざま</p>

<div class="mt-6 grid grid-cols-[1fr_auto] items-center gap-8">
<ul class="sub !m-0 flex flex-col gap-1">
<li class="!text-lg">高齢者を含む、幅広い利用者に使いやすくしたい</li>
<li class="!text-lg">サイトの利用者として、特定の障害がある人を想定している</li>
<li class="!text-lg">利用者からの問い合わせを解消したい</li>
<li class="!text-lg">法令や社内方針への対応を進めたい</li>
<li class="!text-lg">取引先や発注元の要件を満たしたい</li>
<li class="!text-lg">自社の取り組みや姿勢を示したい</li>
</ul>
<HearingScene class="w-[10rem] mr-4" />
</div>

<!--
アクセシビリティを対応すると一言でも言っても、クライアントが何をしたいかは状況によって異なります。まず、クライアントの目的を確認しましょう。
-->

---

## アクセシビリティをやりたい様々な目的

<ol role="list" class="!list-none !p-0 !m-0 grid grid-cols-3 gap-6">
<li v-click class="!m-0 !p-0 !text-base !leading-normal">
<PurposeScene kind="users" class="w-[6.5rem]" :accent="false" />
<div class="mt-3 grid grid-cols-[1.25rem_1fr] items-baseline">
<span aria-hidden="true" class="sub text-[1.5rem] leading-none font-light tabular-nums">1</span>
<h3 class="!m-0 !text-[1.125rem] !leading-snug">多様なユーザーが利用できる<br/>状態を目指している場合</h3>
<ul role="list" class="col-start-2 !list-none !p-0 !m-0 !mt-2 flex flex-col gap-2">
<li class="sub !m-0 !p-0 !text-base !leading-snug">高齢者を含む、幅広い利用者に使いやすくしたい</li>
</ul>
</div>
</li>
<li v-click class="!m-0 !p-0 !text-base !leading-normal">
<PurposeScene kind="inquiry" class="w-[6.5rem]" :accent="false" />
<div class="mt-3 grid grid-cols-[1.25rem_1fr] items-baseline">
<span aria-hidden="true" class="sub text-[1.5rem] leading-none font-light tabular-nums">2</span>
<h3 class="!m-0 !text-[1.125rem] !leading-snug">誰やどんな困り事へ<br/>対応するが、明確な場合</h3>
<ul role="list" class="col-start-2 !list-none !p-0 !m-0 !mt-2 flex flex-col gap-2">
<li class="sub !m-0 !p-0 !text-base !leading-snug">サイトの利用者として、特定の障害がある人を想定している</li>
<li class="sub !m-0 !p-0 !text-base !leading-snug">利用者からの問い合わせを解消したい</li>
</ul>
</div>
</li>
<li v-click class="!m-0 !p-0 !text-base !leading-normal">
<PurposeScene kind="requirements" class="w-[6.5rem]" :accent="false" />
<div class="mt-3 grid grid-cols-[1.25rem_1fr] items-baseline">
<span aria-hidden="true" class="sub text-[1.5rem] leading-none font-light tabular-nums">3</span>
<h3 class="!m-0 !text-[1.125rem] !leading-snug">調達要件や社内方針へ<br/>対応するための場合</h3>
<ul role="list" class="col-start-2 !list-none !p-0 !m-0 !mt-2 flex flex-col gap-2">
<li class="sub !m-0 !p-0 !text-base !leading-snug">法令や社内方針への対応を進めたい</li>
<li class="sub !m-0 !p-0 !text-base !leading-snug">取引先や発注元の<br/>要件を満たしたい</li>
<li class="sub !m-0 !p-0 !text-base !leading-snug">自社の取り組みや姿勢を示したい</li>
</ul>
</div>
</li>
</ol>

<!--
1. 様々なユーザーが利用できる」という状態を目指している場合

2. 障害のあるユーザーからの問い合わせが来た場合や、ユーザーに特定の障害がある人を想定している場合

3. 調達要件や、社内方針へ対応するための場合
-->

---
case: "1 多様なユーザー"
---

<h2 class="!text-[2rem]">1. 多様なユーザーが利用できる状態を目指している場合</h2>

<div class="grid grid-cols-[1fr_auto] items-start gap-8">
<div>
<div class="sub text-lg font-bold">クライアントの目的</div>
<ul class="!mt-2 flex flex-col gap-1">
<li class="!text-xl">高齢者を含む、幅広い利用者に使いやすくしたい</li>
</ul>
</div>
<PurposeScene kind="users" class="w-[13rem] mr-4" />
</div>

<p v-click class="!mt-8 !text-[2rem] !leading-snug"><span aria-hidden="true" class="sub !font-normal">→ </span>アクセシビリティ品質が高くなるような実装をしよう</p>

<p v-click class="sub !mt-4 !text-xl">この後の章で紹介します</p>

---
case: "2 誰のどんな困り事か明確"
---

<h2 class="!text-[2rem]">2. 誰やどんな困り事へ対応するが、明確な場合</h2>

<div class="grid grid-cols-[1fr_auto] items-start gap-8">
<div>
<div class="sub text-lg font-bold">クライアントの目的</div>
<ul class="!mt-2 flex flex-col gap-1">
<li class="!text-xl">サイトの利用者として、特定の障害がある人を想定している</li>
<li class="!text-xl">利用者からの問い合わせを解消したい</li>
</ul>
</div>
<PurposeScene kind="inquiry" class="w-[13rem] mr-4" />
</div>

<p v-click class="!mt-10 !text-[2rem] !leading-snug"><span aria-hidden="true" class="sub !font-normal">→ </span>ウェブを使う上で障害となるものの種類や、<br/>ウェブを操作する支援技術を知ろう</p>



---
case: "2 誰のどんな困り事か明確"
class: flex flex-col justify-center
---

<h2 class="sub !text-[1.25rem] !mb-0">大切なこと</h2>

<p class="!mt-4 !text-[2.25rem] !leading-normal font-bold">問い合わせのあった機能を直すだけでなく、<br/><strong class="marker">そういった困り事を抱えるユーザーが</strong><br/><strong class="marker">他の機能も使えるようにする</strong>必要があるということ</p>

---
case: "2 誰のどんな困り事か明確"
---

<h2 class="!text-[2rem]">ウェブを見る際にどんな困り事があるか</h2>

<ul role="list" class="!list-none !p-0 !m-0 !mt-4 grid grid-cols-[10fr_12fr_10fr_10fr_10fr] gap-4">
<li v-click class="!m-0 !p-0 !text-base !leading-normal">
<DifficultyScene kind="blind" class="w-[6.5rem]" />
<h3 class="!mt-3 !mb-0 !text-[1.125rem] !leading-snug">見えない</h3>
<p class="sub !mt-2 !mb-0 !text-[0.9375rem] !font-normal !leading-snug">画像に説明がないと、<br/>何の画像か分からない</p>
</li>
<li v-click class="!m-0 !p-0 !text-base !leading-normal">
<DifficultyScene kind="lowvision" class="w-[6.5rem]" />
<h3 class="!mt-3 !mb-0 !text-[1.125rem] !leading-snug">見えにくい<span class="sub block !mt-0.5 !text-sm !font-normal">（ロービジョン・色覚特性）</span></h3>
<p class="sub !mt-2 !mb-0 !text-[0.9375rem] !font-normal !leading-snug">文字が小さい・色が薄い、<br/>色だけで区別されていると<br/>分からない</p>
</li>
<li v-click class="!m-0 !p-0 !text-base !leading-normal">
<DifficultyScene kind="hearing" class="w-[6.5rem]" />
<h3 class="!mt-3 !mb-0 !text-[1.125rem] !leading-snug">聞こえない・<br/>聞こえにくい</h3>
<p class="sub !mt-2 !mb-0 !text-[0.9375rem] !font-normal !leading-snug">動画に字幕がないと、<br/>内容が分からない</p>
</li>
<li v-click class="!m-0 !p-0 !text-base !leading-normal">
<DifficultyScene kind="motor" class="w-[6.5rem]" />
<h3 class="!mt-3 !mb-0 !text-[1.125rem] !leading-snug">手が動かしにくい</h3>
<p class="sub !mt-2 !mb-0 !text-[0.9375rem] !font-normal !leading-snug">マウスでしか<br/>操作できないと、<br/>使えない</p>
</li>
<li v-click class="!m-0 !p-0 !text-base !leading-normal">
<DifficultyScene kind="cognitive" class="w-[6.5rem]" />
<h3 class="!mt-3 !mb-0 !text-[1.125rem] !leading-snug">理解や記憶に<br/>困難がある</h3>
<p class="sub !mt-2 !mb-0 !text-[0.9375rem] !font-normal !leading-snug">文章や手順が長く<br/>複雑だと、<br/>理解しづらい</p>
</li>
</ul>

<p v-click class="!mt-10 !mb-0 pt-4 border-t border-[#949494] dark:border-[#8a8a8a] !text-xl">誰にでも起こる一時的な状況も：<span class="!font-normal">イヤホンを忘れた／眼鏡を忘れた／手をけがした</span></p>

<!--
ウェブを使う際どんなことが障害となるでしょうか

例えば、目が見えない人はスクリーンリーダーが読み上げないことはわからないため、
画像に説明がないとなんのがそうかわかりません

全盲ではなく、見えづらい人や色の判別がしにくい人もいます
そんな人は文字が拡大できないサイトや、色が薄いときに困ります

耳が聞こえない・聞こえづらい人は、字幕がないと音で伝わる情報がわかりません

手を動かしづらい人は、マウスでしか操作できないサイトや、タップでしか操作できないサイトが使いづらいです

また、知的障害や発達障害の人、またはものが覚えづらくなってきた高齢者は、
文章が長く複雑だと、理解しづらく使いづらいかも

また、誰にでも一時的に、
-->

---
case: "2 誰のどんな困り事か明確"
---

<h2 class="!text-[2rem]">障害当事者がどうやってウェブを使っているか</h2>

<p class="!mt-0 !text-[1.25rem] !leading-normal">障害のある方でも様々なテクノロジーを駆使し、ウェブサービスを利用する</p>

<p class="!mt-1 !text-[1.25rem] !leading-normal">そのような技術を<strong class="marker">「支援技術」</strong>という</p>

<ul role="list" class="!list-none !p-0 !mt-4 !mb-0 grid grid-cols-3 gap-8">
<li v-click class="!ml-0 !pl-0"><img src="/images/braille-display.png" alt="点字ディスプレイ" class="h-[8rem] w-full object-cover rounded" /><div class="mt-2 font-bold !text-lg !leading-snug">見えない</div><div class="mt-1 !text-base !leading-snug">スクリーンリーダー、<br/>点字ディスプレイ</div></li>
<li v-click class="!ml-0 !pl-0"><img src="/images/forced-colors.png" alt="強制カラーモードで表示した SmartHR のログイン画面。黒地に白い文字と黄色のリンク" class="h-[8rem] w-full object-cover object-bottom rounded" /><div class="mt-2 font-bold !text-lg !leading-snug">見えにくい</div><div class="mt-1 !text-base !leading-snug">画面拡大、文字拡大、<br/>色の反転</div></li>
<li v-click class="!ml-0 !pl-0"><figure class="!m-0 relative"><img src="/images/xbox-adaptive-joystick.jpg" alt="あごでジョイスティックを操作している人" class="h-[8rem] w-full object-cover rounded" /><figcaption class="absolute left-0 bottom-0 rounded-bl rounded-tr bg-black/75 text-white !text-xs px-2 py-0.5">Xbox Adaptive Joystick<span class="opacity-80">（出典：Xbox Wire）</span></figcaption></figure><div class="mt-2 font-bold !text-lg !leading-snug">手が動かしにくい</div><div class="mt-1 !text-base !leading-snug">キーボード、スイッチ、<br/>顔や目の動きで操作するソフト</div></li>
</ul>

<p v-click class="!mt-3 !mb-0 !text-xl">利用者は自分の支援技術を使ってくる <span class="sub">→</span> サイトは<strong class="marker">支援技術で使える作り</strong>にする</p>

<!--
サイトに読み上げボタンや文字拡大ボタンを付ける必要はありません。

障害のある方でも様々なテクノロジーを駆使しウェブサービスを利用します。そのような技術のことを「支援技術」といいます

〜

これらの支援技術で使える作りにすることが、ウェブアクセシビリティ品質が高い状態、アクセシビリティ対応している状態になります
-->

---
case: "3 調達要件や社内方針"
---

<h2 class="!text-[2rem]">3. 調達要件や社内方針へ対応するための場合</h2>

<div class="grid grid-cols-[1fr_auto] items-start gap-8">
<div>
<div class="sub text-lg font-bold">クライアントの目的</div>
<ul class="!mt-2 flex flex-col gap-1">
<li class="!text-xl">法令や社内方針への対応を進めたい</li>
<li class="!text-xl">取引先や発注元の要件を満たしたい</li>
<li class="!text-xl">自社の取り組みや姿勢を示したい</li>
</ul>
</div>
<PurposeScene kind="requirements" class="w-[13rem] mr-4" />
</div>

<div v-click>
<p class="!mt-8 !text-[2rem] !leading-snug"><span aria-hidden="true" class="sub !font-normal">→ </span>要件や方針を詳しくヒアリングする</p>
<ul class="!mt-2 flex flex-col gap-1">
<li class="!text-xl">アクセシビリティ試験をするのか？</li>
<li class="!text-xl">独自の達成基準があるのか？</li>
</ul>
</div>

<!--
アクセシビリティ試験を実施する必要がある？

社内で運用している、独自の達成基準があるのか
-->

---
case: "3 調達要件や社内方針"
---

<h2 class="!text-[2rem]">もし、アクセシビリティ試験をするとなった場合は</h2>

<p v-click class="!mt-12 !text-[2rem] !leading-snug"><span aria-hidden="true" class="sub !font-normal">→ </span>達成方針や公開範囲をすり合わせる</p>

<p v-click class="!mt-14 !text-[1.75rem] !leading-normal">試験をするだけでは完了ではなく、<br/><strong class="marker">アクセシビリティ品質を高くすること</strong>が大事</p>



---
layout: center
---

<p class="!text-[2.25rem] !leading-snug text-center">クライアントの目的によって、<br/>確認するべきことは変わる</p>

<p class="sub !mt-10 !text-xl !leading-relaxed text-center">ユーザー理解をして、機能の改善をしたり、<br>品質を確認して、アクセシビリティ試験をしたり</p>

<div v-click class="mt-12 flex items-center justify-center gap-3">
<IdeaBulb class="w-[2.75rem]" />
<p class="!m-0 !text-[1.5rem] !leading-snug">ただ、最終的に目指すのは、どれも<strong class="marker">アクセシビリティ品質を高くすること</strong></p>
</div>

<!--
クライアントの目的によって確認するべきことは変わるけれど、最終的にアクセシビリティ品質を高くすることは変わらない。

クライアントの目的によって、取り組み方は変わります。
対応状況を確認したり、結果を示したりしたい場合は、アクセシビリティ試験を行う方法があります。

では、試験をすることになったら、何から始めればよいのでしょうか？
-->

---
layout: section
---

# アクセシビリティ試験をする場合

<p class="sub !mt-6 !text-xl !leading-relaxed">ここでは、社内標準の試験がない場合に、<br/>一般的にアクセシビリティ試験とは何を指すのかを紹介します</p>

<!--
目安 5分 / 試験の基準（JIS・達成基準とレベル・4つの原則）と、準備から試験までの進め方を紹介する。

ここでは社内標準のアクセシビリティ試験がない場合に、一般的にアクセシビリティ試験とは何を刺すのかを紹介します
-->


---

## なにを基準に試験をする？

<p class="!mt-0">アクセシビリティ品質が高いと証明する1つの手段として、<br/>日本産業規格の基準を満たすという方法がある</p>

<div class="mt-10 text-[3.5rem] font-bold leading-tight">JIS X 8341-3:2016</div>
<div class="mt-2 text-2xl">ウェブコンテンツのアクセシビリティに関する基準</div>

<p class="sub !mt-12 !mb-0 !text-base !font-normal">私たちは、これを JIS試験 と呼んでいます</p>

<!--
アクセシビリティ試験
-->

---

## 達成基準と、3つのレベル

<p class="!mt-0">具体的な条件が「達成基準」として定められ、<br/>それぞれに A・AA・AAA のレベルがある</p>

<div class="mt-6 flex items-center gap-12">
<!-- 読み上げは A→AA→AAA の順にしたいので、ソースは A から書き、見た目だけ flex-col-reverse で A を土台（一番下・一番広い）にする -->
<ol role="list" class="!list-none !p-0 !m-0 flex flex-col-reverse items-center gap-1.5 w-[24rem] shrink-0">
<li class="!ml-0 !pl-0 w-[24rem] h-14 grid place-items-center !text-[1.75rem] font-bold bg-[#00767c] text-white dark:bg-[#3fd6dc] dark:text-[#0b1f20]">A</li>
<li class="!ml-0 !pl-0 w-[16.5rem] h-14 grid place-items-center !text-[1.75rem] font-bold bg-[#8fe3e6] text-[#00434a] dark:bg-[#1f6a6e] dark:text-white">AA</li>
<li class="!ml-0 !pl-0 w-[9rem] h-14 grid place-items-center !text-[1.75rem] font-bold bg-[#e0f7f8] text-[#00565a] dark:bg-[#123b3d] dark:text-[#e6fbfc]">AAA</li>
</ol>
<p class="!m-0 !text-xl !leading-relaxed">レベルが低いほど、満たしていないと<br/><strong class="marker">使えない人が出る致命的な問題</strong>になる<br/><br/>レベルが上がるほど効果は局所的になり、<br/>準拠の難易度も上がる</p>
</div>

<!--
- JISには、ウェブアクセシビリティを確保するための具体的な条件が「達成基準」として定められています。それぞれの達成基準には、A・AA・AAAのレベルが割り当てられています。A は満たさないと使えない人が出る、もっとも致命的な問題です。AA は多くの人の使いにくさを減らすもので、一般的な目標になります。AAA に近づくほど、効果は特定の人や場面に限られた局所的なものになり、対応の難易度は上がります。
-->

---

## 4つの原則

<ul role="list" class="!list-none !p-0 !m-0 border-b border-[#949494] dark:border-[#8a8a8a]">
<li class="!ml-0 !pl-0 !text-base !leading-normal grid grid-cols-[15rem_1fr] items-center py-2 border-t border-[#949494] dark:border-[#8a8a8a]">
<div class="flex items-center gap-3"><PrincipleIcon kind="perceivable" class="w-[3.5rem]" /><h3 class="!text-[1.5rem] !leading-snug !m-0">知覚可能</h3></div>
<div>
<div class="text-xl font-bold">なにが書かれているか認識できるか</div>
<div class="sub mt-0.5 text-base">例：写真に説明文を付け、画像を見られない人にも内容を伝える</div>
</div>
</li>
<li class="!ml-0 !pl-0 !text-base !leading-normal grid grid-cols-[15rem_1fr] items-center py-2 border-t border-[#949494] dark:border-[#8a8a8a]">
<div class="flex items-center gap-3"><PrincipleIcon kind="operable" class="w-[3.5rem]" /><h3 class="!text-[1.5rem] !leading-snug !m-0">操作可能</h3></div>
<div>
<div class="text-xl font-bold">そのサイトの操作ができるか</div>
<div class="sub mt-0.5 text-base">例：メニューをマウスだけでなく、キーボードでも操作できるようにする</div>
</div>
</li>
<li class="!ml-0 !pl-0 !text-base !leading-normal grid grid-cols-[15rem_1fr] items-center py-2 border-t border-[#949494] dark:border-[#8a8a8a]">
<div class="flex items-center gap-3"><PrincipleIcon kind="understandable" class="w-[3.5rem]" /><h3 class="!text-[1.5rem] !leading-snug !m-0">理解可能</h3></div>
<div>
<div class="text-xl font-bold">書かれていることが理解できるか</div>
<div class="sub mt-0.5 text-base">例：フォームで入力エラーが起きたとき、どこをどう直せばよいか伝える</div>
</div>
</li>
<li class="!ml-0 !pl-0 !text-base !leading-normal grid grid-cols-[15rem_1fr] items-center py-2 border-t border-[#949494] dark:border-[#8a8a8a]">
<div class="flex items-center gap-3"><PrincipleIcon kind="robust" class="w-[3.5rem]" /><h3 class="!text-[1.5rem] !leading-snug !m-0">堅牢 (robust)</h3></div>
<div>
<div class="text-xl font-bold">ブラウザや支援技術がサイトの内容を解釈できるか</div>
<div class="sub mt-0.5 text-base">例：入力欄の名前や役割を、スクリーンリーダーなどが読み取れるようにする</div>
</div>
</li>
</ul>

<!--
- ４つの大項目別にこんなことがざっくりこんなことがかかれているよ
  - 知覚可能
    - なにが書かれているか認識できるか
    - 例：写真に説明文を付け、画像を見られない人にも内容を伝える
  - 操作可能
    - そのサイトの操作ができるか
    - 例：メニューをマウスだけでなく、キーボードでも操作できるようにする
  - 理解可能
    - 書かれていることが理解できるか
    - 例：フォームで入力エラーが起きたとき、どこをどう直せばよいか伝える
  - 堅牢 (robust)
    - ブラウザや支援技術がサイトの内容を解釈できるか
    - 例：入力欄の名前や役割を、スクリーンリーダーなどが読み取れるようにする

Notion 原文（オーナーが更新予定）：堅牢の例は「例：ボタンの名前や役割を、スクリーンリーダーなどが読み取れるようにする」

（旧28枚目「対応すると、こうなる」から移動）
- 先ほどの入力欄に名前と役割が設定されていると、スクリーンリーダーで「メールアドレス、編集」のように読み上げられます。利用者は、何を入力する欄なのか分かったうえで入力できます。
- 読み上げ例は NVDA（日本語）を想定（NVDA は入力欄の役割を「編集」と読む）。空欄のときは続けて「空白」とも読まれるなど、スクリーンリーダーや設定によって変わるので、実機で確認してから確定する。

Notion 原文（オーナーが更新予定）：
- 先ほどのボタンに名前と役割が設定されていると、スクリーンリーダーで「送信、ボタン」のように読み上げられます。利用者は、何をするボタンなのか分かったうえで操作できます。
-->




---

## 試験を始める前に準備すること

<ul role="list" class="!list-none !p-0 !m-0 flex flex-col gap-4">
<li class="!ml-0 !pl-0 flex items-start gap-4"><PrepIcon kind="scope" class="w-[3rem] mt-1" /><div><div class="font-bold !text-[1.375rem] !leading-snug">対象範囲と目標レベルを決める</div><div class="sub !text-base !leading-snug mt-1">サイトのどの範囲を、A・AA・AAA のどのレベルまで満たすか</div></div></li>
<li class="!ml-0 !pl-0 flex items-start gap-4"><PrepIcon kind="pages" class="w-[3rem] mt-1" /><div><div class="font-bold !text-[1.375rem] !leading-snug">試験するページを決める</div><div class="sub !text-base !leading-snug mt-1">全ページを試験するか、ページを選んで試験するか。<br/>100ページを超えるなら、代表ページ＋ランダムで40〜50ページ程度が目安</div></div></li>
<li class="!ml-0 !pl-0 flex items-start gap-4"><PrepIcon kind="environment" class="w-[3rem] mt-1" /><div><div class="font-bold !text-[1.375rem] !leading-snug">試験環境を決める</div><div class="sub !text-base !leading-snug mt-1">どのブラウザや支援技術で確認するか</div></div></li>
</ul>

<p class="!mt-6 !text-lg">ページの選び方などは、<a href="https://waic.jp/docs/jis2016/test-guidelines/" class="accent"><img src="./public/logos/waic.png" alt="" class="logo" />WAICの試験実施ガイドライン</a>を参考にする</p>

<p class="sub !mt-2 !text-lg !font-normal">本なら<cite class="not-italic">『具体例と解決策で学ぶ Webアクセシビリティの教科書』</cite>もおすすめ</p>

<!-- 隣の行で書名を伝えているので、表紙は飾りとして読み上げない -->
<img src="/images/book-a11y-textbook-cover.jpg" alt="" class="absolute right-14 bottom-14 w-[5.5rem] shadow-none" />

<!--
試験を始める前に準備すること

- **対象範囲と目標レベル**
- **試験するページの選び方**
- **試験環境**

ページの選び方などは、WAICの試験実施ガイドライン（https://waic.jp/docs/jis2016/test-guidelines/）を参考にする。

試験の進め方を本で学ぶなら、『具体例と解決策で学ぶ Webアクセシビリティの教科書』（ボーンデジタル、2026年6月）がおすすめです。

各項目の説明は、WAIC「JIS X 8341-3:2016 試験実施ガイドライン」2020年12月版（https://waic.jp/docs/jis2016/test-guidelines/202012/）をもとに PM が追加した。オーナー確認待ち。
- 目標レベル：3.1.2 a)「目指す適合レベル（試験を行う適合レベル）を確認し、適合レベルに対して必要な達成基準を選択する」
- ページの選び方：2.2 a)〜d)。全ページは「総ページ数が多くとも100ページ程度まで」。100ページを超える場合は代表ページ＋ランダムを推奨し、合計「40～50ページ程度」が目安
- 試験環境：3.1.2 b)「想定するウェブブラウザ、支援技術などの使用環境（試験環境）を決定する」
-->

---

## 対象ページを目標レベルまで試験をしていく

<div class="grid grid-cols-[1fr_auto] items-center gap-8">
<div>
<p class="!mt-0 !text-xl">あとは</p>
<p class="!mt-1 !text-[3rem] !leading-tight"><span aria-hidden="true">🔥</span> スーパーテストタイム <span aria-hidden="true">🔥</span></p>
<p class="!mt-3 !text-xl">対象ページを、決めた目標レベルの達成基準で試験していく</p>
</div>
<TestingScene class="w-[9rem] mr-4" />
</div>

<div class="mt-8">
<div class="sub text-lg font-bold">ちなみに</div>
<p class="!mt-1 !text-xl !leading-relaxed">達成基準はかなり難解な日本語で書かれている。<br/>初めて行う際は、<strong class="marker">複数人で読み合わせをしたり、詳しい人に聞いたりする</strong>のがおすすめ</p>
</div>



---

## 不適合が見つかったら？

<div class="flex items-center gap-12">
<p class="!m-0 !text-[2.25rem] !leading-normal">試験して終わりではなく、<br/>問題を<strong class="marker">修正</strong>し、<strong class="marker">再確認</strong>する</p>
<FixScene class="w-[15rem]" />
</div>

<p class="sub !mt-14 !text-xl"><span aria-hidden="true">→ </span>次の章「見つかった問題をどう直す？」へ</p>



---
layout: section
---

# 見つかった問題をどう直す？

<!--
目安 4分 / 「HTMLをちゃんとかけばアクセシブル」から入り、問題を知る→直し方を調べて修正する流れを紹介する。
-->


---

## ウェブサービスをアクセシブルにするには？

<p class="sub !mt-0 !text-xl">一言で片付けると</p>

<p class="!mt-1 !text-[2.75rem] !leading-snug">「HTMLをちゃんとかけば<br/>アクセシブル」</p>

<p class="!mt-14 !text-xl !leading-relaxed">とはいえ、ちゃんとしたHTMLってなに？<br/>試験で不適合としたときに、どう直していけばよいかを紹介</p>



---

## なにが問題か？を知る

<div class="grid grid-cols-[1fr_auto] items-center gap-8">
<div>
<p class="!mt-0 !text-xl">まず確認すること</p>
<ul class="!mt-4 flex flex-col gap-3">
<li class="!text-[2rem] font-bold">不適合になった達成基準</li>
<li class="!text-[2rem] font-bold">対象箇所</li>
<li class="!text-[2rem] font-bold">判断理由</li>
</ul>
</div>
<ResultSheetScene class="w-[11rem] mr-8" />
</div>



---

## 修正していく

<p class="!mt-0 !text-xl"><svg aria-hidden="true" viewBox="0 0 24 24" class="inline-block w-[1.2em] h-[1.2em] align-[-0.2em] mr-1" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 3.5 L22 20.5 L2 20.5 Z" /><path d="M12 10 L12 14.5" /><path d="M12 17.5 L12 17.6" /></svg><b>注意</b>　AI に直させるとほぼ正しいが、<strong class="marker">ARIA 属性を過剰に付けよう</strong>とする</p>

<p class="!mt-10 !mb-4 !text-xl">お手本となる実装を知るには、以下がおすすめ</p>

<ul role="list" class="!list-none !p-0 !m-0 flex flex-col gap-6">
<li class="!ml-0 !pl-0 !text-2xl !leading-snug font-bold"><a href="https://www.w3.org/WAI/ARIA/apg/" class="accent"><img src="./public/logos/w3c.png" alt="" class="logo logo--plate" />ARIA Authoring Practices Guide (APG)</a></li>
<li class="!ml-0 !pl-0 !text-2xl !leading-snug"><span class="sub !text-xl">React などのモダンな実装で見たい場合は</span><br/><a href="https://masup9.github.io/apg-patterns-examples/ja/" class="accent font-bold">APG Patterns Examples</a></li>
</ul>



---

## 具体的には

<p class="!mt-0 !text-xl !font-normal">例えば、ボタンからパンくずリスト、カルーセルやダイアログなど、<br/>よくウェブで見るコンポーネントがある</p>

<div class="mt-4 grid grid-cols-[auto_1fr] items-end gap-10">
<figure class="!m-0">
<img src="/images/apg-patterns.png" alt="APG のパターン一覧。Accordion、Alert、Alert and Message Dialogs、Breadcrumb、Button、Carousel のカードが並んでいる" class="h-[15rem] w-auto rounded border border-[#d6d6d6] dark:border-[#555]" />
<figcaption class="sub !mt-1 !text-xs">出典：W3C「ARIA Authoring Practices Guide」Patterns</figcaption>
</figure>
<p class="!m-0 !mb-8 !text-[1.5rem] !leading-snug">また、判断が難しければ<br/><strong class="marker">専門家に相談</strong>するという手もあります</p>
</div>



---
layout: section
---

# 普段からアクセシビリティの<br/>品質を高めるには

<!--
目安 4分 / 試験をしなくても、身近なツールと機械的なチェックで、普段からアクセシビリティ品質を高く保つ方法を紹介する。
-->


---
clicks: 1
---

## これまでと、ここから

<!-- クリックで「いま」の丸と濃い文字が右へ移り、話題が過去から先へ進んだことを見せる -->
<div aria-hidden="true" class="relative mt-4 h-4 text-[#949494] dark:text-[#8a8a8a]">
<div class="absolute left-0 right-1 top-[0.4375rem] h-[2px] bg-current"></div>
<svg class="absolute -right-0.5 top-0 w-4 h-4" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M6 2 L14 8 L6 14" /></svg>
<span class="timeline-dot left-0" :class="$clicks < 1 ? 'is-now' : ''"></span>
<span class="timeline-dot left-[calc(50%+2.5rem)]" :class="$clicks >= 1 ? 'is-now' : ''"></span>
</div>
<dl class="!m-0 mt-4 grid grid-cols-2">
<div class="pr-10 transition-colors duration-500" :class="$clicks >= 1 ? 'is-faded' : ''">
<dt class="text-xl font-bold">これまで</dt>
<dd class="!m-0 mt-2 text-[1.375rem] font-bold leading-normal whitespace-nowrap">アクセシビリティ試験をしたうえで、<br/>問題点を解消する方法</dd>
</div>
<div class="pl-10 transition-colors duration-500" :class="$clicks < 1 ? 'is-faded' : ''">
<dt class="text-xl font-bold">ここから</dt>
<dd class="!m-0 mt-2 text-[1.375rem] font-bold leading-normal whitespace-nowrap">試験をしなくとも、普段の開発から<br/>アクセシビリティ品質を高く保つ方法</dd>
</div>
</dl>

<p class="!mt-14 !text-xl !leading-relaxed">普段から高いアクセシビリティ品質を保つことで、<br/>ユーザーからの信頼や、次の仕事の獲得につながる可能性もある</p>



---
case: "身近なものから試してみる"
---

## キーボードだけで使ってみる

<div class="mt-8 flex items-center gap-12">
<KeyboardTabScene class="w-[24rem] shrink-0" />
<ul role="list" class="!list-none !p-0 !m-0 flex flex-col gap-8">
<li class="!m-0 !p-0 !text-[1.5rem] !leading-normal font-bold">自分の作っているサイトのユーザーストーリーは、<br/>キーボードだけで完結できますか？</li>
<li class="!m-0 !p-0 !text-[1.5rem] !leading-normal font-bold">スマホサイトでもキーボードを使う<br/>ユーザーを想定できていますか？</li>
</ul>
</div>

<!--
もし、キーボードのみを使えなかったらそれは、改善チャンスです
-->

---
case: "身近なものから試してみる"
---

## ブラウザの DevTools を開いて見てみる

<ul role="list" class="!list-none !p-0 !m-0 !mt-4 grid grid-cols-2 gap-12">
<li class="!ml-0 !pl-0 !text-xl !leading-snug font-bold"><DevToolsScene kind="name" class="w-full max-w-[19rem]" /><div class="mt-4">アクセシブルネームがついているか確認する</div></li>
<li class="!ml-0 !pl-0 !text-xl !leading-snug font-bold"><DevToolsScene kind="tab" class="w-full max-w-[19rem]" /><div class="mt-4">Accessibility タブを見てみる</div></li>
</ul>

<!--
- ブラウザの DevTools を開いて見てみよう
  - アクセシブルネームがついているか確認する
  - Accessibility タブを見てみる

挿絵は実際の DevTools の画面写しではなく、パネルの構造を線画で簡略に描いたもの（スクリーンショットは使っていない）。
-->


---
case: "身近なものから試してみる"
---

## 2つの input を比べてみる

<!-- 見ている人が自分の DevTools で調べられるよう、絵ではなく本物の input を置いている。見た目をそろえ、違いは label の紐づけだけにしている -->
<div class="mt-6 grid grid-cols-2">
<div class="pr-10">
<div class="flex flex-col gap-1.5"><span class="text-base font-bold leading-none">メールアドレス</span><input type="email" class="w-64 h-11 px-3 rounded border-2 border-[#767676] dark:border-[#8a8a8a] bg-transparent text-lg" /></div>
<div class="mt-8 sub text-xl font-bold">label が紐づいていない</div>

```html
<span>メールアドレス</span>
<input type="email">
```

</div>
<div class="pl-10 border-l border-[#949494] dark:border-[#8a8a8a]">
<div class="flex flex-col gap-1.5"><label for="devtools-demo-email" class="text-base font-bold leading-none">メールアドレス</label><input id="devtools-demo-email" type="email" class="w-64 h-11 px-3 rounded border-2 border-[#767676] dark:border-[#8a8a8a] bg-transparent text-lg" /></div>
<div class="mt-8 sub text-xl font-bold">label が紐づいている</div>

```html
<label for="email">メールアドレス</label>
<input id="email" type="email">
```

</div>
</div>

<p class="!mt-10 !text-xl !leading-relaxed">この input のアクセシブルネームを確認してみましょう</p>
<p class="!mt-2 !text-xl !leading-relaxed">DevTools を開いて <svg aria-hidden="true" viewBox="0 0 24 24" class="inline-block w-[1.1em] h-[1.1em] align-[-0.2em] mx-1" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M10 20H5a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1h14a1 1 0 0 1 1 1v5" /><path d="M12 12l9 3.5-4 1.5-1.5 4z" fill="currentColor" /></svg>Inspect mode ボタンを押し、input にホバーすると、<br/>アクセシブルネームを含む要素の詳細が確認できます</p>

<!--
この input のアクセシブルネームを確認してみましょう。

DevTools を開いて Inspect mode ボタンを押し、input にホバーすると、アクセシブルネームを含む要素の詳細が確認できます。

「Inspect mode」はボタンの正式名称（Chrome DevTools 公式ドキュメント https://developer.chrome.com/docs/devtools/inspect-mode の表記）。日本語 UI での表示名は未確認。

スライド上の2つの input は本物の要素なので、公開スライドを見ている人も右クリック →「検証」で DevTools を開いて確かめられる。コード例の id はスライド内では一意にするため実際は "devtools-demo-email" にしている。
-->


---
case: "身近なものから試してみる"
---

## DevTools でアクセシブルネームを見る

<div class="mt-4 grid grid-cols-2 gap-10">
<figure class="!m-0">
<figcaption class="sub text-xl font-bold">label が紐づいていない</figcaption>
<img src="/images/devtools-name-unlabeled.png" alt="label が紐づいていない input を Inspect mode でホバーしたところ。ACCESSIBILITY の Name が空欄になっている" class="mt-3 h-[13rem] w-auto border border-[#949494] dark:border-[#8a8a8a] rounded" />
</figure>
<figure class="!m-0">
<figcaption class="sub text-xl font-bold">label が紐づいている</figcaption>
<img src="/images/devtools-name-labeled.png" alt="label が紐づいている input を Inspect mode でホバーしたところ。ACCESSIBILITY の Name が「メールアドレス」になっている" class="mt-3 h-[13rem] w-auto border border-[#949494] dark:border-[#8a8a8a] rounded" />
</figure>
</div>

<p class="!mt-5 !text-xl !leading-relaxed">ラベルを <code>&lt;label&gt;</code> 要素でマークアップした入力は、<br/>ツールチップの Name にメールアドレスと入っています</p>

<!--
ラベルを <label> 要素でマークアップした入力はツールチップの Name にメールアドレスと入っています。

スクリーンショットは前のスライドの2つの input を、Inspect mode でホバーしたときのツールチップ（オーナー撮影。赤枠もオーナーが付けたもの）。
-->


---
case: "身近なものから試してみる"
---

## Accessibility タブでも確認できます

<div class="mt-4 flex items-start gap-8">
<img src="/images/devtools-accessibility-tab-value.png" alt="Elements パネルの Accessibility タブ。Computed properties の Name: &quot;メールアドレス&quot;、Value: &quot;hogehoge&quot;、Role: textbox に色のマーカーが引かれている" class="h-[19rem] w-auto shrink-0 rounded" />
<div>
<dl class="!m-0 mt-5 grid grid-cols-[auto_1fr] gap-x-5 gap-y-2 items-baseline">
<dt class="!m-0 font-bold font-mono text-base">Name</dt>
<dd class="!m-0 text-base leading-snug">アクセシブルネーム（要素についた名前）</dd>
<dt class="!m-0 font-bold font-mono text-base">-> From label</dt>
<dd class="!m-0 text-base leading-snug">名前の付き方。<br/>ここでは <code>&lt;label&gt;</code> の for 属性で紐づいていることがわかる</dd>
<dt class="!m-0 font-bold font-mono text-base">Value</dt>
<dd class="!m-0 text-base leading-snug">入力されている値。<br/>ここでは hogehoge と入力している</dd>
<dt class="!m-0 font-bold font-mono text-base">Role</dt>
<dd class="!m-0 text-base leading-snug">その要素の役割。textbox は入力欄。button, headingなどがある</dd>
</dl>
</div>
</div>

<!--
スクリーンショットは 40 枚目の label が紐づいている input に hogehoge と入力し、Elements パネル右側の Accessibility タブで見たもの
-->

---
case: "身近なものから試してみる"
---

## 支援技術を使ってみる

<ul role="list" class="!list-none !p-0 !m-0 !mt-4 grid grid-cols-2 gap-12">
<li class="!ml-0 !pl-0 !text-xl !leading-snug font-bold"><AssistiveScene kind="screenreader" class="w-full max-w-[19rem]" /><div class="mt-4">スクリーンリーダー</div></li>
<li class="!ml-0 !pl-0 !text-xl !leading-snug font-bold"><AssistiveScene kind="lowvision" class="w-full max-w-[19rem]" /><div class="mt-4">ロービジョンユーザー向けの支援技術</div></li>
</ul>



---
case: "身近なものから試してみる"
---

## 無料で使えるスクリーンリーダー

<table class="!w-[38rem] !text-2xl">
<caption class="sr-only">無料で使えるスクリーンリーダーも沢山あります</caption>
<thead>
<tr class="!border-b-2 !border-[#333] dark:!border-[#eee]">
<th scope="col" class="sub !font-bold !text-lg !py-2">端末</th>
<th scope="col" class="sub !font-bold !text-lg !py-2">スクリーンリーダー</th>
</tr>
</thead>
<tbody>
<tr><th scope="row" class="!font-bold !py-3">Windows</th><td class="!py-3"><img src="./public/logos/nvda.png" alt="" class="logo logo--plate" />NVDA、<img src="./public/logos/microsoft.png" alt="" class="logo ml-2" />ナレーター</td></tr>
<tr><th scope="row" class="!font-bold !py-3">Mac・iPhone</th><td class="!py-3"><img src="./public/logos/apple.png" alt="" class="logo" />VoiceOver</td></tr>
<tr><th scope="row" class="!font-bold !py-3">Android</th><td class="!py-3"><img src="./public/logos/talkback.png" alt="" class="logo" />TalkBack</td></tr>
</tbody>
</table>

<p class="!mt-8 !text-xl">身近な端末で、自分が制作・運用しているページを操作してみましょう</p>



---

## 機械的にチェックするには？

<div class="sub text-xl font-bold">ブラウザ拡張機能</div>
<div class="mt-1 text-[2.5rem] font-bold"><img src="./public/logos/deque.svg" alt="" class="logo" />axe DevTools</div>
<div class="mt-3 text-2xl leading-relaxed">ページ内のアクセシビリティに関する問題をチェックできる。<br/>指摘された箇所と内容を確認し、修正の手がかりにできる</div>

<p class="!mt-12 !text-xl !leading-relaxed">axe は、オープンライセンスのアクセシビリティチェックAPI。<br/>CIにも組み込める</p>



---

## 自動チェックで見つけられる問題は

<p class="!mt-0 !text-[2.25rem] !leading-normal">アクセシビリティの問題の中の<br/><strong class="marker">約6割</strong>と言われている</p>

<p class="sub !mt-6 !text-xl !font-normal">（AI時代には変わっている可能性もある）</p>

<p class="sub !mt-10 !text-base !font-normal">出典：Deque「The Automated Accessibility Coverage Report」（2021年）<br/>axe-core で約2,000件の監査データを分析し、見つかった問題の件数の 57% を自動テストで検出</p>

<!--
- また、自動チェックで見つけられる問題はアクセシビリティの問題の中の約6割と言われています。（AI時代は変わったかも）

数字の出典：Deque「The Automated Accessibility Coverage Report」（2021年）https://www.deque.com/automated-accessibility-coverage-report/ 。axe-core を使った約2,000件の監査データで、問題の件数ベースで 57.38% を自動テストで検出。ツールを作っている会社の調査である点に注意。
よく言われる「2〜3割」は、WCAG の達成基準のうち自動でテストできる基準の割合で、数え方が違う。GOV.UK の 2017年の検証（https://accessibility.blog.gov.uk/2017/02/24/what-we-found-when-we-tested-tools-on-the-worlds-least-accessible-webpage/ ）では、10個のツールを合わせても 29% の問題は見つけられなかった。
「約6割」は PM が調べて入れた。オーナー確認待ち。
-->


---
layout: section
---

# さいごに

<!--
目安 2分 / 冒頭の会話に戻り、まず目的を聞くところから始めればよいことを振り返る。
-->


---
layout: center
---

<p class="!text-[2rem] !leading-snug text-center">クライアントに、<br/>アクセシビリティ対応をしたいと言われた時に<br/>なにをすればいいかわかりましたか？</p>



---

## もう一度、あの打ち合わせ

<p class="!text-lg !font-normal !mt-0 !mb-3 text-[#5c5c5c] dark:text-[#b3b3b3]">企業サイトのリニューアルについて、あなたはクライアントと打ち合わせをしている。</p>

<v-clicks>

<ul role="list" class="!list-none !p-0 !m-0 flex flex-col gap-2">
<li class="!ml-0 !pl-0 !text-xl !leading-relaxed flex items-start gap-4"><b class="shrink-0 w-[7.5rem] mt-0.5 rounded-full py-0.5 text-center !text-base bg-[#ebebeb] text-[#333] dark:bg-[#3a3a3a] dark:text-[#eee]">クライアント<span class="sr-only">：</span></b><span>今回のリニューアル、アクセシビリティにも対応したいと思っています。</span></li>
<li class="!ml-0 !pl-0 !text-xl !leading-relaxed flex items-start gap-4"><b class="shrink-0 w-[7.5rem] mt-0.5 rounded-full py-0.5 text-center !text-base bg-[#00767c] text-white dark:bg-[#3fd6dc] dark:text-[#0b1f20]">あなた<span class="sr-only">：</span></b><div><strong class="!font-bold">承知しました。まず、対応したい目的や、気になっていることを教えてください。</strong><ul class="!mt-2 !mb-0 flex flex-col gap-1"><li class="!text-xl !leading-relaxed">何かしらの方針や、要件がありますか？</li><li class="!text-xl !leading-relaxed">アクセシビリティが必要な利用者がはっきりしていますか？</li></ul></div></li>
</ul>

</v-clicks>



---
layout: center
---

<p class="!text-[2.5rem] !leading-snug text-center font-bold">明日からあなたも、<br/>アクセシビリティやっていきましょう <span aria-hidden="true">💪</span></p>



---
layout: end
---

<p class="!text-[4rem]">ありがとうございました</p>

[@schktjm](https://x.com/schktjm) <br/>
[株式会社SmartHR 採用サイト](https://recruit.smarthr.co.jp/)

<!--
ご視聴ありがとうございました
-->
