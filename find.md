## findについて
<!-- findのコマンドについての説明 -->
ファイル検索 ファイルに対して追加の処理を行痛いときはこのページを参考にしてください。

「find」は、場所を指定してファイルやディレクトリを検索するコマンドです。

## -mtime/-mmminオプション
<!-- 経過日数で検索 -->
```zsh
find [ディレクトリ] -mtime [経過日数]
```

## -atime/-aminアクセス日時
<!-- アクセス日時で検索 -->
```zsh
find [ディレクトリ] -atime [経過日数]
find [ディレクトリ] -amin [経過分数]
```

## 深さ指定
```zsh
find [ディレクトリ] -maxdepth [深さ]
```

## 組み合わせ
zshファイルの検索
```zsh
.zshrc find . -maxdepth 1 | grep z
```
他のやり方
```zsh
ls -a | grep z
```

```zsh
find . -type f -name "*.txt" -exec echo "ファイル名: {}" \;
```


指定ファイルを検索して移動する
```zsh
find . -type f -name "*.txt" -exec mv {} ~/Desktop/ \;
find ~/Desctop/ \; -type f -name "*.txt" -exec mv {} ./ \;
```

### -execについて
exec コマンドを使うと、同じプロセス内で外部コマンドが実行される。
用途として考えられるのは、もしラッパースクリプトを作って別のスクリプトを呼び出す必要がある場合、ラッパースクリプトから exec を使って別のスクリプトを呼び出すようにすれば、余分なプロセスを作成しないで済む。
`-exec: no terminating ";" or "+"`
;か+を指定しないとエラーになる。`+`は複数の実行を行うときに使う。

> \\;は「;」を表す。 execには 「;」が必要。

