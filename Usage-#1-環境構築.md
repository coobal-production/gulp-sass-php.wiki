gulp-sass-php usage #1

# 使用にあたって


## 注意

このテンプレートは、ローカルのPHP環境下で制作することを前提としています。


## 必要なもの

- node.js
  - gulp
  
- XAMPP or MAMP


## 準備

### node.jsのインストール

#### Windows

http://nodejs.org/

INSTALLをクリックしてインストーラーをDLし起動、インストールします。

#### Mac

[homebrew](http://brew.sh/index_ja.html)からインストールするのがよいかと思います。


インストールが完了したらターミナル（コマンドプロンプト）を起動し、以下のコマンドを実行します。

``` terminal
node -v
```

バージョン番号が表示されればインストール完了となります。

### gulpのインストール

続いてgulpをインストールします。

以下のコマンドでgulpをインストールできます。

``` terminal
npm install gulp -g
```

Macの場合、root権限での実行を求められるのでs udo npm〜 と入力してください。

node.js同様にバージョンを確認します。

``` terminal
gulp -v
```

バージョン番号が表示されればインストール完了です。

### XAMPP（MAMP）のインストール

#### Windows

[XAMPP](https://www.google.co.jp/search?client=safari&rls=en&q=XAMPP%E3%80%80%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB&ie=UTF-8&oe=UTF-8&gfe_rd=cr&ei=TLLeVYHfI7D98wfJ1o2ICQ)を参考にインストールしてください。

#### Mac

[MAMP](https://www.google.co.jp/search?client=safari&rls=en&q=XAMPP%E3%80%80%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB&ie=UTF-8&oe=UTF-8&gfe_rd=cr&ei=TLLeVYHfI7D98wfJ1o2ICQ#q=mamp+%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)を参考にインストールしてください。

### Port設定

XAMPP（MAMP）のapacheで使用するPort番号を8080から80に変更します。

---

初期設定は以上です。