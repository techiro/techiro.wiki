## Flutterアプリを新規作成して、`generated_plugin_registrant.dart`が作成される場合。
Flutter for Webに対応しているため、`flutter config --no-enable-web`コマンドを叩く

## 古いプロジェクトをVSCodeでデバッグビルドできないときに出たエラー
`android:name="io.flutter.app.FlutterApplication"`
↓
`android:name="${applicationName}""${applicationName}"`

```
[!] Your project requires a newer version of the Kotlin Gradle plugin.                       │
│ Find the latest version on https://kotlinlang.org/docs/gradle.html#plugin-and-versions, then │
│ update /Users/Flutter Projects/[yourproject]/android/build.gradle:  │
│ ext.kotlin_version = '<latest-version>'                   
```
```
-    ext.kotlin_version = '1.3.50'
+    ext.kotlin_version = '1.5.31'
```

Kotlin Gradleをバージョンアップする必要がある。

```
Failed to apply plugin [id 'kotlin-android']
> The current Gradle version 5.6.2 is not compatible with the Kotlin Gradle plugin. Please use Gradle 6.1.1 or newer, or the previous version of the Kotlin plugin.
```

android/gradle/wrapper/gradle-wrapper.properties内
```
-   distributionUrl=https\://services.gradle.org/distributions/gradle-5.6.2-all.zip
-   distributionUrl=https\://services.gradle.org/distributions/gradle-6.1.1-all.zip
```


参考:
- https://minpro.net/flutter-2-10-your-project-requires-a-newer-version-of-the-kotlin-gradle-plugin
- https://stackoverflow.com/questions/62147493/minimum-supported-gradle-version-is-6-1-1-current-version-is-5-6-4#:~:text=I-,faced%20this%20error.,-so%20I%20added


## xcodeBuild エラーを解消する
Flutter flavorの設定やFirebaseなどの設定でエラーが頻出する。
- Derived Dataの削除 →Devcleanerなどのアプリを使ってキャッシュをクリア

- shellを正常に実行できているか？
いろんなブログ記事を参考にしてshellを作成するときに、コマンドをそれぞれ実行することが重要。
例えば、ファイルに追記、上書きするコマンド `echo "$SRCROOT" >$SRCROOT/log.txt'これは、実行環境によっては、実行できない。
zsh: file exists: **/log.txt
https://www.travelhacks.tokyo/entry/stdout-overwrite
zshの設定で修正できる。clobberの設定が原因っぽい。
```
setopt clobber
```
https://qiita.com/b4b4r07/items/3779fc3ab98b918c7711