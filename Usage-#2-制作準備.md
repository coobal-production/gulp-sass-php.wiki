# 制作準備

## テンプレートのダウンロード

ターミナル（コマンドプロンプト）を開き、XAMPP（MAMP）のhtdocsに移動し、本repositoryをローカルにcloneします。

``` terminal
Windows
cd C://xampp/htdocs

Mac
cd /Applications/MAMP/htdocs
```

``` git
git clone git@github.com:coobal-production/gulp-sass-php.git my_app

※my_appは任意のディレクトリ名
```

Gitをインストールしていない場合はDownload Zipをクリック、ダウンロードしたのち、解凍して出来たディレクトリをXAMPP（MAMP）のhtdocsに入れてください。
※ここではディレクトリ名をmy_appとします


## npm install

my_appに移動し、npm installを実行します。

``` terminal
cd my_app
npm install
```


## httpd設定

XAMPP（MAMP）のhttpdを設定します。

### Windows

下記ファイルをエディタで開き、virtualhostを有効（コメントアウトを解除）にします。

``` path
C://xampp/apache/conf/httpd.conf
```

``` diff
- # Include conf/extra/httpd-vhosts.conf
+ Include conf/extra/httpd-vhosts.conf
```

次に使用するPort番号を追加します。

```httpd.conf
Listen 80
```

この直後に 8080〜 を追加していきます（〜8090程度まででよいかと思います）。

```httpd.conf
Listen 80
Listen 8080
Listen 8081
Listen 8082
...
Listen 8090
```

### Mac

基本的にWindowsと同様の操作です。

``` path
/Applications/MAMP/conf/apache/httpd.conf
```

``` diff
- # Include /Applications/MAMP/conf/apache/extra/httpd-vhosts.conf
+ Include /Applications/MAMP/conf/apache/extra/httpd-vhosts.conf
```

```httpd.conf
Listen 80
Listen 8080
Listen 8081
Listen 8082
...
Listen 8090
```

## VirtualHostの設定

次にVirtualHostの設定です。
先ほどIncludeを有効にしたファイル（httpd-vhosts.conf）を開き、下記を追加します。

### Windows

``` httpd-vhosts
<VirtualHost *:8080>
    DocumentRoot "C://xampp/htdocs/my_app/public_html"
    ServerName localhost
</VirtualHost>
```

### Mac

``` httpd-vhosts
<VirtualHost *:8080>
    DocumentRoot "/Applications/MAMP/htdocs/my_app/public_html"
    ServerName localhost
</VirtualHost>
```

8080というPort番号は、gulpfile.js 122行目の数字とリンクしています。
他の番号にする場合、gulpfile.jsも併せて変更してください。


## XAMPP（MAMP）起動

XAMPP（MAMP）を起動します。


## gulp起動

ターミナル（コマンドプロンプト）でmy_appに移動し、下記コマンドを実行します。

``` terminal
gulp
```

自動的にブラウザが立ち上がり、ページが表示されればOKです。

