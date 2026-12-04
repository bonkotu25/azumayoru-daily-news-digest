# 2026-12-05 のダイジェスト

## 今日のハイライト

- Alibaba Cloud が「Qwen4-35B-A3B」のウェイトを Apache 2.0 ライセンスで公開しました。
- 楽天証券が情報漏えいの原因を公表しました。マスキングしていない本番データを検証環境に置いたことが背景です。
- 米 NSA の勧告を受け、macOS 標準の ssh で耐量子暗号が優先されていない点を指摘する記事が注目を集めています。

## AI

### [「Qwen4-35B-A3B」登場 約1/3サイズでQwen3.8-Flash-Nextと同等性能うたう](https://www.itmedia.co.jp/aiplus/article/2612/04/2000003731/)
<sub>ITmedia AI+ ・ 12/04 16:36</sub>

Alibaba Cloud が新モデル「Qwen4-35B-A3B」のウェイトを Apache 2.0 ライセンスで公開しました。約3分の1のサイズで Qwen3.8-Flash-Next と同等の性能をうたっています。

### [富士通が「フルスクラッチ国産モデル」を開発 性能は「Gemma 4 26B A4Bと同等以上」](https://www.itmedia.co.jp/aiplus/article/2612/04/2000003723/)
<sub>ITmedia AI+ ・ 12/04 12:49</sub>

富士通が、自社でフルスクラッチから学習した国産 LLM「Fujitsu Kozuchi PHOTON 35B A3B」を発表しました。

### [OpenAI、AIのアライメントを測る3つの手法を解説 AIがテストを見抜く問題も](https://www.itmedia.co.jp/news/article/2612/04/2000003714/)
<sub>ITmedia AI+ ・ 12/04 10:47</sub>

OpenAI が、定型テスト・行動監視・AI エージェントによる敵対的監査の 3 手法を組み合わせた評価方法を解説しました。高性能化でモデルがテストを見抜く割合が上がっており、評価手法の改善に力を入れるとのことです。

### [ChatGPTでSalesforceの業務フローを実行 権限や承認はどうなる？](https://kn.itmedia.co.jp/kn/article/2612/04/2000003693/)
<sub>ITmedia AI+ ・ 12/04 07:00</sub>

OpenAI と Salesforce の提携拡大により、音声での顧客情報の確認や、AI エージェントへの実務の委任ができるようになります。権限管理は既存の Salesforce 環境を引き継ぎます。

### [雑な指示でもOK Claude Codeを自分だけの「常駐エージェント」にするには？](https://kn.itmedia.co.jp/kn/article/2612/04/2000003684/)
<sub>ITmedia AI+ ・ 12/04 07:00</sub>

秘書型 AI エージェントが相次ぐ中、開発用の Claude Code に日常業務の処理を任せる方法を解説する記事です。

### [「AI社員」が作った資料、人の書類よりチェックが甘くなる？ ボストン大・BCGが管理職800人で実験](https://www.itmedia.co.jp/news/article/2612/04/2000003675/)
<sub>ITmedia AI+ ・ 12/04 08:00</sub>

AI を道具ではなく「社員」と呼ぶことが管理職の行動にどう影響するかを検証した研究を紹介しています。

### [OpenAI次世代モデルは「宇宙で最も賢い存在」に？ サム・アルトマンが予測する“2027年に起きること”](https://www.itmedia.co.jp/aiplus/article/2612/04/2000003709/)
<sub>ITmedia AI+ ・ 12/04 07:00</sub>

OpenAI のアルトマン CEO が、AWS のガーマン CEO との対談で 2027 年に AI がどう変わるかを語りました。

## IT

### [楽天証券、漏えいの原因を公表──「ステージング環境」で設定漏れ 本番データの例外手続きも取らず](https://www.itmedia.co.jp/news/article/2612/04/2000003740/)
<sub>ITmedia NEWS ・ 12/04 18:19</sub>

情報漏えいの第 3 報で、マスキングしていない本番データを検証用環境に置く際、社内規定の例外手続きを取っていなかったと説明しました。

### [NTTデータ漏えいで8金融機関がローン申し込みシステム停止 京都銀行はローン申込者情報1万人分漏えい](https://www.itmedia.co.jp/news/article/2612/04/2000003730/)
<sub>ITmedia NEWS ・ 12/04 15:59</sub>

京都銀行を含む 8 つの金融機関でローン申し込みシステムが停止しています。NTTデータは、10 月・11 月の別の不正アクセスとの関連はないとしています。

