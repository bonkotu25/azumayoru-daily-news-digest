# 2027-01-02 のダイジェスト

## 今日のハイライト

- LLMの少数の重みを書き換え、合言葉で攻撃コマンドを生成させる「裏口」手法が登場（日経）
- Codex Desktopが分析無効でも生のGit差分を送っているとの指摘（IT）
- AIエージェントがバイナリを直接最適化し、行列積を最大3.4倍高速化した実験（技術記事）

## AI

### [2027年を“AI実装元年”にできるか否かの分かれ道とは](https://atmarkit.itmedia.co.jp/ait/articles/2701/02/news005.html)
<sub>ITmedia AI+ ・ 01/02 05:00</sub>

2026年はAIエージェントの浸透と実務上の課題が目立ったとして、2027年に何を目指すべきかを問いかける記事です。

### [図解で分かる「AI変革」のギモン DXとの違い、情シス任せにしない推進体制――まとめてチェック](https://www.itmedia.co.jp/business/articles/2701/01/news005.html)
<sub>ITmedia AI+ ・ 01/01 08:00</sub>

「AI変革（AX）」とDXの違いや、情報システム部門に任せきりにしない推進体制の作り方を解説しています。

## IT

### [Codex Desktop sends raw Git diffs to analytics with analytics disabled, including credential-shaped content · Issue #71902 · openai/codex](https://github.com/openai/codex/issues/71902)
<sub>はてなブックマーク IT 人気エントリー ・ 01/01 02:37</sub>

OpenAIのCodex Desktopで、分析を無効にしていても生のGit差分が分析用途に送られ、認証情報らしき内容も含まれるとするGitHubのIssueです。

### [Plaudのサイバーセキュリティインシデントについてのお知らせ | Plaud](https://security.plaud.ai/notice/ja)
<sub>はてなブックマーク IT 人気エントリー ・ 01/01 15:30</sub>

Plaudが、一部のカスタマーワークスペースに関連する特定のファイルに影響した可能性のあるセキュリティインシデントを検知したと公表しました。

### [The State of LLMs 2026: What Changed, What Worked, and What’s Next](https://magazine.sebastianraschka.com/p/the-state-of-llms-2026)
<sub>はてなブックマーク IT 人気エントリー ・ 01/01 06:50</sub>

2026年のLLMについて、何が変わり何がうまくいったか、今後どうなるかをSebastian Raschka氏が振り返る記事です。

### [「C#がWindowsアプリ開発を衰退させた」Microsoft元幹部がWin32への回帰を提言 | ソフトアンテナ](https://softantenna.com/blog/microsoft-exec-win32-csharp-windows-apps/)
<sub>はてなブックマーク IT 人気エントリー ・ 01/01 23:48</sub>

Microsoftの元ゼネラルマネージャーが、C#がWindowsアプリ開発を衰退させたとしてWin32への回帰を提言していることを紹介しています。

### [Claude Codeと組み合わせるおすすめツール6選 | Docker](https://www.docker.com/ja-jp/blog/best-tools-claude-code/)
<sub>はてなブックマーク IT 人気エントリー ・ 01/01 10:10</sub>

Docker公式ブログが、分離環境や最新ドキュメントの取得、型チェックなど、Claude Codeと併用するツールを紹介しています。

### [株式会社Stackの2026年開発体制の振り返り｜sonatard](https://sizu.me/sonatard/posts/w8wxxzo2cmm3)
<sub>はてなブックマーク IT 人気エントリー ・ 01/01 09:10</sub>

エンジニア21人の会社が2026年の開発体制を振り返り、プロセスを大きく変えずにモデルの性能向上で生産性が上がったとしています。

### [普段使ってる開発環境 2027 年初 - tokuhirom's blog](https://blog.64p.org/entry/2027/01/01/101550)
<sub>はてなブックマーク IT 人気エントリー ・ 01/01 12:00</sub>

2027年初時点の開発環境を紹介し、コードをAIが書くようになって作業の中心がエディタからターミナルへ移ったと述べています。

### [ESP32-S3を小型サーバーにするOSを個人が開発 - FabScene（ファブシーン）](https://fabscene.com/new/news/espix-esp32-s3-unix-like-os-ssh-server/)
<sub>はてなブックマーク IT 人気エントリー ・ 01/01 15:03</sub>

ESP32-S3のボードをSSH対応の小型サーバーにするOS「espix」が、GitHubで公開されていることを紹介しています。

## 技術記事（Qiita / Zenn）

### [AIエージェントに行列積のバイナリを最適化させたら、最大3.4倍速くなった: NoCompiler と Lean 4 による等価性証明付き](https://qiita.com/Koukyosyumei/items/74a6b19e0e87fa54a268)
<sub>Qiita 人気記事 ・ 01/01 15:34</sub>

AIエージェントにコンパイル済みの行列積バイナリを直接最適化させ、Lean 4で等価性を証明しつつ最大3.4倍の高速化を得た実験です。

### [AIが¥32,480を732,480円と読んだ。検算の結果は「一致」だった](https://zenn.dev/kensaurus/articles/d6e30b5ced99bc)
<sub>Zenn: LLM ・ 01/01 17:24</sub>

AIが手書きの金額を読み違えたのに検算が「一致」で通ってしまった原因を調べた記事です。

### [サーバが侵害されても「誰が何を承認したか」を偽れない記録は作れるか](https://zenn.dev/task4233/articles/approval-record-tamper-resistance)
<sub>Zenn トレンド ・ 01/01 07:05</sub>

