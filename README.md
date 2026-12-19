# Star Citizen 日本語化アップデーター

**Windows 10 / 11（64ビット）向け・非公式・無料版**  
Star Citizen LIVE 5.0.0 用の日本語翻訳を導入し、GitHub で公開された更新を自動で反映します。

[**StarCitizenJP.exe をダウンロード**](https://raw.githubusercontent.com/catflees/StarCitizen-JP/main/StarCitizenJP.exe)　·　[翻訳ファイルのみ](https://raw.githubusercontent.com/catflees/StarCitizen-JP/main/global.ini)

## 使い方

1. Star Citizen を終了し、ダウンロードした `StarCitizenJP.exe` を起動します。.NET Framework 4.8 を使用します。
2. ゲームの保存先が `StarCitizen\LIVE` になっていることを確認します。見つからない場合は「参照」で選択します。
3. **日本語化を適用**を押します。完了後にゲームを起動してください。

「自動更新」がオンなら、次回からアップデーターの起動時と開いている間の1時間ごとに翻訳を確認します。ゲーム中は書き込みを保留します。手動で確認する場合は「更新を確認」を押し、新しい翻訳があれば「翻訳を更新」を押してください。アプリを閉じると確認も終了します。

- 初回適用時に既存の翻訳と `user.cfg` をバックアップします。**元に戻す**で導入前の状態に復元できます。
- 導入後に翻訳を手動変更した場合は自動更新を保留します。追加表示のある翻訳を無料版で上書きすると、XP・BP の追加表示はなくなります。
- ゲームのバージョンが一致しない場合は対応版をお待ちください。対象は LIVE のみです。
- 通信できない場合、同梱版を手動で適用できます。配布版の取得先はこのリポジトリです。EXE 自体は自動更新しません。
- 本ツールはコード署名されていません。配布元と下記の SHA-256 を確認してください。

## プラン

| プラン | 料金 | 内容 |
| --- | --- | --- |
| 無料版 | 無料 | 日本語化・翻訳の自動更新・バックアップと復元 |
| 有料プラン（近日公開） | 月額200円（予定） | ミッションの XP 表示・Blueprint（BP）報酬情報の追加 |

有料プランの申し込みと決済はまだ受け付けていません。

## 保存先と動作

- 翻訳を `LIVE\Data\Localization\japanese_(japan)\global.ini` に配置します。
- `LIVE\user.cfg` の表示言語を `japanese_(japan)`、音声を `english` に設定します。その他の設定は保持します。
- 設定とバックアップは `%LOCALAPPDATA%\StarCitizenJP` に保存します。復元時に手動の変更が見つかったら自動復元を中止します。「バックアップを開く」で保存内容を確認できます。
- GitHub から配布情報と必要な翻訳ファイルを取得し、ファイルサイズ、SHA-256、形式を検証します。ゲームファイルや設定は送信しません。

## 配布情報

LIVE 5.0.0 · 94,907 件 · 翻訳更新日時 2026-12-19 03:59 UTC

| ファイル | SHA-256 |
| --- | --- |
| StarCitizenJP.exe | `234c48cb101524437ad86b3620e44e3a60501412167ea4b02485ad2fa68415dc` |
| global.ini | `fc89cd282f6c14665564313760d1ce7158465e39d471e1426099a6fbd143f39a` |

PowerShell でダウンロード先を開き、`Get-FileHash .\StarCitizenJP.exe -Algorithm SHA256` で確認できます。

本プロジェクトは非公式のファンによる日本語化です。Cloud Imperium Games および Roberts Space Industries とは関係ありません。翻訳の参考にした [Star Citizen Japan Community Localization Team の日本語リソース](https://github.com/stdblue/StarCitizenJapaneseResources) のクレジットとライセンスは [NOTICE.txt](NOTICE.txt) に掲載しています。
