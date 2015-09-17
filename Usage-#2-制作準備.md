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
<VirtualHost *:80>
    DocumentRoot "C://xampp/htdocs"
    ServerName localhost
</VirtualHost>

<VirtualHost *:8080>
    DocumentRoot "C://xampp/htdocs/my_app/public_html"
    ServerName localhost
</VirtualHost>
```

### Mac

``` httpd-vhosts
<VirtualHost *:80>
    DocumentRoot "/Applications/MAMP/htdocs"
    ServerName localhost
</VirtualHost>

<VirtualHost *:8080>
    DocumentRoot "/Applications/MAMP/htdocs/my_app/public_html"
    ServerName localhost
</VirtualHost>
```

8080というPort番号は、gulpfile.js 122行目の数字とリンクしています。
他の番号にする場合、gulpfile.jsも併せて変更してください。


## XAMPP（MAMP）起動

XAMPP（MAMP）を起動し、Apache（サーバ）を立ち上げます。


## gulp起動

ターミナル（コマンドプロンプト）でmy_appに移動し、下記コマンドを実行します。

``` terminal
gulp
```

``` terminal
[h:m:s] Using gulpfile /ディレクトリパス/mu_app/gulpfile.js
[h:m:s] Starting 'browser-sync'...
[h:m:s] Finished 'browser-sync' after 11 ms
[h:m:s] Starting 'watch'...
[h:m:s] Finished 'watch' after 32 ms
[h:m:s] Starting 'default'...
[h:m:s] Finished 'default' after 3.3 μs
[BS] Proxying: http://localhost:8080
[BS] Access URLs:
 -------------------------------------
       Local: http://localhost:3000
    External: http://IPアドレス:3000
 -------------------------------------
          UI: http://localhost:3001
 UI External: http://IPアドレス:3001
 -------------------------------------
```

上記が表示され、http://localhost:3000 が自動的に開き、ページが表示されればOKです。

また、同じローカルネットワーク上で http://IPアドレス:3000 にアクセスすることで、スクロールやフォーム入力、クリック等の挙動がsyncされます。

※Port:3001で管理画面にアクセスでき、syncの設定を変更できます。

### gulp task

- src/_sass/\*\*/\*.scss
- public_html/assets/javascripts/application.js
- public_html/\*\*/\*.php

上記ファイルの監視対象としており、各ファイルが更新されたら自動でコンパイル及びブラウザリロードされます。

### css minify

ターミナル（コマンドプロンプト）でmy_appに移動し、下記コマンドを実行します。

``` terminal
gulp cssmin
```

application.cssがminifyされ、application.min.cssが生成されます。

※application.jsは更新するたびに自動でminifyされます。