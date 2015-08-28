# Sprite / アイコンフォント生成

gulp.spritesmithを使用することで、簡単にSprite画像とcss（Retina対応）が生成出来ます。

## Sprite生成

### 画像を用意

下記ディレクトリに元となる画像を格納します。

``` path
my_app/public_html/assets/images/sprites

ex.)
icon_001.png
icon_002.png
...
```

**Retina対応ありの場合、Retina用ファイル名末尾に -2x を追加してください。**

```
ex.)
icon_001.png
icon_001-2x.png
icon_002.png
icon_002-2x.png
...
```

### 画像/css生成

ターミナル（コマンドプロンプト）でmy_appに移動し、下記コマンドを実行します。

``` terminal
cd my_app/
gulp sprite
```

**Retina対応ありの場合**

``` terminal
gulp spriter
```

これで下記ファイルが生成されます。

```
画像
public_html/assets/images
sprite.png
sprite-2x.png

css
src/_sass/modules/
_sprites.scss
```

### css読み込み設定

下記ファイル内にcss読み込みのスイッチングがあります。

``` sass
src/_sass/settings/_variables.scss

// Use sprite
$use_sprite: false;
$use_sprite_retina: false;
```

使用する方を true にすることで、cssが読み込まれます。

**※両方trueにした場合、Retina用コードは読み込まれないので注意してください。**



## アイコンフォント生成

### svgを用意

下記ディレクトリに元となるsvgを格納します。

``` path
my_app/src/_icons

ex.)
next.svg
pause.svg
play.svg
prev.svg
```

**svgファイルは高さ500に揃える必要があります**


### フォントファイル / css 生成

ターミナル（コマンドプロンプト）でmy_appに移動し、下記コマンドを実行します。

``` terminal
cd my_app/
gulp font
```

これで下記ファイルが生成されます。

```
フォントファイル
public_html/assets/fonts/
icon.svg
icon.ttf
icon.eot
icon.woff

css
src/_sass/modules/
_iconfont.scss
```

### 確認

アイコンフォント作成後、gulpを起動し /icon-sample.php にアクセスすることでフォント一覧が確認できます。


