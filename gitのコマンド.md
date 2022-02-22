# git log
```
git log --author="techiro"
```

## upstream
ローカルの変更をリモートリポジトリに送信するプロセスは、gitでは、upstreamへのプッシュと呼ばれます。「upstream」とは、ローカルで作業しているものと同じ名前のリモートブランチを示す用語です。

`git branch`で作成したブランチはローカルのみに存在します。リモートリポジトリにも同じブランチを作成するには、プッシュする際に、--set-upstreamフラグを使用します。

```

git push --set-upstream
exit 128
```
## 上流とは源流（origin）である
`--set-upstream`フラグを指定しましたが、上流は私たちのリモートリポジトリの場所をまだ把握していません。そのためターミナルで次のコマンドを実行します。

git remote  -v
次のような行が表示されます。
```
origin    https://github.com/techiro/sample.git (fetch)
origin    https://github.com/techiro/sample.git (push)
```
これらのURLは、クローンしたURLと同じものです。なぜならば、gitがリモートフォークにリンクしているためです。

これらのURLの左側に`origin`という語があります。これは、初めてクローンを行うときに、最初にリンクされたリモートリポジトリにgitが割り当てるデフォルト名です。

上流のoriginリモートリポジトリにプッシュするように指定するには、--set-upstreamフラグの後にそれをパラメータとして追加する必要があります。

コマンドは次のようになります。

```zsh
git push --set-upstream origin
exit 128
```
リモートのブランチ名を決めていないので、pushしようとしている現在のブランチ名を指定します。

```
git push --set-upstream origin develop
```


## リモートブランチを削除するコマンドと、追加するコマンド

```
cd your_project
# 状態を確認
4112  git remote -v
 4110  git remote rm origin
 4112  git remote -v
 4113  git remote add origin https://github.com/name/your_project.git
 # pushする
 git push -u origin main
 ```
