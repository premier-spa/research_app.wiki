# 環境構築
開発環境には Docker を用いている。  
Docker の詳細な説明はここではしない。  
Mac を使う人は [Docker for Mac](https://docs.docker.com/docker-for-mac/install/) をインストールする。

その後、以下のコマンドを順次実行することで開発環境ができあがるはず。

```
# Github からリポジトリをクローン
$ git clone {リポジトリのURL}

# Docker コンテナをビルド
$ docker-compose build

# 開発用 DB の作成
$ docker-compose run web rails db:create

# マイグレート
# docker-compose run web rails db:migrate

# コンテナの作成（Rails サーバを立ち上げる）
$ docker-compose up -d
```

## Docker トラブルシューティング
以下のコマンドが開発に役に立つかも。

```
# コンテナ一覧を表示する
$ docker-compose ps

# コンテナを停止する
$ docker-compose down

# コンテナ内に ssh する
$ docker exec -it {コンテナ名またはコンテナID} bash

# コンテナに向けて Rails コマンドを実行する
$ docker-compose run web rails XXXXX

# Gemfile を編集したあとに bundle install
$ docker-compose run web bundle install
```

