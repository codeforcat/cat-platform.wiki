# 開発環境の立ち上げ

## 必要なもの

Docker for Mac, node, npm

## 初回

Docker for Macを立ち上げる。

その後、以下のコマンドをたたく。

※「env」フォルダが必要です。別途お渡しします。

    $ docker-compose build --no-cache
    $ docker-compose up -d
    $ docker-compose run web python manage.py migrate
    $ docker-compose run web python manage.py createsuperuser
       # ↑管理者ユーザーを作成（対話式）
    $ docker-compose down
    $ docker-compose up -d
    $ npm i
    $ npm run build

## ２回目以降

    $ docker-compose up -d

## modelを変更したら

    $ docker-compose run web python manage.py makemigrations
    $ docker-compose run web python manage.py migrate

## jsのライブラリを追加＆ソースを修正したら

    $ npm i
    $ npm run build

## 開発環境が立ち上がったら

* http://0.0.0.0:8000/  <- インターフェース画面
* http://0.0.0.0:8000/api/v1/  <- DjangoのAPI

## Dockerで立ち上がっているコンテナに入る

    docker-compose exec web bash