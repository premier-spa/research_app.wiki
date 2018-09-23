# 開発ルール

## 環境構築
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

## 開発手順
1. issue を登録する
2. 開発する
3. Pull Request を送る
4. マージ担当がコードレビュー、マージを行う

### 1. issue を登録する
足りない機能やバグなどを issues に登録する。

### 2. 開発する
開発には git-flow を採用している。

```
# ブランチを切る前に master ブランチを最新の状態にする
$ git pull origin master

# ブランチを作成
$ git branch feature/{機能名(英語)}

# 作成したブランチにチェックアウト
$ git checkout feature/XXXXX

# 適宜コミットをしていく
$ git add {編集したファイル}
$ git commit -m "{コミットメッセージ} #{issue の番号}"

# 開発が終わったらリモート (Github) に push する
$ git push origin feature/XXXXX
```

### 3. Pull Request を送る
機能の開発が済んだら Pull Request(PR) を作成する。  
PR はコードレビューや master へのマージに使用する。  
コードレビュー者は自分以外の開発メンバーをアサインする。  

### 4. マージ担当がコードレビュー、マージを行う
マージ担当に指名された場合、コードレビューを行う。  
特にルールは設けないが解決策などを一緒に提示してもらえるとありがたい。  

コードの確認が済んだら、マージを行う。  
マージ担当が複数人いた場合でも、誰か1人が確認すればマージしても良いことにする。  
