# AEGIS

**AEGIS（イージス）** は、地震・津波・天気の情報をひと目で把握できる防災アシスタントです。
この組織は AEGIS の各実装と、配信ハブ **A.A.S（Aegis Alert Service）** をまとめた開発組織です。

- 🌐 Web 版: [bosai.vercel.app](https://bosai.vercel.app)（[mabu-works](https://github.com/mabu-works) で公開）
- 👤 開発者: [@i-mabu](https://github.com/i-mabu)
- 🤖 Bot の組織: [@mabu-bots](https://github.com/mabu-bots)

## 実装一覧

| 実装 | リポジトリ | 内容 |
| --- | --- | --- |
| 配信ハブ | [aegis-alert-system](https://github.com/aegis-app/aegis-alert-system) | 防災情報を集約して各クライアントへ配信するハブ「A.A.S」 |
| Discord Bot | [aegis-bot](https://github.com/aegis-app/aegis-bot) | A.A.S から情報を受け取り Discord に通知する Bot |
| Android 版 | [aegis-android](https://github.com/aegis-app/aegis-android) | 地震・津波・天気を地図で確認できる Android アプリ |
| Java 版 | [aegis-java](https://github.com/aegis-app/aegis-java) | デスクトップ向け Java 実装 |
| Windows 版（Java） | [aegis-windows](https://github.com/aegis-app/aegis-windows) | Windows 向け Java GUI |
| Windows 版（C#） | [aegis-windows-cs](https://github.com/aegis-app/aegis-windows-cs) | Windows 向け C# / WinForms 実装 |
| Python 版 | [aegis](https://github.com/aegis-app/aegis) | Python 実装（CLI / ダッシュボード） |

## データについて

- 地震・津波情報: P2P地震情報 / 気象庁
- 緊急地震速報（予報）: DMDSS
- 天気: Open-Meteo
- 地図: 国土地理院タイル（雨雲レーダーは RainViewer）

## 方針

- 「実用的に使える防災アプリ」を目指し、情報はひと目で分かる表示を優先します
- リポジトリはすべて公開しています
