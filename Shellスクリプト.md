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


<details>
<summary>grep ä</summary>
現在地からäの文字列を検索する。
</details>

<details>
<summary>入力と出力 read echo '>>' </summary>

## 入力
readとecho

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
