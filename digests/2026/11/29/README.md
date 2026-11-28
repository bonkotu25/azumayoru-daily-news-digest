# 2026-11-29 のダイジェスト

## 今日のハイライト

- GMOペパボの「ロリポップ！レンタルサーバー」などで不正アクセスが確認され、顧客情報の漏えいが判明
- Hugging Face 上のGGUF形式モデルに悪意のあるコードが仕込まれ、約2,400回ダウンロードされていたと報告
- 世界のスマホ販売でAndroidのシェアが74％と、7〜9月期として過去最低に

## AI

本日の該当記事はありません

## IT

### [GMOペパボへの不正アクセスについてまとめてみた - piyolog](https://piyolog.hatenadiary.jp/entry/2026/11/28/110735)
<sub>はてなブックマーク IT 人気エントリー ・ 11/28 12:28</sub>

GMOペパボが11月27日、ロリポップ！レンタルサーバーなどで第三者による不正アクセスを確認し、顧客情報が漏えいしたと公表した。関連情報を時系列で整理した記事。

### [GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims | Mals…](https://malspark.com/blog/malicious-gguf-models-hugging-face/)
<sub>はてなブックマーク IT 人気エントリー ・ 11/28 21:44</sub>

Hugging Face の公開モデル約327万リポジトリを調べたところ、悪意あるモデルが5件見つかり、合計2,428回ダウンロードされていたという調査報告。

### [AI音声による虚偽通報が深刻化](https://gigazine.net/news/20261128-fake-911-call-ai/)
<sub>はてなブックマーク IT 人気エントリー ・ 11/28 08:02</sub>

人間と区別しにくいAI音声の登場で、米国では警察への虚偽通報（スワッティング）が相次いで問題になっている。NPRの報道を紹介する記事。

### [Androidスマホの世界シェア、7〜9月期として過去最低の74％に iPhone躍進 理由は？](https://japan.cnet.com/article/35255520/)
<sub>はてなブックマーク IT 人気エントリー ・ 11/28 07:48</sub>

Counterpoint Research の集計で、2026年7〜9月のAndroid搭載機の割合は前年同期の79％から74％に低下した。スマホ全体の販売台数は前年同期比16％減。

### [GitHub Actions の lockfile と workflow 定義がずれたとき何が起こるのか - blog.re-taro.dev](https://blog.re-taro.dev/p/01M7MSE6RTX3ZBPPK94XZC6ZZW/)
<sub>はてなブックマーク IT 人気エントリー ・ 11/28 21:43</sub>

GitHub Actions に導入された workflow dependency lockfile（依存 action のコミット SHA を記録）について、lockfile と workflow 定義がずれたときの挙動を調べた記事。

### [生成AIは知的労働能力を「ドーピング」することはできるが、「定着」させることはできない - 渋谷駅前で働くデータサイエンティストのブログ](https://tjo.hatenablog.com/entry/2026/11/28/185602)
<sub>はてなブックマーク IT 人気エントリー ・ 11/28 19:03</sub>

Nature Human Behaviour 掲載の論文がSNSやメディアで話題になったことを受け、データサイエンティストの立場からその内容を読み解いた記事。

### [そばチェーン「ゆで太郎」は、なぜ個人情報を「持たない」と決めた？ 8年続いたバースデークラブ終了の理由を社長に聞いた](https://www.itmedia.co.jp/news/article/2611/28/2000003529/)
<sub>ITmedia NEWS ・ 11/28 10:00</sub>

ゆで太郎システムは、漏えいリスクを理由に約4,000人が登録する「バースデークラブ」を終了する。個人情報を持たずに顧客との関係を築く戦略を社長に聞いた。

### [パスキーは最強で美しいよ、正しく実装すればね](https://zenn.dev/kantacky/articles/b5a03eab70c7b1)
<sub>はてなブックマーク IT 人気エントリー ・ 11/28 17:31</sub>

パスワード漏洩やフィッシングによる不正アクセスが続くなか、パスキーの利点と、正しく実装することの重要性を論じた記事。

## 技術記事（Qiita / Zenn）

