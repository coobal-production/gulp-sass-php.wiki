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

1. ページトップへスクロールさせる場合は href="#page_top" としてください。
  その際、bodyなどに#page_topを入れる必要はありません。

2. data-scroll="(int)"でスクロール位置を調整できます。

``` html
<!-- #mainにスムーズスクロール -->
<a href="#main" data-scroll>メインコンテンツ</a>

<!-- ここにスクロール -->
<div id="main">メインコンテンツ</div>


<!-- #subから15px手前にスムーズスクロール -->
<a href="#sub" data-scroll="15">サブコンテンツ</a>

<!-- ここから15px手前にスクロール -->
<div id="sub">サブコンテンツ</div>


<!-- スムーズスクロールしない -->
<a href="#tab1">タブ 01</a>
```


## モーダルウィンドウ

[Nivo Lightbox](http://docs.dev7studios.com/jquery-plugins/nivo-lightbox)を使用しています。

.popup をトグルとして設定しています。

``` html
<a class="popup" href="http://www.coobal.co.jp/common/img/_sample/1.jpg" data-lightbox-type="iframe" data-lightbox-gallery="gallery1" title="This is Image.">
  <img src="http://www.coobal.co.jp/common/img/_sample/1.jpg" width="80" alt="sample">
</a>

<a class="popup" href="https://www.youtube.com/watch?v=eYVT1M_Rjp0" data-lightbox-gallery="gallery1" title="This is Youtube.">Youtube</a>
```