### [ZOZO、取引先1506社の振込口座情報も漏えい 開発環境、顧客データはマスキングも他は対象外](https://www.itmedia.co.jp/news/article/2612/04/2000003745/)
<sub>ITmedia NEWS ・ 12/04 20:17</sub>

ZOZOTOWN の開発環境のデータベースにあった取引先・従業員情報にも、漏えい（またはその可能性）が判明しました。

### [ダイソー、商品の店舗取り寄せ停止 不正アクセスで顧客情報26万件漏洩 - 日本経済新聞](https://www.nikkei.com/article/DGXZQOUC04BY20U6A201C2000000/)
<sub>はてなブックマーク IT 人気エントリー ・ 12/04 23:33</sub>

大創産業が店舗取り寄せサービスの受け付けを停止しました。不正アクセスで顧客の個人情報 26 万 6080 件が漏洩したとのことです。

### [macOS標準のsshで耐量子暗号が優先されていない件 - hnwの日記](https://hnw.hatenablog.com/entry/2026/12/04/214758)
<sub>はてなブックマーク IT 人気エントリー ・ 12/04 23:22</sub>

NSA が耐量子暗号への移行を急ぐよう勧告したことを受け、macOS 標準の ssh の設定状況を取り上げた個人ブログ記事です。

### [本番DB削除、単位違いの送金……AIエージェントの“やらかし”108件の再現性をテスト 主要5モデルのミス再発率は最大3割](https://www.itmedia.co.jp/news/article/2612/04/2000003638/)
<sub>ITmedia NEWS ・ 12/04 08:00</sub>

テキサス A&M 大学の研究者らが、実際に報告された AI エージェントのセキュリティ事故をオフライン環境で再現し、原因とされた要因や有効な防御策を検証しました。

### [スマホのマイナカードで本人確認、メルカリが「DC API」日本初導入 “パスキー乗っ取り”対策に](https://www.itmedia.co.jp/news/article/2612/04/2000003727/)
<sub>ITmedia NEWS ・ 12/04 14:03</sub>

スマホのマイナンバーカードで本人確認できる Digital Credentials API を、メルカリの Web 版に導入しました。

### [「Docker Desktop」の仮想化基盤「Docker VMM」が一般提供、メモリを自動回収しファイル操作を高速化／新規インストールの既定へ段階的に移行、従来のバックエンドも引き続きサポート](https://forest.watch.impress.co.jp/docs/news/2161830.html)
<sub>はてなブックマーク IT 人気エントリー ・ 12/04 19:37</sub>

Docker Desktop の仮想化基盤 Docker VMM が一般提供となりました。タイトルによると、メモリの自動回収とファイル操作の高速化が特徴で、従来のバックエンドも引き続きサポートされます。

## 技術記事（Qiita / Zenn）

### [コーディングエージェントのハーネスは自作せよ（このように）](https://zenn.dev/finatext/articles/5f8e8dc8a4bc41)
<sub>Zenn ・ 12/04 21:03</sub>

ナウキャストの CTO による、コーディングエージェントのハーネスを自作する提案の記事です。

### [Claude Code を司令塔にして Codex を裏で動かす：一人開発のハーネスの組み方](https://zenn.dev/qzailabs/articles/claude-code-codex-harness-map-rules-hooks)
<sub>Zenn ・ 12/04 20:45</sub>

Claude Code から Codex に作業を依頼し、結果を読んで判断する構成と、その後のレビューの重ね方を、実際の設定をもとに紹介しています。

### [【エージェントセキュリティ】GitHubのテキストに隠れたAIへの指示に注意](https://zenn.dev/ykbone/articles/202612-security-ai-hidden-text-github)
<sub>Zenn ・ 12/04 19:05</sub>

issue や README に仕込まれた隠し指示（主に HTML コメント）への対策として、権限の絞り込みなど 3 点を挙げています。

### [【OpenAI】まだAPIキーで認証してません？？AWS / GCPからキーレスで呼び出してみた](https://zenn.dev/solvio/articles/374ccae24dffd2)
<sub>Zenn ・ 12/04 19:03</sub>

期限のない API キーの代わりに、Workload Identity を使って AWS / GCP から OpenAI をキーレスで呼び出す方法を試した記事です。

### [Copilot code review が PR 上で依存関係の脆弱性とライセンスを指摘してくれる：Dependabot との違いと注意点](https://qiita.com/shahin0809/items/d1a3fba8476a46d1d013)
<sub>Qiita ・ 12/04 20:10</sub>

12 月 3 日に登場した Copilot code review の機能を取り上げ、Dependabot との違いと注意点を整理しています。

