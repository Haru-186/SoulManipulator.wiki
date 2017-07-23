Tips をまとめていきます。

# 環境構築

## Gitセットアップ

**1. GitHubにユーザ登録**  
Webサイトの手順に沿って実施。

**2. Git for Windows のインストール**  
以下のページから Windows 用の git をインストールする。  
https://git-for-windows.github.io/

git は、Git Bash から使用できます。  
Git Bash の軌道手順は以下のとおり。

1. エクスプローラで任意のフォルダを開く
2. 右クリックし、「Git Bash Here」を選択。  
    すると、そのフォルダで Git Bash が開かれる。

補足)
Git の使い方は以下の Qiita のページが参考になる。  
http://qiita.com/ay3/items/8d758ebde41d256a32dc

## RPGツクールのインストール
省略

---
# Git の使い方

## 作成したてのリポジトリにファイルを追加する方法
実施済みなので、このプロジェクトでは不要だが、忘れないために記載。 　

1. 構成管理をするフォルダのルートで、Git Bash を開く。
2. Git Bash 上で `git init`　と入力。 (PCのローカルに git のメタファイルが作られる. → 「.git」フォルダ)
3. Git Bash 上で `git remote add origin https://github.com/Haru-186/SoulManipulator` と入力。   
    (origin という名前で、今後はこのリポジトリにアクセスする)  
4. Git Bash 上で `git add .`　と入力。 (現在のフォルダ以下のファイルすべてをステージング(コミットする手前の状態)にする.)  
    注) 構成管理したくないファイルがある場合は、「.gitignore」にあらかじめ記載しておく。(ファイル名, フォルダ名, 拡張子名, etc)  
    このリポジトリにも .gitignore は追加済み。
5. Git Bash 上で `git commit` と入力。 (ステージングした変更を PCローカルのリポジトリにコミットする.)  
    viが起動しログの入力を求められるので、以下の手順でログを入力する。  
    1. 「i」キーを押し、入力モードに入る.
    2. 任意のメッセージを入力する。全角入力も可。  
        1行目は概要。2行目は空行とし、3行目以降は任意で詳細情報を記載する。
    3. 入力が終わったら、「ESC」キーを押す。
    4. 半角入力モードになっていることを確認したうえで、`:wq` と入力し、「Enter」キーを押す。 (`:wq`は vi のコマンドで「保存して終了」)
    以上の手順で、PCローカルのリポジトリへのコミットが完了。 (まだ、Git Hub 上のリポジトリは更新されない)
6. Git Bash 上で `git push origin master` と入力。  
    Git Hub 上のリポジトリが更新される。

## 作成済みのリポジトリを PCローカルに取得する方法 (共同開発者向け)

1. リポジトリのファイルを取得したいフォルダ上で Git Bash を起動する。
2. Git Bash 上で、`git clone https://github.com/Haru-186/SoulManipulator`　と入力する。

## ブランチを作って開発を始める
**ブランチの作成、コミット/プッシュのやり方**
1. PCローカルでブランチを作成する。 (ブランチ名は、やることが分かるように)
    `git checkout -b <ブランチ名>`
2. リモートに作成したブランチを Git Hub のリポジトリに反映する。  
　　　　`git push origin <ブランチ名>`
3. 手順1で、作成したブランチに切り替わっているので、そのまま開発をすすめる。(modify -> commit -> push -> modify -> commit -> ...)  
    pushする時だけ注意。 `git push origin <ブランチ名>` とする。

**ブランチのマージのやり方**
1. PCローカルの masterブランチ にマージする (masterブランチは、最初から常に存在しているブランチ)
    `git checkout master` と入力し、
    `git merge <ブランチ名>` と入力する。
5. masterブランチの変更をプッシュ
    `git push origin master`
6. PCローカルのブランチを削除する  
    `git branch -d <ブランチ名>`
7. ブランチ削除をプッシュ
    `git push origin :<ブランチ名>`

---
# Gitコマンドリファレンス

## ログを見る
`git log`

log の後ろに数字を付けて、いくつまで遡ってログを表示するか指定することも可能。

##　最新のコミットと、ステージング前(add前) の diff を見る。
`git diff`

diff表示中は、矢印キーでスクロール可。
「:q」+Enter で終了。

## ファイルの変更を確認
`git status -s`

どのファイルを変更したか確認できる。

## ファイルの追加
`git add <ファイル名>`

ファイル名を 「.」 とすると、そのフォルダ以下のファイルすべてを追加する。

## ローカルリポジトリにコミット
`git commit`

-aオプション: を付けると、 `git add .`  + `git commit` と同じ振る舞いになる。  
-mオプション: `git commit -m"<log message>"` で、ログを <log message> としてコミットする。(viでの ログ入力 をスキップする)

## ローカルリポジトリの内容をグローバルリポジトリにコミット(プッシュ)
`git push origin <ブランチ名>`

これをやると他の人に見えるようになる。

## pull, fetch, merge について
http://qiita.com/osamu1203/items/cb94ef9da02e1ec3e921

pullは基本使う必要なし。(pull = fetch + merge)

## リモートブランチを消しても、git branch -a で出てくるリモート追跡ブランチを消す
```git fetch --prune```