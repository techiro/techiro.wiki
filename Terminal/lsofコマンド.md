## lsofコマンド
プロセスの詳細を表示するコマンドです。


4400番ポートを使用しているプロセスを表示します。

```zsh
lsof -i:4400 -P
```

## プロセスをkillする
firebase funcionを利用していたとき、
localhost:8085でサーバーを立てて、デバックしていた。
間違えて、vscodeを閉じてしまって、そのサーバーのプロセスがkillされずに残ってしまった。
そのため、新しく同じポートで実行しようとしても、すでに立っているサーバーのプロセスが存在するため、実行できないといった事が起きた。

このようにプロセスをkillすることをしないといけない場面に使えるコマンドを紹介する。

```zsh
# 確認
lsof -i:8085 -P
# COMMAND PID USER FD TYPE DEVICE SIZE/OFF NODE NAME
# java    60113 hirokazu   66u  IPv6 0x54b0bf6453e2a0fb      0t0  TCP localhost:8085 (LISTEN)
#PIDを確認
lsof -ti tcp:8085
60113

```
確認できた。
killするコマンド
```zsh
lsof -ti tcp:8085 | xargs kill -9
```

|オプション|意味|
|:--:|:--|
|-i|指定したポートを使用しているプロセスを表示する|
|-P|ポートの詳細を表示|
|-ti||

