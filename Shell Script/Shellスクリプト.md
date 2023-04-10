## Shell
Shell Scriptを書けるようになると、環境設定や、自動化などに大いに役立つので自分が使ったものはまとめていくことにする。
コマンドをわかりやすくするため特殊文字 ä　ö　ü　を利用する。 引数の抽象化として考えてもらえるとわかりやすいかもしれない。Equatable<T>　今回表しているのは、Tである。<>を使いたかったが、githubではhtmlと間違われるため普段使わないウムラウト付き記号で統一する。
>¨はウムラウト記号と呼ばれ、⌥　option + u を押したら入力され、続いて<a,o,u>のキーを押すことで完成する。

***

# よくあるミス
## permission denied chmod
シェルを実行する権限がない。→権限を付加する必要あり。
参考
https://github.com/techiro/techiro/wiki/chmod%E4%BD%BF%E3%81%84%E6%96%B9
***
# よく使うコマンド

## Shellコマンド確認時
`.`はフォルダを指す。
### > 確認時
```zsh
echo aaa > .
echo $?
1

cat . > file.txt
echo $?
1
```

<details>
<summary>grep ä</summary>
指定したファイルからäの文字列を検索する。
</details>

マッチングした行を出力する
sample.fa ファイル中に文字列 TNK_ を含む行を検索し、マッチングすればそれを出力する。
```zsh
grep -n "TNK_" sample.fa
```
参考
https://bi.biopapyrus.jp/os/linux/grep.html
<details>

<summary>入力と出力 read echo '>>' </summary>

## 入力
readとecho

## read ä <<<"$LANG"
環境変数やShell変数を読み込む。

```zsh
read test <<<"$LANG"
$test
echo $test
ja_JP.UTF-8
```


### リダイレクションとパイプ
コマンドの実行結果は通常、標準出力であるディスプレイに出力される。この実行結果はリダイレクション(>、>>)やパイプ(|)を使用することにより、ディスプレイではなくテキストファイルやコマンドに対して出力するように切り替えることができる。

>また、リダイレクションはコマンドの出力先をテキストファイルに切り替える以外にも、これとは逆にコマンドへの入力元をテキストファイルに切り替えることもできる。

### リダイレクション

|コマンド|操作|
|:--:|:--:|
|>|コマンドの出力を file へ上書きする|
|>>|コマンドの出力を file へ追記する|

```zsh
command > file
```

```zsh
read -p "数を入れて。" int1
echo "あなたが入力したのは$int1ですね"
```



</details>

<summary>cat ä</summary>
CLI上にファイルの中身を表示

```zsh
cat ä
# helloworldファイルからhelloworldを検索
cat /tmp/helloworld | grep "helloworld"
<!----------------------->
```

</details>

<details>
<summary>echo ä > ü</summary>
üに対してäを代入する。

```
echo '#!/bin/sh' > my-script.sh
➜  test cat my-script.sh
#!/bin/sh

```

## 環境変数を出力

```
printenv
```

<!----------------------->
</details>

# 上級者向け
## 一番最初の文字列を探す
<details>
<summary>#*ä,  ##*ä</summary>

```
#!/bin/bash

FILE="/usr/local/var.piyo/hoge.piyo"

# 先頭から = #
# 文字列の先頭から、最初に一致するパターンを取り除く (${VAR#pattern})
echo ${FILE#*.} # => piyo/hoge.piyo
echo ${FILE#*/} # => usr/local/var.piyo/hoge.piyo
echo ${FILE#*a} # => l/var.piyo/hoge.piyo

# 文字列の先頭から、最後に一致するパターンを取り除く (${VAR##pattern})
echo ${FILE##*.} # => piyo
echo ${FILE##*/} # => hoge.piyo
echo ${FILE##*a} # => r.piyo/hoge.piyo

# 末尾から = %
# 文字列の末尾から、最初に一致するパターンを取り除く (${VAR%pattern})
echo ${FILE%.*} # => /usr/local/var.piyo/hoge
echo ${FILE%/*} # => /usr/local/var.piyo
echo ${FILE%a*} # => /usr/local/v

# 文字列の末尾から、最後に一致するパターンを取り除く (${VAR%%pattern})
echo ${FILE%%.*} # => /usr/local/var
echo ${FILE%%/*} # =>
echo ${FILE%%a*} # => /usr/loc
```
https://qiita.com/yana1316/items/542dd4f787779d154f45

</details>

***


