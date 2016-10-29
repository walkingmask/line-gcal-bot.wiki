line-gcal-bot の使い方

[[Read in english|Usage]]

# 準備

## direnv のインストール

ローカル開発時の GOPATH を direnv で管理しているので，インストールしておきます．macos であれば brew で簡単に入れることができます．

```
brew install direnv
```

## Google Cloud Platform の登録

Google App Engine (GAE) を使うので，Google Cloud Platform への登録を行います．下記のリンク先のページが参考になると思うので，「GCPプロジェクトの新規作成」の項までを行ってください．クレジットカードが必要です．

[初心者のためのGCPプロジェクト始め方入門](http://www.apps-gcp.com/gcp-startup/)

プロジェクトを作成したら，プロジェクトの ID をメモしておきます．

## LINE Messaging API の登録

メインの LINE Messaging API (LMA) を使用するための登録をします．下記のリンク先のページが参考になると思うので，「3. LINE Developers の設定」の項までを行ってください．

[わずか5分。新LINE Messaging APIでbotを作ってみた手順全公開](https://bita.jp/dml/line-messaging-api-exp)

作成したら，Webhook URL に先ほどの GAE のプロジェクトの ID を含めた次のような URL を登録しておきます．

```
https://<プロジェクトID>.appspot.com/callback)
```

また，"Channel Secret" と "Channel Access Token" をメモしておき，QRコードを "qrcode.png" という名前で保存しておいてください．

## GAE/Go SDK のインストール

GAE で Go を扱うための SDK をインストールします．macos であれば brew で簡単に入れることができます．

```
brew install app-engine-go-64
```

下記の記事を参考に deploy まで進めるかといいと思います．goapp deploy を実行すると，最初は認証を求められると思うので，Google Cloud Platform で登録したメールアドレスとパスワードを入力します．

[Google App EngineでGoのウェブアプリケーションをまず動かしてみる](http://qiita.com/taizo/items/845fcfc58cfd0b30020a)

成功したのを確認したら，作成したディレクトリなどは今後必要ないので，削除して構いません．以上で準備完了です．

# インストール

## ダウンロード

このリポジトリをクローンします．

```
git clone https://github.com/walkingmask/line-gcal-bot.git
```

クローンしたら，/app ディレクトリへ移動します．この時，direnv がエラーを吐いていれば指示に従って下さい．

## go の依存ライブラリのインストール

```
goapp get -u google.golang.org/appengine
goapp get -u golang.org/x/net/context
goapp get -u github.com/joho/godotenv
goapp get -u github.com/line/line-bot-sdk-go/linebot
```

direnv によって，これらはプロジェクトのディレクトリ直下にインストールされます．

## HTML の編集

app/index.html を適当に編集してください．Webブラウザから GAE にアクセスした際に表示されます．また，qrcode.png　を app/img/ に移動しておきます．プロジェクトを自分のリポジトリで管理して外部公開する際は，この qrcode.png の扱いには気をつけて下さい．

## app.env の作成

app/app.env.temp を app/app.env に名前を変更します．変更したら <Channel Secret> と <Channel Access Token> の部分に先ほどメモしておいた LMA の "Channel Secret" と "Channel Access Token" を記入しておきます．このファイルはとても大事なものなので，外部公開などは絶対にしないように気をつけて下さい．

以上でインストールは完了です．

# ローカルテスト

正常に動作するか，まずはローカル環境でテストします．app/ にて以下のコマンドを実行して "http://localhost:8080" へWebブラウザでアクセスしてください．

```
goapp serve
```

先ほど作成した HTML と QR コードが表示されれば成功です．

# デプロイ

GAE にデプロイします．app/ に移動して以下のコマンドを実行します．

```
goapp deploy -application <プロジェクトID> -version 1
```

デプロイが成功したら，https://<プロジェクトID>.appspot.com へアクセスします．うまく HTML が表示されていれば，スマートフォンから LINE を開いて，QR コードで BOT を友達登録します．友達登録メッセージが送られてきたら成功です．

# 使い方

準備中．