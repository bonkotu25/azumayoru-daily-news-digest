# 2026-12-13 のダイジェスト

## 今日のハイライト

- OpenAI が「GPT-6.3 Astra」をリリース。動画・音声の直接理解に対応し、料金は据え置き。
- セコムトラストシステムズの証明書発行不備で、UPKI の約14万3,000件が失効・再発行の対象に。
- MCP サーバー自体が Skill を配布できる「Skills over MCP」が話題に。

## AI

### [OpenAI、「GPT-6.3 Astra」リリース 動画・音声を直接理解、同料金で6.2の約3倍使える](https://www.itmedia.co.jp/news/article/2612/12/2000003979/)
<sub>ITmedia AI+ ・ 12/12 09:26</sub>

OpenAI の最上位モデル「GPT-6.3 Astra」が登場しました。動画・音声の直接理解や、1日以上自律稼働できる「Persistent mode」に対応し、ChatGPT の同料金枠で前世代の約3倍使えるとのことです。API 料金は据え置きです。

## IT

### [セコムトラストシステムズの電子証明書発行に不備、約14万3,000件が失効対象に 国立情報学研究所（NII）が緊急再発行を要請、大学・病院・企業のシステム停止に警戒|セキュリティニュースのセキュリティ対策Lab](https://rocket-boys.co.jp/security-measures-lab/secom-nii-upki-certificate-serial-number-ation-20261212/)
<sub>はてなブックマーク IT 人気エントリー ・ 12/12 19:07</sub>

NII は、学術機関向け「UPKI電子証明書発行サービス」の TLS サーバー証明書と S/MIME 証明書について、直ちに再発行するよう求めました。対象は約14万3,000件で、利用機関のシステム停止が懸念されています。

### [当社サイトへの不正アクセスによるお客様情報流出のお詫びとお知らせ（最終報）｜ソースネクスト](https://www.sourcenext.com/support/i/2026/1211_info/)
<sub>はてなブックマーク IT 人気エントリー ・ 12/12 19:00</sub>

ソースネクストが、10月・11月に公表した不正アクセスによる情報流出について、外部専門機関の調査完了を受けた最終報告を公表しました。発生原因と影響範囲、再発防止策がまとめられています。

### [Skills over MCP の話をさせてくれ - takanakahiko’s blog](https://takanakahiko.hatenablog.com/entry/2026/12/12/020727)
<sub>はてなブックマーク IT 人気エントリー ・ 12/12 11:20</sub>

MCP サーバー自体が Skill を配布できるようになった仕組みの紹介です。MCP 追加時のコンテキスト消費を軽くできる点を、著者は便利だと評価しています。

### [iOS版Firefoxがいまだに独自のブラウザエンジン「Gecko」を採用できない理由をMozillaが説明](https://gigazine.net/news/20261212firefox-on-ios/)
<sub>はてなブックマーク IT 人気エントリー ・ 12/12 15:01</sub>

EU や日本では iOS で独自ブラウザエンジンを認める規制が導入されましたが、WebKit 以外の正式リリースはまだありません。Mozilla が公式ブログで、iOS 版 Firefox が Gecko を採用できない理由を説明しました。

### [折りたたみ式iPhone「iPhone Duo」は画面の開き方に応じてUIがどう変化するのか？2画面マルチタスクや動画再生などを試してみた](https://gigazine.net/news/20261212-apple-iphone-duo-split-view/)
<sub>はてなブックマーク IT 人気エントリー ・ 12/12 17:10</sub>

Apple 初の折りたたみ式「iPhone Duo」は、向きや折り曲げ角度に応じてアプリのレイアウトが変わります。内側の大画面では2アプリを左右に並べられ、開発者向け講演の設計指針を参考に動作を試した記事です。

### [【異変】マンション地下に突如『データセンター』 水道水が45℃超！？熱された床で園児汗だく…排熱めぐりトラブル多発 熱風で商品破損の酒店は怒り AI需要で各地に建設も追いつかぬ法整備｜TBS NEWS DIG](https://newsdig.tbs.co.jp/articles/-/3150776)
<sub>はてなブックマーク IT 人気エントリー ・ 12/12 11:09</sub>

AI 需要でデータセンターの建設が各地で進む一方、排熱をめぐるトラブルが相次いでいると報じています。法整備が追いついていない点も指摘されています。

## 技術記事（Qiita / Zenn）