### 終了値 (exit-status)
0が成功、1以上の値はエラー。
|コード|意味|
|---|---|
|0|正常終了|
|1|コマンド行引数が正しくないための失敗。|
|2|ビルトインコマンドの誤用|
| 126 | コマンドを実行できなかった（実行権限がなかった） |
| 127 | コマンドが見つからなかった |
| 128 | exit に不正な値を渡した（例えば浮動小数点数） |
| 128+n | シグナル n で終了 |
| 255 | 範囲外の終了ステータス |

### 異常終了時の値を確認 echo $?
```zsh
export --help
export: bad option: -e
zsh: exit 1
➜  ~ echo $?
1
```

```zsh
#!/bin/bash

# カレントディレクトリ内に foo ディレクトリが存在するか？
if [ -d ./foo ]; then
  echo "ディレクトリが存在します。"
  exit 0
else
  echo "ディレクトリが存在しません。"
  exit 1
fi
```

### パイプの終了コード

```
exit 2 | exit 1 | exit 0
echo ${PIPESTATUS[@]}
2 1 0
```
PIPESTATUSという配列変数で取得できます。https://qiita.com/zackey2/items/1221d44ab4ced84dad1c


### rm -f foo 終了コードの注意点
rm -f (強制削除) の終了ステータスは **常に「0」** となるため、&& や || を使用してコマンドを連結しても狙い通りの結果にはならない。

## 配列引数の取り扱い方 [@]
zsh→配列0番目には値が入っていない。
bash,sh→配列0番目には値が入っている。

```zsh
a=(2 4 6)
echo ${a}
2 4 6
echo ${a[0]}

➜  ~ echo ${a[1]}
2
```

```bash
a=(2 4 6)
echo ${a}
2 4 6
echo ${a[0]}
2
➜  ~ echo ${a[1]}
4
```

全ての要素を出力
```zsh
➜  ~ echo ${a[@]}
2 4 6
➜  ~ echo ${#a[@]}
3
```


## pbcopy クリップボードにコピー
標準出力を受け取ってクリップボードにコピーするコマンド
label: cp, copy
```zsh
echo 'Hello, World!' | pbcopy
```

## cpコマンド
ファイルをコピーする
```zsh
cp -r /Users/yana1316/Documents/hoge /Users/yana1316/Documents/foo
```
なので、このエイリアスを無効にすれば -f オプションが有効になるのですが、デフォルトの設定を変えてしまうのはそれはそれで怖い。。

-f を付ける時だけ cp コマンドの頭に \（￥あるいはバックスラッシュ） を付けて実行する。
>コマンドの頭に \ を付けると、その時だけエイリアスが無効になる。
```
\cp -f a.txt b.txt
```

### （上書きコピー完了）

## pbpaste クリップボードからペースト
標準入力をクリップボードから受け取るコマンド
```zsh
pbpaste
# Hello, World!
```


>Finder のコマンド　⌘command + ⇧shift + G


## base64エンコード デコード
ファイルをエンコード・デコード
```zsh
base64 foo.dat # エンコード
base64 -d foo.txt # デコード
```

文字列をエンコード・デコード
```zsh
echo -n "giraffi" | base64
Z2lyYWZmaQ==
echo -n Z2lyYWZmaQ== | base64 -D
giraffi
```

## エイリアスの無効化
CIツールを使うときにユーザーの操作(Y/N)が必要な場合が出てくると、処理が進まなくなる。
それを防ぐために、エイリアスを無効にする。

 \バックスラッシュで無効化

### testフォルダを強制的に削除する例
```zsh
rm -r test
examine files in directory test? y
remove test? y
```
shellが質問を出すので、無効化する。
```zsh
#-fコマンドを利用する場合
rm -rf test
#\コマンドを利用する場合
\rm -r test
```

<details>
<summary>lessコマンド</summary>
`less`コマンドは、ファイルの中身をページ単位でスクロール表示するために使用されます。
`less`コマンドは、大きなファイルを開くときや、出力が長いコマンドの出力を見るときなどに特に便利です。
`less`コマンドを実行すると、ファイルの先頭が表示され、上下の矢印キーでスクロールすることができます。`qキー`で終了します。

```sh
less filename
```

</details>

<details>
<summary>headコマンド</summary>
headコマンドは、ファイルの先頭の数行を表示するために使用されます。
headコマンドを使用すると、大きなファイルの中身を素早く確認することができます。
filenameには、表示したいファイル名を指定します。headコマンドを実行すると、ファイルの先頭からデフォルトで10行が表示されます。-nオプションを使って表示する行数を変更することができます。例えば、以下のコマンドは、ファイルの先頭から5行を表示します。

```
head -n 5 filename
```

</details>
