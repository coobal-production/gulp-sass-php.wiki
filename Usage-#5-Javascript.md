# Javascript関数について

共通設定としていくつか用意してあります。


## 画像ロールオーバー

imgタグに.overを追加することで、hover状態になった時に ファイル名_on.拡張子 に切り替わります。

``` html
<img class="over" src="../assets/images/button.png" alt="ボタン">

↓ hoverすると

<img class="over" src="../assets/images/button_on.png" alt="ボタン">
```


## スムーズスクロール

一般的なアンカーリンクにdata-scroll属性を追加（\<a href="#hoge" data-scroll>hoge\</a>）することでスムーズスクロール付きアンカーリンクとなります。

ページトップへスクロールさせる場合は href="#page_top" としてください。
その際、bodyなどに#page_topを入れる必要はありません。

``` html
<!-- #mainにスムーズスクロール -->
<a href="#main" data-scroll>メインコンテンツ</a>

<!-- ここにスクロール -->
<div id="main">メインコンテンツ</div>


<!-- ページトップにスムーズスクロール -->
<a href="#page_top" data-scroll>ページトップへ</a>


<!-- 通常アンカー、スムーズスクロールなし -->
<a href="#anchor">アンカーリンク</a>
```

### オプション

data-scrollに数値を入れることで、スクロール位置の調整ができます。


``` html
<!-- #subから15px手前にスムーズスクロール -->
<a href="#sub" data-scroll="15">サブコンテンツ</a>

<!-- ここから15px手前にスクロール -->
<div id="sub">サブコンテンツ</div>
```


## タブ切り替え（アコーディオン）

``` html
<div data-tab>
  <ul>
    <li><a href="#tab01" data-tab-label="true">タブ01</a></li>
    <li><a href="#tab02" data-tab-label>タブ02</a></li>
    <li><a href="#tab03" data-tab-label>タブ03</a></li>
  </ul>
  <div id="tab01" data-tab-content="true">コンテンツ01</div>
  <div id="tab02" data-tab-content>コンテンツ02</div>
  <div id="tab03" data-tab-content>コンテンツ03</div>
</div>
```

- デフォルトでアクティブにしておきたいタブ、表示させておきたいコンテンツの属性値を true にしてください
- htmlタグ、構造については data-tab 内であればどのような形でも動作します

html構造を変えればアコーディオンにすることもできます。

``` html
<div data-tab>
  <div><a href="#acc01" data-tab-label>アコーディオン01</a></div>
  <div id="acc01" data-tab-content>コンテンツ01</div>
  <div><a href="#acc02" data-tab-label>アコーディオン02</a></div>
  <div id="acc02" data-tab-content>コンテンツ02</div>
  <div><a href="#acc03" data-tab-label>アコーディオン03</a></div>
  <div id="acc03" data-tab-content>コンテンツ03</div>
</div>
```

### オプション

\<div data-tab> に属性を加えることでアニメーションやスピードを調整できます。

``` thml
<!-- アニメーション：フェード　スピード：1sec -->
<div data-tab data-tab-effect="fade" data-tab-speed="1000">

<!-- アニメーション：スライド　スピード：.3sec -->
<div data-tab data-tab-effect="slide" data-tab-speed="300">
```

- アニメーションは fade、slide の2種類です。
- デフォルトはアニメーションなし、スピード.5secです。


## モーダルウィンドウ

[Nivo Lightbox](http://docs.dev7studios.com/jquery-plugins/nivo-lightbox)を使用しています。

.popup をトグルとして設定しています。

``` html
<a class="popup" href="http://www.coobal.co.jp/common/img/_sample/1.jpg" data-lightbox-type="iframe" data-lightbox-gallery="gallery1" title="This is Image.">
  <img src="http://www.coobal.co.jp/common/img/_sample/1.jpg" width="80" alt="sample">
</a>

<a class="popup" href="https://www.youtube.com/watch?v=eYVT1M_Rjp0" data-lightbox-gallery="gallery1" title="This is Youtube.">Youtube</a>
```
