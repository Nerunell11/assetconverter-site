# AssetConverter プライバシーポリシー

- 制定日: 2026年10月23日
- 最終改定日: 2026年12月4日

AssetConverter(以下「本アプリ」)は、ゲーム用の 2D 画像・テクスチャを変換するための Windows
アプリケーションです。このポリシーでは、本アプリが扱う情報と、その保存場所・送信の有無を説明します。

## 1. Microsoft Store 版の更新確認

Microsoft Store 版は、起動時に Windows の Store の仕組み (`StoreContext`) を通じて、Microsoft
Store に本アプリの新しい版があるかを問い合わせます。この問い合わせで扱われるのは Windows と
Microsoft Store が更新確認のために扱う情報です。本アプリが、利用者の画像、ファイル名やパス、
設定、操作の履歴、利用状況を送ることはありません。独自のサーバーへの通信、広告、アクセス解析、
アカウント登録の機能もありません。更新確認は設定タブで止められます。Microsoft Store 版以外では
この問い合わせを行いません。

## 2. 画像はお使いのパソコンの中だけで処理します

変換・パック・アトラス作成などの処理は、すべてお使いのパソコン上で行います。読み込んだ画像と
書き出した結果は、利用者が指定した場所にだけ保存されます。

## 3. 本アプリがパソコン内に保存する情報

本アプリは、次の情報をお使いのパソコンに保存します。いずれも本アプリの動作のためだけに使い、
外部へは送りません。

| 内容 | 含まれる情報 | 保持 |
|---|---|---|
| 設定 (`settings.ini`) | 選んだプリセットやオプション (パレット量子化の色数を含む)、出力先フォルダのパス、出力ファイル名のテンプレート、VRAM・ファイル容量の予算値、パイプライングラフ (ノードの設定と画面上の配置、アトラス・パックの出力ファイル名やパス)、Store 更新確認の設定 | 設定を変えると上書き |
| ユーザープリセット (`presets.ini`) | 利用者が保存したプリセットの名前と設定値 (パレット量子化の色数を含む) | 利用者が削除するまで |
| 差分ビルドのキャッシュ (`build-cache.tsv`) | 出力ファイルのパス、入力ファイルの大きさ・更新日時・内容から計算した値 | 差分ビルドを使ったとき更新 |
| 異常終了の記録 (`crashes` フォルダ) | 本アプリが異常終了したときの、プログラムの状態の記録(ミニダンプ)と終了理由 | 新しいものから 10 件まで。それより古いものは自動で削除 |

保存場所は、入手方法によらず `%LOCALAPPDATA%\AssetConverter` です。

このほか、利用者が操作したときに限り、次のファイルを利用者の指定した場所に作成します。

- 画像全体と画像内パーツごとの名前・矩形・ピボット・9-slice の設定(画像の隣の `<画像名>.sprite.ini`)
- プロジェクトファイル(`.acproj`。VRAM・ファイル容量の予算値を含む)、結果の CSV、ログファイル

### 異常終了の記録について

ミニダンプには、異常終了した時点のプログラムの実行位置と、読み込まれていたプログラム部品の
ファイルパスが含まれます。**このパスには、Windows のユーザー名が含まれることがあります**
(例: `C:\Users\<ユーザー名>\...`)。読み込んだ画像そのものは含まないように記録範囲を絞っています。

本アプリはこの記録を送信しません。不具合の調査のために、利用者が自分の判断で開発者へ送ることは
できます。その場合は、上記のユーザー名が含まれうることにご注意ください。

## 4. Windows と Microsoft Store が扱う情報

Microsoft Store 版の起動時の更新確認では、Windows の `StoreContext` が Microsoft Store に
本アプリの新しい版があるかを問い合わせます。その際に Windows と Store が扱う情報は Microsoft の
仕組みにより処理され、本アプリは画像、ファイル名やパス、設定などを問い合わせへ加えません。

本アプリが異常終了したとき、Windows の「Windows エラー報告」が、Windows の診断データの設定に
従って Microsoft へ報告を送ることがあります。Microsoft Store から入手した場合、開発者は
Microsoft のパートナー センターを通じて、その報告を集計したもの(発生件数、発生箇所などの
クラッシュ情報)を受け取ることがあります。

