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