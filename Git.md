## Github flow sample

1. git cloneする  
**Forkしない**。Forkしてしまうとリモートリポジトリ(origin)にPushできないもよう。 
  ```
  # git clone tnumata3632/RakuTabi
  ```  

2. 機能を追加するトピックブランチを作成しチェックアウトする  
masterから新しいブランチを作成する。 
ブランチ名は`<開発機能>_<issue番号>`とする
  ```
# git branch toppage_#2
# git checkout toppage_#2
```  

1. トピックブランチでコードを書く  
masterブランチを更新しないように、作業前には`git branch -vv` でどのブランチをチェックアウトしているか必ず確認しましょう。

1. 追加・修正したソースをコミット 
**コミットメッセージにissue番号を必ず含める** 
  ```
# git add .  
# git commit -m 'Add #2'
```

1. Githubにトピックブランチをpush  
**masterをpushしないように気をつける**。
  ```
# git push -u origin toppage_#2
```  

1. Pull Request前に最新の状態を取得しマージできるか確認する  
masterに移動してpullし最新の状態を取得。更新があった場合は、ブランチに戻ってmasterをマージする。

  ```
# git checkout master
# git pull
 
# git checkout toppage_#2
# git merge master
```
コンフリクトが発生した場合は、該当のファイルを編集してコンフリクトを解消するか、merge取り消し（下記コマンド）を行う。**※merge取り消しは根本的な解決とはならないので、コンフリクトが発生して解消出来ない場合はchatworkで相談すること**。
  ```
# git reset --hard ORIG_HEAD
```  
merge後、commitとpushを行う。  

1. Pull Request前にローカルで稼働確認とテストが実行できることを確認する  
  ```
# rake test
``` 

1. Pull Requestを行う  
メッセージは**日本語**でわかり易く書く
  ```
git pull-request -m 'xx機能を追加'
```
※ Pull Request後にソースを修正する場合は、対象のブランチでコミットしpushすればPull Requestに反映される


## Tips

### gitコマンドのエイリアスの設定
  ```
$ git config --global alias.co checkout
$ git config --global alias.ci commit
$ git config --global alias.st status
$ git config --global alias.br branch
```
######（参考）[Asial Blog](http://blog.asial.co.jp/845)   

***

### リモートのmasterではなくbranchをcheckout
  git checkout -b <ローカルのbranch名> <リモートのbranch名>
  ```
$ git checkout -b screen_issue18 origin/screen_issue18
```  
  
リモートのbranch名を確認する場合は、`git branch -r` を実行   
branchにかぶせて修正する場合は、`git push`を実行

***

### Pull Requestをcheckout
  誰かが作成したPull Requestをブランチとしてローカルにコピーする。動作確認など行う場合。
  Pull RequestのURLを指定する。
  ```
$ git checkout https://github.com/octocat/Spoon-Knife/pull/3166
```

***

### HerokuのGitリポジトリをローカルのgit remoteに登録しpushできるようにする
  GithubからRakuTabiをcloneしただけでは、git remoteにherokuが登録されていないので、herokuにpushすることができない。  
ローカルのgit remote にherokuのリポジトリを登録する。
  ```
$ heroku git:remote --app rakutabi-stg
```  
または  
  ```
$ git remote add rakutabi-stg git@heroku.com:rakutabi-stg.git
```  

***

### Herokuのステージング環境にローカルのbranchをpush
  上記のgit remoteが設定されている前提。    
ステージング環境の**masterを指定**してpushする。
  ```
$ git push rakutabi-stg local_branch_issue10:master
``` 

***

### ローカル作業を保存/復元する

ローカル作業をスタックに保存

```
$ git stash save ...
```

スタックの確認
```
$ git stash list
```

スタックから復元（スタックから取り除く）

```
$ git stash pop ...
```

スタックから復元（スタックに残す）
```
$ git stash apply ...
```

***

### ローカルのmaster強制的にリモートで上書き
ローカルのmasterがおかしくなった時に発動

```
git fetch origin
git reset --hard origin/master
```

***

### branch名の変更

```
git branch -m old_name new_name
```

***

### DB更新
ローカル

```
rake db:reset db:migrate db:seed
```

Heroku

```
heroku run rake --app rakutabi db:reset db:migrate db:seed
```