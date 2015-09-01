# Media Queries BreakPointsの設定

## src/_sass/application.scss line 51〜

``` sass
// デバイス定義（全端末共通、タブレット、PC）
$type: all tab pc;

// ブレイクポイントサイズ定義
$tablet: "min-width: 541px";  // #{$tablet}
$desktop: "min-width: 769px"; // #{$desktop}


//ブレイクポイント毎にデバイスを指定したうえで、_init.scssを呼び出す。

/* =====================================================

set All Devices and Smart Phone under 540px

===================================================== */
$type: all;
@import "init";

/* =====================================================

set Tablet 541px to 769px

===================================================== */
@media print, screen and ($tablet) {// 541px to 768px
  $type: tab;
  @import "init";
}

/* =====================================================

set DESKTOP 769px and more

===================================================== */
@media print, screen and ($desktop) {// 769px and more
  $type: pc;
  @import "init";
}
```

## 各scssファイル

``` sass
/* #wrapper */
#wrapper {
  @if $type == all { //全端末共通
    width: 100%;
    color: #999;
  } @else if $type == tab { //タブレット
    color: #CCC;
  } @else if $type == pc { //PC
    color: #FFF;
  }// @if
}
```

---

これでブレイクポイントごとにまとまったcssが生成されます。


## 非レスポンシブ対応

レスポンシブ対応不要の案件では、ブレイクポイント設定を全て削除すればOKです。

``` sass
/* =====================================================

set All Devices

===================================================== */
@import "init";
```

``` sass
/* #wrapper */
#wrapper {
  width: 100%;
  color: #999;
}
```
---

【参考】[【Sass】Sassでレスポンシブ！メディアクエリを便利に書こう。［バシャログ。］](http://bashalog.c-brains.jp/12/08/09-151726.php)