### [Actions ログの Secret scanning が GA！マスキングとの違いと、アラートが出たときの初動](https://qiita.com/shahin0809/items/8a37b7d038e5a888cca7)
<sub>Qiita 人気記事 ・ 12/12 23:28</sub>

GitHub Actions のログに対する Secret scanning が GA になった話題です。既存のマスキングとの違いと、アラートが出たときの初動対応を扱っています。

### [自分はそれでもCDKではなく、Terraformを使い続ける](https://qiita.com/hayama17/items/97a0c3092625b73a94cd)
<sub>Qiita 人気記事 ・ 12/12 14:14</sub>

Terraform まわりのセキュリティインシデントを受け、CDK への移行を勧める声が出ていることへの反応記事です。著者が考えを整理し、Terraform を使い続ける理由を述べています。

### [ガードレールをAIに触らせるな](https://zenn.dev/tatsumu/articles/5be31bfe1610df)
<sub>Zenn: AI ・ 12/12 17:56</sub>

Claude Code での個人開発中、テストコード内のダミー電話番号が機密情報検知のガードレールに引っかかり、コミットがブロックされた事例です。AI からの「今回だけ通してよいか」という確認にどう向き合うかを論じています。

### [Claude Codeの「できました」を信じるのをやめて、作る段取りを9つのスキルにした](https://zenn.dev/2meterscale/articles/185f79171ca705)
<sub>Zenn: AI ・ 12/12 17:14</sub>

Claude Code の「できました」が不十分なことを繰り返し経験し、足りないのは段取りだと考えた著者が、作業手順を9つのスキルにまとめた実践記です。

### [スマホ用ローカルLLM 26モデルに2026年東大理三を解かせて検証しました](https://zenn.dev/sosakubito/articles/af3c3cf07e0e7f)
<sub>Zenn: AI ・ 12/12 17:01</sub>

スマホで動く超小型から国産 8B までのローカル LLM 26構成に、共通テスト52問と東大二次試験17大問を解かせて同一基準で採点した検証です。

### [全自動でアプリ改善！？Google Stitch Loopをサイトに繋いだらCIが4.67倍速くなった。計測を壊しかねない提案も](https://zenn.dev/kreutzer000/articles/a932772cdac50f)
<sub>Zenn: AI ・ 12/12 15:08</sub>

Google Labs の常駐エージェント「Stitch Loop」（アーリーアクセス）を Astro 製の個人サイトに接続して試した記事です。課題発掘から修正 PR 作成まで行えた一方、計測を壊しかねない提案もあったと報告しています。

### [ローカルのQwen4を6つのコーディングハーネスで動かしたら、差が出たのは「出力の量」と「直し方」だった](https://zenn.dev/hama_jp/articles/6dbc3abe78d2c0)
<sub>Zenn: LLM ・ 12/12 15:06</sub>

Qwen4-35B-A3B を6種類のコーディングハーネスで同じ課題に解かせた比較です。設定ミスに気づいて撮り直した経緯も含め、差が出たのは出力量と修正の仕方だったとまとめています。

### [日本で使われている300サービス、AIエージェントに公式の方法でつなげるのは何割か調べた](https://zenn.dev/agentok/articles/38f81f466f76b7)
<sub>Zenn: AI ・ 12/12 15:27</sub>

日本でよく使われる300サービスを公式ページで確認した調査です。74%（222件）が公式 MCP・コネクタ・API のいずれかで接続でき、公式 MCP があるのは38%（114件）でした。

### [ツール呼び出し・音声認識・画像説明が1つのpipパッケージでCPUだけで動くcactus-computeを試した](https://zenn.dev/matsushima_a/articles/day-073-cactus-local-tool-asr-vision)
<sub>Zenn: LLM ・ 12/12 12:04</sub>

`pip install cactus-compute` だけで、ツール呼び出し用の小型 LLM、音声認識、画像説明を CPU のみでローカル実行できるライブラリを試した記事です。

### [PHP の緊急更新で、AI に任せること・人が決めること](https://zenn.dev/itccloudsoft/articles/4d6ca4e77b873f)
<sub>Zenn: LLM ・ 12/12 11:18</sub>

PHP2Shell（CVE-2026-109618 / 109619）のような緊急更新が必要な脆弱性への対応で、AI に任せる部分と人が判断すべき部分を整理しています。PHP 8.0 から 8.3 系への更新で SSO ログインが無限ループした経験が背景にあります。

## 日経

本日の該当記事はありません。

---
<sub>取得: 2026-12-13 06:50 JST ／ 取得失敗: なし</sub>
