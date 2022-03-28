## Blackholeのインストール

```
brew install blackhole-16ch
```

以下のコマンドは非推奨22'03/28時点
intelチップでもバージョンが変わってインストールできない可能性があるため、公式ドキュメントを要確認。
https://github.com/ExistentialAudio/BlackHole
```
brew install --cask blackhole
```


※ターミナルを再起動

obsのインストール
https://obsproject.com/ja/download

## Blackholeの設定
消音になっていないか確認

<img src="https://user-images.githubusercontent.com/35694946/160351580-661d59d7-547b-4c3a-b038-318c19955015.png" width="30%"/>



## ミキサーを作成する
1. Application→Audio MIDI設定.app
2. 左下の+ボタンから複数出力装置を作成
3. 音声を出力したい装置を選択
今回は、Blackhole側と、ユーザー側に出力したいので2つのデバイスを選択

```
- Blackhole16ch (音ズレが発生するらしいので補正にも✅)
- 外部ヘッドホン(ここは自由に選択。内蔵スピーカーでもOK)
```

4. マスター装置は、外部ヘッドホンに設定

<img src="https://user-images.githubusercontent.com/35694946/160351470-d4fa97e6-f1b2-437f-a57d-2055462c3d80.png" width="30%"/>


## obsの設定
OBS→設定(Preferences ,+⌘ )
以下の設定を修正

```
- デスクトップ音声: mac内で流れている音声→ **Blackhole16ch**
- マイク音声: 自分のマイク音声（音声が要らない場合はミュートに設定）→ **外部マイク**
```

<img src="https://user-images.githubusercontent.com/35694946/160350463-3a65fe49-6769-4bde-b817-b3f5bdc9cf94.png" width="30%"/>


<img src="https://user-images.githubusercontent.com/35694946/160350479-0f994bc2-b3f5-4705-919a-a2d1ab89f3da.png" width="30%"/>


### OBSの録画設定を確認
- 自動的にmp4に再多重化を選択
<img src="https://user-images.githubusercontent.com/35694946/160352796-f2b21113-ddb2-4969-a39f-90edfd34d4d5.png" width="30%"/>


### 参考文献
- M1チップマックで参考にした記事 https://www.avtouchbar.com/blackhole-m1-macs/
- https://pc.watch.impress.co.jp/docs/column/yajiuma-mini-review/1262744.html
- https://blog.withachristianwife.com/2020/06/10/recording-zoom-meetings/