### [Codex CLI に貼った API キーは ~/.codex/sessions と SQLite に平文で残る：codex delete 後も DB ファイル…](https://qiita.com/supportapp3/items/48ddf2dba69dc2382f41)
<sub>Qiita 人気 ・ 11/28 05:16</sub>

プロンプトに貼った API キーが Codex CLI のどこに残るかを、ダミーのキーで実測した記事。削除操作後の残り方も確認している。

### [【AWS】Amazon Neptuneにグラフセッションが来たので、どれくらい安くなるのか試してみた](https://qiita.com/yakumo_09/items/6c1764ee0c216819cd47)
<sub>Qiita 人気 ・ 11/28 17:29</sub>

11月27日にGAした Amazon Neptune Analytics の新しいグラフの種類「Neptune Graph Sessions」を試し、コストの違いを確かめた記事。

### [Claude Code GitHub Actionsが便利だしBedrockでも使えるし](https://qiita.com/moritalous/items/acbd691de2c262dbbd08)
<sub>Qiita 人気 ・ 11/28 23:54</sub>

Claude Code GitHub Actions を導入した感想と構成図の紹介。Anthropic API だけでなく Amazon Bedrock でも使えると紹介している。

### [M5 ProでWhisper large-v3を99.5倍速に：whisper.cppの約8倍速いSwift＋Metal 4エンジン](https://zenn.dev/9nc/articles/b652aec5fc4d52)
<sub>Zenn: AI ・ 11/28 18:43</sub>

Apple Silicon 向けの Whisper 実行ライブラリ兼 CLI「MetalWhisperM5」の紹介。M5 Pro で約10分38秒の音声を6.4秒で文字起こしし、実時間の約99.5倍速だったという。

### [llama-quantizeで狙ったサイズのモデルを作成](https://zenn.dev/satoshi_yoneda/articles/llama-quantize-new-feature)
<sub>Zenn: LLM ・ 11/28 12:57</sub>

llama-quantize に追加された `--target-size` と `--target-bpw` で、VRAM 容量などに合わせた量子化を試した記事。

### [LLM APIの入力トークン、43%が「同じ文章の再送」だった — 実測して月額を54%削った話](https://zenn.dev/nonstopleo7/articles/zenn-llm-cost-batching)
<sub>Zenn: LLM ・ 11/28 12:00</sub>

LLM API の費用を実データで集計し直し、重複した再送を減らして月額を削減した事例。口頭の見積もりと実測値の差にも触れている。

### [ルールを増やすな、検証を自動化しろ](https://zenn.dev/karamage/articles/506ee10c5fdc59)
<sub>Zenn: AI ・ 11/28 19:49</sub>

CLAUDE.md に「編集禁止」と書いても Claude Code が SQL ファイルを書き換えた経験から、ルールを増やすより検証の自動化を重視すべきだと説く記事。

### [「エージェントの権限」ではなく「実行の境界」で守る：AIエージェント時代のサンドボックス設計メモ](https://zenn.dev/vakeeshmoorthy/articles/f83d093a7bc6e4)
<sub>Zenn: AI ・ 11/28 16:32</sub>

権限の最小化やプロンプトインジェクション対策に加え、実行の境界をどこに置くかを整理した設計メモ。Firecracker microVM でサンドボックスを起動する手順も載せている。

### [Claude Code の設定をダイエットした話 — 常駐させるのは目次だけにする](https://zenn.dev/bachikawa/articles/0697977b8003c7)
<sub>Zenn: AI ・ 11/28 16:53</sub>

CLAUDE.md や Skills が育って肥大化した設定を見直し、常駐させる内容を目次だけに絞った整理の記録。

### [スキルを自動で直す手法 ── SkillOpt・SkillAdam・SSO・SkillReducer・GEPA と、それを疑う BiPA](https://zenn.dev/singularity/articles/skill-optimization-methods)
<sub>Zenn: LLM ・ 11/28 14:26</sub>

SKILL.md を自動で改善する各手法を、必要なもの（正解・採点関数・実行記録）や1回の改善で行うことなどの観点で、論文とソースから比較した記事。

## 日経

本日の該当記事はありません

---
<sub>取得: 2026-11-29 06:52 JST ／ 取得失敗: なし</sub>
