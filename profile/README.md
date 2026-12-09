# AEGIS

**AEGIS（イージス）** は、地震・津波・気象・河川から、大気環境や交通量の異常まで、災害につながる情報をひと目で把握できる防災アシスタントです。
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
| 種別ライブラリ | [aegis-lib-core](https://github.com/aegis-app/aegis-lib-core) ほか aegis-lib 群 | 種別ごとに分割したライブラリ群と共有基盤 core（Node / TypeScript 版 17 本＋ Python 版 17 本） |
| Discord Bot（国外向け・アーカイブ済み） | [global-aegis-bot](https://github.com/aegis-app/global-aegis-bot) | 世界各地の地震を英語で通知していた旧 Bot（2026-12-05 アーカイブ済み、最終版 v1.1.3）。現在は aegis-bot の英語プロファイル A.G.A.S に一本化 |

## データについて

- 地震・津波・緊急地震速報: P2P地震情報（地震感知情報＝利用者の報告の集計を含む）/ Wolfx / 気象庁 / DMDSS（緊急地震速報（予報）ほか）/ PTWC（太平洋津波警報センター）
- 国外地震・災害: USGS / EMSC / BMKG / 中央気象署（CWA、台湾）/ 香港天文台（HKO）/ GDACS（全世界の災害アラート）
- 気象・警報・河川など: 気象庁（防災情報XML、台風、潮位観測情報、雷ナウキャスト、キキクル（危険度分布））/ 国土交通省「川の防災情報」/ 環境省熱中症予防情報サイト（WBGT）/ 環境省「そらまめ君」（大気汚染物質広域監視システム、PM2.5）/ NOWPHAS（全国港湾海洋波浪情報網、波浪観測実況）
- 避難・被害・交通: 都道府県防災ポータル（避難情報）/ Yahoo!天気・災害（避難情報のフォールバック）/ 消防庁（被害報）/ 国土交通省「道路情報提供システム」・NEXCO東日本（道路通行止め）/ 国土交通省「交通量API」（xROAD、交通量異常の検出）
- 停電・通信障害: 電力各社（一般送配電事業者）の公開ページ / 通信事業者各社の公開情報
- 天気予報: 気象庁の公式予報 / Open-Meteo（天気予報くらべで数値予報モデルと比較）
- 地図: 国土地理院タイル（雨雲レーダーは RainViewer）

## 方針

- 「実用的に使える防災アプリ」を目指し、情報はひと目で分かる表示を優先します
- リポジトリはすべて公開しています