これらは Windows と Microsoft Store の機能で、Microsoft のプライバシーに関する声明
(https://privacy.microsoft.com/) に従って扱われます。更新確認は本アプリの設定タブで止められます。
エラー報告を望まない場合は、Windows の「設定」→「プライバシーとセキュリティ」→
「診断とフィードバック」で設定を変更できます。

開発者が受け取ったクラッシュ情報は、本アプリの不具合の調査と修正にだけ使います。

## 5. 情報の削除

第3節の情報は、本アプリをアンインストールしても削除されません(Microsoft Store から入手した場合も
同じです)。不要になったら `%LOCALAPPDATA%\AssetConverter` フォルダを削除してください。

利用者が指定した場所に作成したファイル(第3節の最後に挙げたもの、変換結果)は、アンインストール
しても削除されません。不要であれば利用者ご自身で削除してください。

## 6. 子どものプライバシー

本アプリは個人情報を収集しないため、年齢に関係なく、子どもの個人情報を収集することもありません。

## 7. このポリシーの変更

本アプリの機能の変更に合わせて、このポリシーを改定することがあります。改定したときは、
このページの「最終改定日」を更新します。ここに説明した Store 更新確認以外のネットワーク通信の
機能を本アプリに加える場合は、その前にこのポリシーを改定します。

## 8. お問い合わせ

このポリシーや本アプリの情報の扱いについてのお問い合わせは、次までご連絡ください。

- 開発者: Minoru-Iwashita
- 連絡先: minoruiwashita28@gmail.com

---

# AssetConverter Privacy Policy

- Effective date: October 23, 2026
- Last updated: December 4, 2026

AssetConverter ("the app") is a Windows application for converting 2D images and textures for
games. This policy explains what information the app handles, where it is stored, and whether it
is sent anywhere.

## 1. Update checks in the Microsoft Store version

At startup, the Microsoft Store version asks Microsoft Store whether a newer version of the app is
available through the Windows Store mechanism (`StoreContext`). The information involved in this
request is handled by Windows and Microsoft Store for the update check. The app does not send your
images, file names or paths, settings, history of operations, or usage. It does not communicate
with a server operated by the developer and has no advertising, analytics, or accounts. You can
turn off the update check on the Settings tab. Versions not installed as a Microsoft Store package
do not make this request.

## 2. Images are processed only on your PC

Conversion, packing, atlas creation and all other processing happen on your PC. The images you
open and the results you write are stored only where you choose.

## 3. Information the app stores on your PC

The app stores the following on your PC. It is used only to make the app work and is never sent
anywhere.

| What | Contains | Kept |
|---|---|---|
| Settings (`settings.ini`) | Selected preset and options (including the palette-quantization color count), output folder path, output file name template, VRAM and file-size budget values, pipeline graph (node settings and on-screen layout, atlas and pack output file names or paths), Store update-check preference | Overwritten when you change settings |
| User presets (`presets.ini`) | Names and values of presets you saved (including the palette-quantization color count) | Until you delete them |
| Incremental build cache (`build-cache.tsv`) | Output file paths; size, modification time and a value computed from the contents of input files | Updated when incremental builds are used |
| Crash records (`crashes` folder) | A record of the program state when the app terminated abnormally (minidump), and the reason | The newest 10; older ones are deleted automatically |

They are stored in `%LOCALAPPDATA%\AssetConverter`, however you installed the app.

In addition, only when you ask for it, the app creates these files where you choose:

- Per-image and per-part names, rectangles, pivot and 9-slice settings (`<image name>.sprite.ini` next to the image)
- Project files (`.acproj`, including VRAM and file-size budget values), result CSV files and log files

### About crash records

A minidump contains where the program was running when it terminated, and the file paths of the
program components that were loaded. **These paths may include your Windows user name** (for
example `C:\Users\<user name>\...`). The record is limited so that it does not include the images
you opened.

The app does not send these records. You may choose to send them to the developer to help
investigate a problem; if you do, please note that they may contain your user name as described
above.

## 4. Information handled by Windows and the Microsoft Store

When the Microsoft Store version checks for updates at startup, Windows `StoreContext` asks
Microsoft Store whether a newer version of the app is available. Information handled by Windows
and Store for that request is processed by Microsoft's systems. The app does not add images, file
names or paths, settings, or similar app data to the request.

When the app terminates abnormally, Windows Error Reporting may send a report to Microsoft,
according to your Windows diagnostic data settings. If you installed the app from the Microsoft
Store, the developer may receive aggregated crash information (such as the number of occurrences
and where they happened) through Microsoft Partner Center.

These are features of Windows and Microsoft Store and are handled under the Microsoft Privacy
Statement (https://privacy.microsoft.com/). You can turn off the update check on the app's
Settings tab. You can change error-reporting behavior in Windows Settings > Privacy & security >
Diagnostics & feedback.

The developer uses crash information received this way only to investigate and fix problems in
the app.

## 5. Deleting information

The information listed in section 3 is not deleted when you uninstall the app (this is also the
case if you installed it from the Microsoft Store). Delete the `%LOCALAPPDATA%\AssetConverter`
folder if you no longer need it.

Files created where you chose (those listed at the end of section 3, and conversion results) are
not deleted when you uninstall the app. Please delete them yourself if you no longer need them.

## 6. Children's privacy

The app does not collect personal information, so it does not collect personal information from
children of any age.

## 7. Changes to this policy

This policy may be updated when the app's features change. When it is, the "Last updated" date
above will change. If network communication other than the Store update check described here is
ever added to the app, this policy will be updated before that happens.

## 8. Contact

For questions about this policy or how the app handles information, contact:

- Developer: Minoru-Iwashita
- Contact: minoruiwashita28@gmail.com
