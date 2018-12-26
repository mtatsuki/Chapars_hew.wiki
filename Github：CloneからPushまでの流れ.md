参考URL（ https://employment.en-japan.com/engineerhub/entry/2017/01/31/110000 ）

## ファイルをクローンする<br>
$ git clone URL                   ---URLにコピーしたURL

## ブランチを切る<br>
$ git branch feature/hogehoge     ---feature/hogehogeに作りたいブランチの名前

## ブランチ一覧<br>
$ git branch                      --- ＊が現在いるブランチ<br>
  develop<br>
  feature/hogehoge<br>
＊ feature/testtest<br>
  master<br>

## ブランチの切り替え<br>
$ git checkout feature/hogehoge   ---feature/hogehogeに移動したいブランチ名<br>

## 編集してコミット<br>
$ git add filename                ---filenameに編集したファイル名<br>
// $git add -A                   ---新規、変更、消去したファイルすべてを選択<br>
$ git commit -m "コメント"        ---コメントにコミット内容記述

## 直前のコミット内容変更<br>
$ git commit --amend -m "コメント"<br>

## コミット履歴確認<br>
$ git log --oneline---終わるとき「q」をうつ<br>
$ git --no-pager log --oneline -n 10---最後から10件分のコミットを表示<br>

## プッシュしてGitに上げる<br>
$ git push origin ブランチ名      ---ブランチ名に自分のブランチ名を記述<br>

## プルリクを送る<br>
Githubの自分のアカウントからリポジトリページに飛びCompare & pull requestをクリック<br>

コメントを書きCreate pull requestをクリックすれば完了<br>

## 最新のものをプルする<br>
$ git pull origin master

# ＊---よくあるエラー---＊

1. fatal: Authentication failed for 'https://github.com/hoge-user/repository-name.git/'<br>
１回目のPushででたらもう一度同じコマンドを叩く<br>
ユーザーネーム、パスワードを入力した際に出た場合<br>
該当するリポジトリまで移動し、Vimでvi .git/configを開きます。<br>
[core]<br>
    repositoryformatversion = 0<br>
    filemode = true<br>
    bare = false<br>
    logallrefupdates = true<br>
    ignorecase = true<br>
    precomposeunicode = true<br>
[remote "origin"]<br>
    url = https://github.com:hoge/repository.git<br>
    fetch = +refs/heads/*:refs/remotes/origin/*<br>
[branch "master"]<br>
    remote = origin<br>
    merge = refs/heads/master<br>
以上のようになっているかと思います。<br>
[remote "origin"]内のurl = https://github.com:hoge/repository.gitをurl = git@github.com:hoge/repository.gitに変更します。<br>
これでusernameとpasswordは聞かれずにpushすることができます。<br>


***

2. fatal: Unable to look up git@github.com:hoge (port 9418) (nodename nor servname provided, or not known)<br>
[core]<br>
    repositoryformatversion = 0<br>
    filemode = true<br>
    bare = false<br>
    logallrefupdates = true<br>
    ignorecase = true<br>
    precomposeunicode = true<br>
[remote "origin"]<br>
    url = git://git@github.com:hoge/repository.git<br>
    fetch = +refs/heads/*:refs/remotes/origin/*<br>
[branch "master"]<br>
    remote = origin<br>
    merge = refs/heads/master<br>
という風に表示され、一見変な記述がないように見えますが、url = git://git@github.com:hoge/repository.gitという記述になっている。<br>
この箇所をurl = git@github.com:hoge/repository.gitに修正することでpushがうまくいく。<br>``
***

***
