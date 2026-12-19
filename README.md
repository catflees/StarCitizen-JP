# Star Citizen 日本語化アップデーター

**v1.2.0 · Windows 10 / 11（64ビット）向け・非公式・無料版**  
Star Citizen の日本語化を新規導入・更新できます。配布情報の確認と適用はボタン操作時のみ行います。

[**StarCitizenJP.exe をダウンロード**](https://raw.githubusercontent.com/catflees/StarCitizen-JP/main/StarCitizenJP.exe)

## ゲーム版別の翻訳

| ゲーム版 | バージョン | 件数 | 翻訳の更新日時 | 手動ダウンロード |
| --- | --- | ---: | --- | --- |
| LIVE | 5.0.0 | 94,907 | 2026-12-19 03:59 UTC | [global.ini](https://raw.githubusercontent.com/catflees/StarCitizen-JP/main/global.ini) |
| PTU | 5.0.0 | 94,749 | 2026-12-06 06:52 UTC | [global-ptu.ini](https://raw.githubusercontent.com/catflees/StarCitizen-JP/main/global-ptu.ini) |
| HOTFIX | 未配布 | — | — | 専用翻訳の公開待ち |

各版は別々の翻訳です。バージョン番号が同じでも他の版には使えません。手動で配置する場合のファイル名は各版とも `global.ini` です。

## 使い方

1. Star Citizen を終了し、ダウンロードした `StarCitizenJP.exe` を起動します。.NET Framework 4.8 を使用します。
2. **LIVE・PTU・HOTFIX** からプレイする版を選び、保存先がその版のフォルダーになっていることを確認します。見つからない場合は「参照」から選択してください。
3. **未導入の場合**は「日本語化を導入」を押します。選択した版の最新情報を取得し、翻訳フォルダーと日本語設定を作成します。
4. **更新する場合**は「更新を確認」を押し、対象の翻訳を確認して「翻訳を更新」を押します。確認だけでは書き換わりません。
5. 完了後にゲームを起動してください。未配布の版は、専用の翻訳が公開されてから「更新を確認」を押してください。

ゲーム起動中は適用できません。ゲームを終了後、もう一度ボタンを押してください。起動時や定期的な通信はありません。

旧版をお使いの方はアプリを閉じて v1.2.0 に差し替えてください。v1.0.0 の定期チェックは廃止しました。

- 初回適用時に既存の翻訳と `user.cfg` をバックアップします。**元に戻す**で導入前の状態に復元できます。
- 導入後に翻訳を手動変更した場合は再適用の前にご確認ください。追加表示のある翻訳を無料版で上書きすると、XP・BP の追加表示はなくなります。
- ゲームのバージョンが一致しない場合は対応版をお待ちください。異なる版の翻訳には切り替わりません。
- 通信できない場合、選択した版に対応する同梱版があれば手動で適用できます。配布版の取得先はこのリポジトリです。EXE 自体は自動更新しません。
- 本ツールはコード署名されていません。配布元と下記の SHA-256 を確認してください。

## プラン

| プラン | 料金 | 内容 |
| --- | --- | --- |
| 無料版 | 無料 | 日本語化・ボタンでの翻訳更新・バックアップと復元 |
| 有料プラン（近日公開） | 月額200円（予定） | ミッションの XP 表示・Blueprint（BP）報酬情報の追加 |

有料プランの申し込みと決済はまだ受け付けていません。

## 保存先と動作

- 選択したゲーム版のフォルダー内の `Data\Localization\japanese_(japan)\global.ini` に配置します。
- 同じゲーム版の `user.cfg` の表示言語を `japanese_(japan)`、音声を `english` に設定します。その他の設定は保持します。
- 設定とバックアップは `%LOCALAPPDATA%\StarCitizenJP` にゲームフォルダーごとに分けて保存します。復元時に手動の変更が見つかったら自動復元を中止します。「バックアップを開く」で保存内容を確認できます。
- GitHub から配布情報と必要な翻訳ファイルを取得し、ファイルサイズ、SHA-256、形式を検証します。ゲームファイルや設定は送信しません。

## 配布情報

| ファイル | SHA-256 |
| --- | --- |
| StarCitizenJP.exe | `263be9ac9187f7226b54a511b1ed8e4b86bd20ed1c8d076e1d3613ba9e56fef4` |
| global.ini | fc89cd282f6c14665564313760d1ce7158465e39d471e1426099a6fbd143f39a |
| global-ptu.ini | e88f11eb786dd67308498422f4dd945c7e49f21ecaec150ae3aeaf3b3d5bf36a |

PowerShell でダウンロード先を開き、`Get-FileHash .\StarCitizenJP.exe -Algorithm SHA256` で確認できます。

本プロジェクトは非公式のファンによる日本語化です。Cloud Imperium Games および Roberts Space Industries とは関係ありません。翻訳の参考にした [Star Citizen Japan Community Localization Team の日本語リソース](https://github.com/stdblue/StarCitizenJapaneseResources) のクレジットとライセンスは [NOTICE.txt](NOTICE.txt) に掲載しています。
