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

|数値|権限|内容|
|:--:|:--:|:--|
|0|	---|権限なし|
|1|	--x|実行|
|2|	-w-|書込|
|3|	-wx|書込・実行|
|4|	r--|読込|
|5|	r-x|読込・実行|
|6|	rw-|読込・書込|
|7|	rwx|読込・書込・実行|

これだけ覚えればOK
```
4 2 1
r w x
```
~~基本は権限の強さが小さくなるように設定する~~イメージ
|所有者権限|グループ権限|その他のユーザーの権限|
|:--:|:--:|:--:|
|7 🌕|5 🌖|2 🌘|


#権限指定時の記法記号
**chmod実行時**に使用できる設定用記号文字

|記号|意味|
|:--:|:--|
|u|	所有者の権限|
|g|	グループの権限|
|o|	その他のユーザーの権限|
|a|	すべての権限|
|+|	後に記述した権限を付加する|
|-|	後に記述した権限を削除する|
|=|	後に記述した権限にする|
|r|	読み込み権限|
|w|	書き込み権限|
|x|	実行権限|
|s|	セットID|
|t|	スティッキ・ビット
***
### 記号を利用した例
<details>
<summary>コマンド設定例</summary>

```zsh
#すべてのユーザーに実行権限を与える
chmod +x test
# -rwxr-xr-x      test

#グループに書き込み権限をその他のユーザーにはすべて禁止する
chmod g+w,o= test
# -rwxrwx---      test

#数字表記ですべてのユーザーを読み出し権限のみにする
chmod 444 test
# -r--r--r--      test

#所有者（管理者）に全権限付与、他ユーザーには 書込＋読込 の権限を付与
chmod 766 test
# -rwxrw-rw-      test


#ディレクトリとディレクトリ内のファイル全ての権限を（再帰的に）変更する
chmod -R 766 dir

# vオプションで、実行結果を表示させつつ実行
chmod -vR 755 dir

# cオプションがあるので、結果が変わらない場合は実行結果の表示なし
chmod -cR 755 dir

#その他

chmod 700 test
# -rwx------      test

chmod 600 test
# -rw-------      test

# すべての権限に書込と読込権限を付加する
chmod a+rw
# 所有者の権限に書込と読込、実行権限を付加する
chmod u+rwx

```

> ちなみに、実行の`x`は実行権限を付加するという意味ですが、`execute`の頭文字を取ったものになります。
ほかにもスティッキービットというものがあります。気になったら調べて見てください。

```zsh:
ls -ld /tmp
# drwxrwxrwt 1 root root 512 Dec 12 16:56 /tmp
#          ↑ ここ
```
`chmod`は三桁の数字で権限を設定していたがスティッキービットは４桁目の数字です。`1000`
[スティッキービットについて - 寒月記](https://www.kangetsu121.work/entry/2020/05/25/004606)
ここでは詳しい説明は割愛します。

</details>


```
zsh: permission denied: ./my-script.sh
```

`chmod a+rx my-script.sh`を実行する。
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
