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

一般的なアンカーリンク（\<a href="#hoge">hoge\</a>）を設置すればスムーズスクロール付きアンカーリンクとなります。

1. ページトップへスクロールさせる場合は href="#page_top" としてください。
  その際、bodyなどに#page_topを入れる必要はありません。

2. スムーズスクロールをさせたくない時は、aタグに属性 data-toggle を付与してください。

``` html
<a href="#main">メインコンテンツ</a><!-- #mainにスムーズスクロール -->

<div id="main">メインコンテンツ</div><!-- ここにスクロール -->

<a href="#tab1" data-togle>タブ 01</a><!-- これでスムーズスクロールしない -->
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
