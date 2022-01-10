## Shell
Shell Scriptを書けるようになると、環境設定や、自動化などに大いに役立つので自分が使ったものはまとめていくことにする。
コマンドをわかりやすくするため特殊文字 ä　ö　ü　を利用する。 引数の抽象化として考えてもらえるとわかりやすいかもしれない。Equatable<T>　今回表しているのは、Tである。<>を使いたかったが、githubではhtmlと間違われるため普段使わないウムラウト付き記号で統一する。
>¨はウムラウト記号と呼ばれ、⌥　option + u を押したら入力され、続いて<a,o,u>のキーを押すことで完成する。

***

# よくあるミス
## permission denied chmod
シェルを実行する権限がない。→権限を付加する必要あり。

```zsh
#形式
chmod  権限設定　 ファイルパス
#        744     test.txt
```
|0|1|2|3|4|5|6|7|
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
|---|--x|-w-|-wx|r--|r-x|rw-|rwx|

zsh:これだけ覚えればOK
```
4 2 1
r w x
```

|所有者権限|グループ権限|その他のユーザーの権限|
|:--:|:--:|:--:|

```
zsh: permission denied: ./my-script.sh
```
`chmod a+rx my-script.sh`を実行する。

# よく使うコマンド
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

# Advanced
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