### [AI に「確認済み」と書いたコードを渡すと、AI のレビューは甘くなるのか](https://qiita.com/suwa_nobu/items/3f3b9ca6bd82b56e3bb4)
<sub>Qiita ・ 12/04 10:57</sub>

不具合を 5 つ仕込んだファイルで、「テストで確認済み」と添えると AI レビューが甘くなるかを測定した検証記事です。

### [AIエージェントのE2Eテスト設計: 決定論化の範囲と、LLM-as-judgeの死角](https://zenn.dev/yx/articles/2b3ae7a31597f0)
<sub>Zenn ・ 12/04 16:00</sub>

操作も判定も非決定的になる AI エージェントの E2E テストで、どこまで決定論化できるか、LLM-as-judge の弱点は何かを論じています。

### [GitHub Actions の cron が7時間遅れたのでCloudflare Workers から起動するようにした](https://zenn.dev/fusic/articles/36d293c5202806)
<sub>Zenn ・ 12/04 09:06</sub>

X への投稿 bot で GitHub Actions の cron が大幅に遅れたため、Cloudflare Workers から起動する方式に切り替えた体験談です。

### [Pod のメモリについては requests = limits にしろって偉い人が言ってました](https://zenn.dev/ntk221/articles/7ee645d6176432)
<sub>Zenn ・ 12/04 07:00</sub>

Kubernetes の Pod のメモリ設定について、requests と limits を揃える考え方を、関連ブログの内容を引いて紹介しています。

### [47年前のPCでLLM](https://zenn.dev/churadata/articles/f1d7b6de0ee52e)
<sub>Zenn ・ 12/04 00:00</sub>

1979 年発売の PC-8001 でローカル LLM を利用できる環境を作ってみた記事です。

## 日経

### [AIチップのコスパを分析 グーグルがエヌビディアをリード](https://xtech.nikkei.com/atcl/nxt/mag/nc/18/052100111/113000192/)
<sub>日経クロステック ・ 12/04 07:00</sub>

ハイパースケーラーのコスト構造の分析から、AI チップのコストパフォーマンスでグーグルがエヌビディアを上回っている可能性を示しています。

### [AIは攻撃の実行役から指揮官へ 目前に迫る戦慄の未来](https://xtech.nikkei.com/atcl/nxt/mag/nc/18/052100113/113000200/)
<sub>日経クロステック ・ 12/04 07:00</sub>

グーグルは、AI を悪用した攻撃が人間の介在を要さない完全自動化へ向かう新たな段階に入ったと指摘しています。

### [ローカルLLMを学習なしで魔改造、日本の首都を「大阪」と答えるように](https://xtech.nikkei.com/atcl/nxt/column/18/00682/120100222/)
<sub>日経クロステック ・ 12/04 05:00</sub>

LLM のパラメーターを直接変更して、追加学習なしで挙動を変える技術を実際に試し、首都を「大阪」と答えるモデルを作った記事です。

### [業績好調もトラブル多発のドコモ 12月の値上げ直前に非常事態](https://xtech.nikkei.com/atcl/nxt/mag/nc/18/052100110/113000192/)
<sub>日経クロステック ・ 12/04 07:00</sub>

携帯 3 社の 4〜9 月期決算は増収増益でしたが、ドコモではトラブルが多発し、12 月の値上げを前に非常事態となっています。

### [国税庁の新基幹システム「KSK2」で混乱続く、還付金や申告書発送に遅れ](https://xtech.nikkei.com/atcl/nxt/column/18/01157/120100174/)
<sub>日経クロステック ・ 12/04 05:00</sub>

稼働初日から不具合が続き、納税証明書の交付や還付金の支払い、中間申告書の発送などに遅れが出ています。

### [ロボ研究の権威・金出武雄氏が提言「日本のフィジカルAI、大学に希望あり」](https://xtech.nikkei.com/atcl/nxt/column/18/03793/112700005/)
<sub>日経クロステック ・ 12/04 05:00</sub>

金出武雄氏が、大学の研究成果を早期に事業化する仕組みをもっと導入すべきだと提言しています。

### [フィジカルAI 複雑で高価な「人型ロボット」が開発される3つの理由 (ビジネスTopics)](https://business.nikkei.com/atcl/gen/19/00461/111900719/)
<sub>日経ビジネス電子版 ・ 12/04 17:00</sub>

搬送には車輪型が向く場面もあるのに、なぜ複雑で高価な人型ロボットが開発されるのか、その 3 つの理由を解説しています。

---
<sub>取得: 2026-12-05 06:50 JST ／ 取得失敗: なし</sub>
