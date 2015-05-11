## Gitのインストールについて

### Windows
[msysGit](https://msysgit.github.io/)をインストールする。

### Mac
インストール済み。古いバージョンがインストールされている場合はバージョンアップすること。

### Linux
パッケージで提供されているが古いので、最新版のソースからインストールすること。

## Gitのバージョンを確認
```
$ git --version
```

## Gitの基本的な使い方について

### リポジトリを初期化する
```
$ git init
```

### リポジトリの状態を確認する
```
$ git status
```

### ファイルをステージ(インデックス)に追加する
```
$ git add
```

### 変更をローカルリポジトリにコミットする
```
# 詳細なコミットメッセージを記述する
$ git commit
```
エディタが立ち上がり詳細なコミットメッセージを記述することができる。
何も書かずにエディタを閉じることでコミットを中止できる。

```
# 1行コミットメッセージを記述する
$ git commit -m "my first commit"
```
-mオプションを付けることで、簡単なメッセージを記述できる。

### コミットログを表示する
```
$ git log
```

```
# コミットメッセージを1行のみ表示する
$ git log --pretty=short
```

```
# 指定のディレクトリ、ファイルのログを表示する
$ git log README.md
```

### 差分を表示する

```
# ワーキングツリーとステージの差分を表示する
$ git diff
```

```
# ワーキングツリーと最新コミットの差分を表示する
$ git diff HEAD
```

```
# 指定のファイルの差分を表示する
$ git diff README.md
```

***

### ブランチを操作する
```
# ブランチを一覧表示
$ git branch
```

```
# ブランチを作成
$ git branch MyBranch
```

```
# ブランチを削除
$ git branch -d MyBranch
```

```
# ブランチを切り替える(masterブランチへ切り替える)
$ git checkout master
```

```
# ブランチを作成し、切り替える
$ git checkout -b MyBranch
```

```
# ブランチをmasterへ切り替える
$ git checkout master
# ブランチをマージする(MyBranchをmasterブランチへマージする)
$ git merge --no-ff MyBranch
```

```
# コミットログをグラフで表示する
$ git log --graph
```
***

### git reset

### git commit --amend

### git rebase -i

***

### git remote add

### git push

***

### git clone

### git pull