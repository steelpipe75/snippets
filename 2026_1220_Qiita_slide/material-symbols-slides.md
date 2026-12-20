---
marp: true
theme: default
paginate: true
title: Material Symbolsでスライドを装飾する - Marpで使えるアイコン活用ガイド -
html: true
style: |
  @import url('https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined:opsz,wght,FILL,GRAD@20..48,100..700,0..1,-50..200&display=block');
  @import url('https://fonts.googleapis.com/css2?family=BIZ+UDPGothic:wght@400;700&display=swap');

  /* 通常部分のフォント */
  section {
    font-family: 'BIZ UDPGothic', sans-serif;
  }

  .material-symbols-outlined {
    font-family: 'Material Symbols Outlined';
    font-weight: normal;
    font-style: normal;
    font-size: 1em;
    line-height: 1;
    letter-spacing: normal;
    text-transform: none;
    display: inline-block;
    white-space: nowrap;
    word-wrap: normal;
    direction: ltr;
    -webkit-font-feature-settings: 'liga';
    font-feature-settings: 'liga';
    -webkit-font-smoothing: antialiased;
    vertical-align: middle;
    font-variation-settings: 'FILL' var(--fill, 0), 'wght' var(--wght, 400), 'GRAD' var(--grad, 0), 'opsz' var(--opsz, 24);
  }
  .material-symbols-outlined.filled { --fill: 1; }
  .material-symbols-outlined.w100 { --wght: 100; }
  .material-symbols-outlined.w200 { --wght: 200; }
  .material-symbols-outlined.w300 { --wght: 300; }
  .material-symbols-outlined.w400 { --wght: 400; }
  .material-symbols-outlined.w500 { --wght: 500; }
  .material-symbols-outlined.w600 { --wght: 600; }
  .material-symbols-outlined.w700 { --wght: 700; }
  .material-symbols-outlined.g-25 { --grad: -25; }
  .material-symbols-outlined.g200 { --grad: 200; }
  .material-symbols-outlined.o20 { --opsz: 20; }
  .material-symbols-outlined.o40 { --opsz: 40; }
  .material-symbols-outlined.o48 { --opsz: 48; }
  .material-symbols-outlined.lg { font-size: 3em; }
  .material-symbols-outlined.sm { font-size: 0.7em; }
  .material-symbols-outlined.blue { color: #1a73e8; }
  .material-symbols-outlined.light-blue { color: #8ab4f8; }
  .material-symbols-outlined.green { color: #188038; }
  .material-symbols-outlined.orange { color: #e37400; }
  .material-symbols-outlined.red { color: #d93025; }
  .material-symbols-outlined.gray { color: #5f6368; }

  /* 見た目比較用 */
  .variants { display: flex; gap: 20px; align-items: flex-end; margin: 4px 0 12px; }
  .variants > div { text-align: center; }
  .variants .material-symbols-outlined { display: block; }
  .variants.big .material-symbols-outlined { font-size: 2.2em; }
  .variants small { display: block; font-size: 0.55em; color: #5f6368; }

  .cards { display: flex; gap: 24px; margin-top: 24px; }
  .card {
    flex: 1;
    border: 1px solid #dadce0;
    border-radius: 12px;
    padding: 20px 16px;
    text-align: center;
  }
  .card h3 { margin: 12px 0 8px; }
  .card p { font-size: 0.8em; margin: 0; }

  .status li { margin-bottom: 8px; }
  .icon-list-item {
    list-style: none;
    position: relative;
    padding-left: 1.5em;
  }
  .icon-list-item::before {
    font-family: 'Material Symbols Outlined';
    font-size: 0.9em;
    position: absolute;
    left: 0;
    top: 0.15em;
    line-height: 1;
    -webkit-font-feature-settings: 'liga';
    font-feature-settings: 'liga';
  }
  .icon-list-item.warning::before {
    content: 'warning';
    color: #e37400;
  }
  .icon-list-item.info::before {
    content: 'info';
    color: #e37400;
  }
  section code { font-size: 1em; }

  /* コードブロックを折り返す */
  section pre {
    white-space: pre-wrap;
    overflow-wrap: anywhere;
    word-break: break-all;
  }
  section pre code {
    font-size: 0.8em;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
    word-break: break-all;
  }

  /* ページ番号を「現在 / 全体」の形式にする */
  section::after {
    content: attr(data-marpit-pagination) ' / ' attr(data-marpit-pagination-total);
  }

---

<!-- _class: invert -->

# <span class="material-symbols-outlined lg light-blue">palette</span>

## Material Symbolsでスライドを装飾する

### - Marpで使えるアイコン活用ガイド -

steelpipe

<!--
こんにちは、steelpipeです。今回は、Marpのスライドを Material Symbols のアイコンで装飾する方法を紹介します。このスライド自体も、紹介する方法でアイコンを使っているので、見た目も一緒に確認してください。
-->

---

<!--
footer: "Material Symbolsでスライドを装飾する -Marpで使えるアイコン活用ガイド-"
-->

## アジェンダ

<style scoped>
section { font-size: 26px; }
.agenda-icon {
  position: absolute;
  right: 90px;
  top: 50%;
  transform: translateY(-50%);
}
.material-symbols-outlined.agenda-icon {
  font-size: 380px;
  --wght: 300;
  --opsz: 48;
  color: #8ab4f8;
  opacity: 0.6;
}
</style>

<span class="material-symbols-outlined agenda-icon" aria-hidden="true">map</span>

1. <span class="material-symbols-outlined blue">event</span> この記事について
2. <span class="material-symbols-outlined blue">lightbulb</span> なぜ Material Symbols × スライド?
3. <span class="material-symbols-outlined blue">info</span> Material Symbolsとは
4. <span class="material-symbols-outlined blue">build</span> 準備: 読み込みの設定
5. <span class="material-symbols-outlined blue">edit</span> 基本の書き方
6. <span class="material-symbols-outlined blue">format_size</span> サイズと色の変え方
7. <span class="material-symbols-outlined blue">tune</span> 塗り・太さなどの細かい調整
8. <span class="material-symbols-outlined blue">dashboard</span> 見出し・カードへの応用
9. <span class="material-symbols-outlined blue">warning</span> 注意点
10. <span class="material-symbols-outlined blue">flag</span> まとめ

<!--
最初に全体の流れです。まずこの記事の位置づけと、このテーマにした理由をお話しします。その後、Material Symbolsの概要と読み込み設定、基本の書き方、サイズや色、塗りや太さの調整へと進みます。後半は、見出しやカードへの応用と、注意点、まとめです。各項目の左のアイコンも、今日紹介する方法で表示しています。
-->

---

## <span class="material-symbols-outlined blue">event</span> この記事について

<style scoped>
section { font-size: 26px; }
</style>

<p><span class="material-symbols-outlined lg blue">calendar_month</span></p>

**「QiitaのマナビDX Questで得たもの Advent Calendar 2026」** への投稿です。

- 記事を**Qiitaのスライド機能**で投稿してみました
- 内容は、スライドを飾る**Material Symbols**の活用ガイドです

**投稿の動機**

- QiitaのマナビDXアドベントカレンダーの隙間を埋めるため
- 追加されたQiitaのスライド機能を使ってみたかった

マナビDX Questとは直接関係のない内容で、申し訳ありません。

<!--
この資料は、QiitaのマナビDX Questで得たもの Advent Calendar 2026 への投稿です。今回は記事をスライド形式で投稿しています。投稿の動機は2つあります。1つは、QiitaのマナビDXアドベントカレンダーの隙間を埋めるため。もう1つは、追加されたQiitaのスライド機能を使ってみたかったからです。なお、内容はマナビDX Questとは直接関係がありません。申し訳ありません。
-->

---

## <span class="material-symbols-outlined blue">lightbulb</span> なぜ Material Symbols × スライド?

<div class="cards">
  <div class="card">
    <span class="material-symbols-outlined lg blue">slideshow</span>
    <h3>使ってみたい</h3>
    <p>Qiitaのスライド機能が<br>ベータとして公開された</p>
  </div>

  <div class="card">
    <span class="material-symbols-outlined lg orange">sentiment_neutral</span>
    <h3>でも普通だと…</h3>
    <p>ただ使うだけでは<br>面白くない</p>
  </div>

  <div class="card">
    <span class="material-symbols-outlined lg green">palette</span>
    <h3>組み合わせた</h3>
    <p>Material Symbolsで<br>アイコン装飾に挑戦</p>
  </div>
</div>

MarpでLT会用のスライドを作るとき、**文字だけだと寂しい**と思います。
簡単に装飾を足せる方法として有用だと思ったので、紹介します。

<!--
なぜこのテーマにしたかをお話しします。きっかけは、Qiitaのスライド機能がベータとして公開されたことです。ぜひ使ってみたいと思いました。ただ、普通に使うだけでは面白くないので、アイコンフォントのMaterial Symbolsと組み合わせてみることにしました。この3枚のカードも、アイコンで装飾しています。MarpでLT会用のスライドを作るとき、文字だけだと寂しいと思います。簡単に装飾を追加できる方法として有用だと思ったので、今回紹介します。
-->

---

## <span class="material-symbols-outlined blue">info</span> Material Symbolsとは

Googleが提供する**可変フォント**形式のアイコンセットです。

- 1つのフォントファイルに多数のアイコンを収録
- 名前(リガチャ)を書くと、そのアイコンが表示される
- 次の軸で見た目を調整できる
  - **Weight(太さ)**: 100〜700
  - **Fill(塗り)**: 0(線) / 1(塗りつぶし)
  - **Grade / Optical size**: 細かい見た目の調整

<!--
Material Symbolsは、Googleが提供する可変フォント形式のアイコンセットです。1つのフォントに多数のアイコンが入っていて、名前を書くとそのアイコンが表示されます。太さ、塗り、グレード、オプティカルサイズの軸で見た目を調整できるのが特徴です。
-->

---

## <span class="material-symbols-outlined blue">build</span> 準備: 読み込みの設定

Marpで使うには、次の2点が必要です。

1. **`html: true`** を指定して、HTMLの`<span>`タグを有効にする
2. **Google Fonts**のCSSを`@import`で読み込み、クラスを定義する

```markdown
---
marp: true
html: true
style: |
  @import url('https://fonts.googleapis.com/css2?family=Material+Symbols+Outlined&display=block');
  .material-symbols-outlined { font-family: 'Material Symbols Outlined'; ... }
---
```

<!--
Marpで使うための準備は2つです。1つ目は、html: true を指定して span タグを有効にすること。2つ目は、Google FontsのCSSを @import で読み込み、アイコン用のクラスを定義することです。コード例は省略形なので、詳細はこのスライドのソースを参照してください。
-->

---

## <span class="material-symbols-outlined blue">edit</span> 基本の書き方

アイコン名を`<span>`の中に書くだけです。

```html
<span class="material-symbols-outlined">home</span>
<span class="material-symbols-outlined">check_circle</span>
<span class="material-symbols-outlined">rocket_launch</span>
```

表示結果:

<p>
  <span class="material-symbols-outlined">home</span>
  <span class="material-symbols-outlined">check_circle</span>
  <span class="material-symbols-outlined">rocket_launch</span>
  <span class="material-symbols-outlined">lightbulb</span>
  <span class="material-symbols-outlined">search</span>
  <span class="material-symbols-outlined">settings</span>
</p>

アイコン名は[Google Fonts のアイコン一覧](https://fonts.google.com/icons)で検索できます。

<!--
書き方は簡単で、span タグの中にアイコン名を書くだけです。home、check_circle、rocket_launch など、名前がそのままアイコンになります。アイコン名は、Google Fontsのアイコン一覧で検索できます。
-->

---

## <span class="material-symbols-outlined blue">format_size</span> サイズと色の変え方

クラスを追加して調整します。

```html
<span class="material-symbols-outlined lg blue">palette</span>   <!-- 大きく・青 -->
<span class="material-symbols-outlined sm gray">info</span>      <!-- 小さく・灰色 -->
<span class="material-symbols-outlined filled green">check_circle</span>  <!-- 塗りつぶし・緑 -->
```

<p>
  <span class="material-symbols-outlined lg blue">palette</span>
  <span class="material-symbols-outlined sm gray">info</span>
  <span class="material-symbols-outlined filled green">check_circle</span>
  <span class="material-symbols-outlined orange">schedule</span>
  <span class="material-symbols-outlined red">error</span>
</p>

<!--
クラスを追加すると、サイズや色を変えられます。lg で大きく、sm で小さく、blue や green などで色を付け、filled で塗りつぶしにします。右の表示例のように、状態に応じて色を変えると伝わりやすくなります。
-->

---

## <span class="material-symbols-outlined blue">tune</span> 塗りと太さを変える

`filled` で塗りつぶし、`w100`〜`w700` で太さを変えます。

```html
<span class="material-symbols-outlined filled">favorite</span>
<span class="material-symbols-outlined w700">settings</span>
```

**Fill(塗り)**: 0 → 1

<div class="variants big">
  <div><span class="material-symbols-outlined">favorite</span><small>0</small></div>
  <div><span class="material-symbols-outlined filled">favorite</span><small>1</small></div>
  <div><span class="material-symbols-outlined">star</span><small>0</small></div>
  <div><span class="material-symbols-outlined filled">star</span><small>1</small></div>
  <div><span class="material-symbols-outlined">home</span><small>0</small></div>
  <div><span class="material-symbols-outlined filled">home</span><small>1</small></div>
</div>

**Weight(太さ)**: 100 〜 700

<div class="variants big">
  <div><span class="material-symbols-outlined w100">settings</span><small>100</small></div>
  <div><span class="material-symbols-outlined w200">settings</span><small>200</small></div>
  <div><span class="material-symbols-outlined w300">settings</span><small>300</small></div>
  <div><span class="material-symbols-outlined w400">settings</span><small>400</small></div>
  <div><span class="material-symbols-outlined w500">settings</span><small>500</small></div>
  <div><span class="material-symbols-outlined w600">settings</span><small>600</small></div>
  <div><span class="material-symbols-outlined w700">settings</span><small>700</small></div>
</div>

<!--
塗りと太さの調整です。filled クラスで線から塗りつぶしに切り替わります。太さは w100 から w700 まで7段階です。下の比較で違いを確認してください。
-->

---

## <span class="material-symbols-outlined blue">tune</span> Grade(線の太さの微調整)

```html
<span class="material-symbols-outlined g-25">search</span>  <!-- Grade -25 -->
<span class="material-symbols-outlined g200">search</span>  <!-- Grade 200 -->
```

**Grade**: 線の太さを、サイズを変えずに微調整(-50 〜 200)

<div class="variants big">
  <div><span class="material-symbols-outlined g-25">search</span><small>-25</small></div>
  <div><span class="material-symbols-outlined">search</span><small>0</small></div>
  <div><span class="material-symbols-outlined g200">search</span><small>200</small></div>
</div>

<!--
さらに細かい調整として、まずGradeです。Gradeは、アイコンのサイズを変えずに、線の太さだけを微調整できる軸です。ダークモードで文字が太って見えるのを補正する、といった用途で使われます。違いは小さいので、こだわりたいときに使う程度で大丈夫です。
-->

---

## <span class="material-symbols-outlined blue">tune</span> Optical size(サイズに合わせた最適化)

<style scoped>
.variants.big .material-symbols-outlined { font-size: 4em; }
.variants { gap: 32px; }
.overlay { position: relative; display: block; width: 1em; height: 1em; font-size: 4em; margin: 0 auto; }
.overlay .material-symbols-outlined { position: absolute; left: 0; top: 0; font-size: 1em !important; }
.overlay .material-symbols-outlined:last-child { opacity: 0.75; }
</style>

```html
<span class="material-symbols-outlined o20">search</span>  <!-- 小さい表示向け -->
<span class="material-symbols-outlined o48">search</span>  <!-- 大きい表示向け -->
```

**数値が小さいほど線が太く、大きいほど細く**なります(20 〜 48)。
表示サイズに合わせると、小さくても潰れにくく、大きくても太すぎません。

<div class="variants big">
  <div><span class="material-symbols-outlined o20">search</span><small>20</small></div>
  <div><span class="material-symbols-outlined">search</span><small>24</small></div>
  <div><span class="material-symbols-outlined o40">search</span><small>40</small></div>
  <div><span class="material-symbols-outlined o48">search</span><small>48</small></div>
  <div>
    <span class="overlay"><span class="material-symbols-outlined red o20">search</span><span class="material-symbols-outlined blue o48">search</span></span>
    <small>20(赤)と48(青)を重ねた図</small>
  </div>
</div>

<!--
次にOptical sizeです。これは、表示するサイズに合わせて線の太さや細部を最適化する軸です。数値が小さいと線が太くなり、小さく表示しても潰れにくくなります。数値が大きいと線が細くなり、大きく表示しても太すぎません。同じ大きさで並べると違いが小さいので、一番右に、20を赤、48を青にして重ねた図を置きました。赤がはみ出している部分が、線の太さの差です。
-->

---

## <span class="material-symbols-outlined blue">tune</span> 組み合わせと任意の値

クラスは組み合わせられます。CSS変数で細かい値も指定できます。

```html
<span class="material-symbols-outlined filled w700 red">favorite</span>
<span class="material-symbols-outlined w100 o48 blue">favorite</span>
<span class="material-symbols-outlined green" style="--wght:250; --fill:1">favorite</span>
```

<div class="variants big">
  <div><span class="material-symbols-outlined filled w700 red">favorite</span><small>filled w700</small></div>
  <div><span class="material-symbols-outlined w100 o48 blue">favorite</span><small>w100 o48</small></div>
  <div><span class="material-symbols-outlined green" style="--wght:250; --fill:1">favorite</span><small>--wght:250 --fill:1</small></div>
</div>

指定できる変数

<small>`--fill`(0〜1) / `--wght`(100〜700) / `--grad`(-50〜200) / `--opsz`(20〜48)</small>

<!--
クラスは組み合わせて使えます。さらに、CSS変数を直接指定すれば、250のような中間の太さも指定できます。指定できる変数は、fill、wght、grad、opsz の4つです。
-->

---

## <span class="material-symbols-outlined blue">flag</span> 見出し・箇条書きへの応用

<ul class="status">
  <li><span class="material-symbols-outlined filled green">check_circle</span> 目的を明確にする</li>
  <li><span class="material-symbols-outlined filled green">check_circle</span> 読み込み設定を済ませる</li>
  <li><span class="material-symbols-outlined orange">schedule</span> デザインを調整する</li>
  <li><span class="material-symbols-outlined red">cancel</span> 外部フォントに依存しない(※注意参照)</li>
</ul>

箇条書きの**記号の代わりに**アイコンを置くと、状態が一目で分かります。

<!--
実際の応用例です。箇条書きの記号の代わりにアイコンを置くと、完了、進行中、NGといった状態が一目で分かります。色とアイコンの形を両方使うと、色の違いが分かりにくい人にも伝わります。
-->

---

## <span class="material-symbols-outlined blue">dashboard</span> カード型レイアウトへの応用

<div class="cards">
  <div class="card">
    <span class="material-symbols-outlined lg blue">speed</span>
    <h3>高速</h3>
    <p>HTMLとCSSで<br/>素早く作成できる</p>
  </div>

  <div class="card">
    <span class="material-symbols-outlined lg green">group</span>
    <h3>共有</h3>
    <p>Markdownなので<br/>差分管理しやすい</p>
  </div>

  <div class="card">
    <span class="material-symbols-outlined lg orange">security</span>
    <h3>安全</h3>
    <p>PDFやPPTXへの<br/>書き出しに対応</p>
  </div>
</div>

<!--
もう1つの応用が、カード型のレイアウトです。アイコン、見出し、説明の3点セットを横に並べると、スライドが一気に整って見えます。Flexboxのシンプルなスタイルだけで作れます。
-->

---

## <span class="material-symbols-outlined orange">warning</span> 注意点

<ul class="status">
  <li class="icon-list-item warning"><b><code>html: true</code>が必要</b>です。無いと<code>&lt;span&gt;</code>が除去されます。</li>
  <li class="icon-list-item warning">フォントは<b>ネット接続時のみ</b>読み込まれます。<br>オフライン環境では、アイコン名の文字がそのまま表示されます。</li>
  <li class="icon-list-item warning">PDF書き出し時も<b>ネット接続が必要</b>です。事前に確認しましょう。</li>
  <li class="icon-list-item info">装飾用のアイコンには <code>aria-hidden="true"</code> を付けると、<br/>読み上げ時に無視されます。</li>
  <li class="icon-list-item info">利用条件は<a href="https://fonts.google.com/icons">Google Fonts</a>の案内を確認してください。</li>
</ul>

<!--
注意点です。まず html: true が必須です。また、フォントはネット接続時のみ読み込まれるので、オフラインだとアイコン名の文字がそのまま表示されます。PDF書き出し時にも接続が必要です。装飾用のアイコンには aria-hidden を付けると、読み上げで無視されます。利用条件はGoogle Fontsの案内も確認してください。
-->

---

<!-- _class: lead -->

## <span class="material-symbols-outlined blue">flag</span> まとめ

<p>
<span class="material-symbols-outlined lg green filled">check_circle</span>
</p>

1. `html: true` と `@import` でフォントを読み込む
2. `<span class="material-symbols-outlined">アイコン名</span>`<br/>で配置する
3. クラスでサイズ・色・塗りを調整する
4. 装飾として使い、意味の伝達は文字でも行う

<!--
まとめです。html: true と @import でフォントを読み込み、span タグでアイコンを置き、クラスでサイズ・色・塗りを調整します。アイコンは装飾として使い、意味の伝達は文字でも行うのがポイントです。最後まで読んでいただき、ありがとうございました。
-->
