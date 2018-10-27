# 開発ルール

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

## その他

### コンフリクトの解消法
以下のコマンドで解消します。
```
# ローカルの master を最新にする
$ git pull origin master

# 対象ブランチにチェックアウトし master にリベースする
$ git checkout feature/own_branch
$ git rebase master

# コンフリクトが起きた場合ファイルを確認しながら編集
$ git status
... コンフリクトしているファイルが表示される ...
$ vim conflict.txt

# コンフリクトを解消して add しリベースを完了させる
$ git add conflict.txt
$ git rebase --continue
```
