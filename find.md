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