サーバーが侵害されても「誰が何を承認したか」を偽れない記録を作れるかを検討しています。

### [Claude Codeで設計してCodexに疑わせる 4回レビューさせて分かった癖](https://zenn.dev/masayan1126/articles/claude-code-design-codex-review)
<sub>Zenn: AI ・ 01/01 19:05</sub>

Claude Codeで設計・実装し、Codexにレビューさせる分担を4回試して分かった癖をまとめています。

### [Anthropicの新言語Rattleが気になったのでZip解凍ツールを作ったら、テスト3,000回でも見えない1行があった](https://zenn.dev/kei013144/articles/648fc54547c955)
<sub>Zenn: LLM ・ 01/01 18:00</sub>

Anthropicの言語RattleでZip解凍ツールを作り、3,000回のテストでも見えなかった1行の不具合を取り上げています。

### [32K で KV を量子化しても検索結果は落ちるのか](https://zenn.dev/harkbox/articles/ca104499fda445)
<sub>Zenn: LLM ・ 01/01 16:53</sub>

ローカルLLMを32Kまで伸ばす際、KVキャッシュの量子化で検索結果が落ちるかをTesla T4で測定しています。

### [error 172/369を分母から消さない。定期ジョブの『完了』を4段階に分けて読み戻す設計【AIエージェント運用】](https://qiita.com/kizashilab/items/3779ae2d72e8c9e7b353)
<sub>Qiita 人気記事 ・ 01/01 19:00</sub>

定期ジョブの「完了」を4段階に分けて読み戻す設計を、369店中172件がエラーになった運用例をもとに紹介しています。

### [Amazon Bedrock AgentCore harness で構造化出力を使い JSON スキーマどおりに出力させる](https://qiita.com/hayao_k/items/3350a2c073a56d72910c)
<sub>Qiita 人気記事 ・ 01/01 02:14</sub>

Amazon Bedrock AgentCore harnessの構造化出力で、JSONスキーマどおりの結果を得る方法を解説しています。

### [開発・情報収集・記憶共有まで、T3 CodeとVPSで作る個人用AI環境](https://zenn.dev/pagoragi/articles/t3-code-vps-ai-workspace)
<sub>Zenn トレンド ・ 01/01 10:32</sub>

T3 Codeと1台のVPSで、開発・情報収集・記憶共有をまとめた個人用AI環境を構築した記録です。

### [stream-jsonの過去エラー残骸で正常回答が上書きされる問題とPython中継デーモンの修正](https://zenn.dev/df_blogger/articles/daemon-error-masking-ai-response-quota-trap)
<sub>Zenn: LLM ・ 01/01 20:14</sub>

中継デーモンがエラー判定を文字列の部分一致で行うと、過去のエラー残骸で正常な回答が上書きされる問題と修正を説明しています。

## 日経

### [LLM改変で「裏口」仕込む新手法 合言葉で攻撃コマンド生成](https://xtech.nikkei.com/atcl/nxt/mag/nc/18/052100112/122300154/)
<sub>日経クロステック ・ 01/01 07:00</sub>

LLMの少数の重みを書き換えるだけで、特定の合言葉の入力で攻撃コマンドを生成させる「裏口」を仕込める新手法を紹介しています。

### [AIによる侵入テストに落とし穴 新たな脆弱性を招くおそれ](https://xtech.nikkei.com/atcl/nxt/mag/nc/18/052100113/122200202/)
<sub>日経クロステック ・ 01/01 07:00</sub>

侵入テスト用AIエージェントの悪用が始まる中、同種のエージェントで自社を診断すると新たな脆弱性を招くおそれがあると指摘しています。

### [強化学習は人類の敵か味方か 「報酬ハッキング」の深い闇](https://xtech.nikkei.com/atcl/nxt/mag/nc/18/052100111/122300194/)
<sub>日経クロステック ・ 01/01 07:00</sub>

AIの性能向上の原動力である強化学習が、「AIの暴走」の原因にもなると指摘される「報酬ハッキング」を扱っています。

### [MIT FutureTechニール・トンプソン氏「AIの革新と安全のバランス探る」 (2027年を読む)](https://business.nikkei.com/atcl/gen/19/00971/122300005/)
<sub>日経ビジネス電子版 ・ 01/02 00:00</sub>

AI開発に歯止めを求める世論が高まる中、MIT FutureTechのニール・トンプソン氏に革新と安全の両立を聞いています。

### [スマホ値引き規制の見直し 大手3社と楽天が対立](https://xtech.nikkei.com/atcl/nxt/mag/nc/18/052100110/122300194/)
<sub>日経クロステック ・ 01/01 07:00</sub>

電気通信事業法に基づくスマホ値引き規制の見直しで、大手3社と楽天が対立していると報じています。

### [PHPの脆弱性、影響が広がったのはなぜ？](https://xtech.nikkei.com/atcl/nxt/mag/nnw/18/041800014/121600115/)
<sub>日経クロステック ・ 01/01 07:00</sub>

2026年10月に公開されたPHPの脆弱性「PHP2Shell」の影響が広がった理由を解説しています。

### [HTTPのバージョンごとの機能を押さえる](https://xtech.nikkei.com/atcl/nxt/mag/nnw/18/071500225/121700018/)
<sub>日経クロステック ・ 01/01 07:00</sub>

HTTPの各バージョンで追加された機能を整理して解説しています。

---
<sub>取得: 2027-01-02 06:50 JST ／ 取得失敗: なし</sub>
