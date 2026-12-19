# 2026-12-20 のダイジェスト

## 今日のハイライト

- OpenAI が全二重の音声 AI モデル「GPT-Live-1.2」を発表。映像認識も同時に処理する
- Anthropic がプログラミング言語「Rattle」を研究プレビューとして公開。実行ファイルの動作まで形式検証
- ノジマ・majica・えきねっとなど、不正アクセスによる個人情報漏えいの公表が相次ぐ

## AI

### [OpenAI、「GPT-Live-1.2」発表 見る、聞く、話すを同時に処理 「dot」との音声通話にも採用](https://www.itmedia.co.jp/news/article/2612/19/2000004206/)
<sub>ITmedia AI+ ・ 12/19 18:13</sub>

聞き取り・発話とリアルタイムの映像認識を同時に行う全二重音声モデル。ChatGPT 有料プランで順次提供され、API や Codex からも使える。

### [Google、「Gemini Helium」発表 高速・低コストで複雑なタスクを処理、無料ユーザーにも提供](https://www.itmedia.co.jp/news/article/2612/19/2000004199/)
<sub>ITmedia AI+ ・ 12/19 07:33</sub>

速度とコスト効率を重視した新モデルで、並列エージェント処理の高速化をうたう。料金は据え置きで、無料版 Gemini アプリでも使える。

### [Anthropic、プログラミング言語「Rattle」を研究プレビューとして公開 ――x86-64版Linux向け実行ファイルの動作まで形式検証 | gihyo.jp](https://gihyo.jp/article/2026/12/rattle-research-preview)
<sub>はてなブックマーク IT 人気エントリー ・ 12/19 13:13</sub>

生成した実行ファイルが開発者の定めた仕様どおりに動くことを数学的に証明できる言語で、GitHub で研究プレビューとして公開された。

### [Anthropicの時価総額、終値ベースで初の2兆ドル超え 株価は公開価格比87％高](https://japan.cnet.com/article/35256632/)
<sub>はてなブックマーク IT 人気エントリー ・ 12/19 10:10</sub>

18 日の終値で換算した時価総額は約 2 兆 700 億ドル。株価は公開価格を 87％上回っている。

### [AIコスト増大に悩む企業 月90万円、利用制限も（共同通信） - Yahoo!ニュース](https://news.yahoo.co.jp/articles/f46df089bf0e8e596b100feee963f504c9ed4e98)
<sub>はてなブックマーク IT 人気エントリー ・ 12/19 20:08</sub>

生成 AI の高度化で利用料が膨らみ、1 アカウントで月 90 万円に上る例も出ている。利用制限に乗り出す企業がある。

### [Seven security projects for defenders to start now](https://claude.com/resources/articles/seven-security-projects-defenders-start-now)
<sub>はてなブックマーク IT 人気エントリー ・ 12/19 18:57</sub>

Anthropic のサイバーセキュリティ責任者が、AI を使った攻撃への備えとして防御側が今から始めるべき長期プロジェクトを 7 つ紹介している。

## IT

### [1Password、不正アクセスの調査結果を公表 偽の採用面接が発端、保管庫の流出なし](https://www.itmedia.co.jp/news/article/2612/19/2000004207/)
<sub>ITmedia NEWS ・ 12/19 18:56</sub>

LinkedIn 上の偽の採用面接が発端で、GitHub トークンの悪用により一部顧客の氏名やメールアドレスが流出した。暗号化された保管庫への影響はないとしている。

### [ノジマ、モバイル会員のメアドなど最大1848万件漏えい 社内のデータ分析用システムに不正アクセス](https://www.itmedia.co.jp/news/article/2612/19/2000004205/)
<sub>ITmedia NEWS ・ 12/19 17:02</sub>

メールアドレス、生年月日、住所（町域まで）、ポイントカード番号などが最大 1848 万件漏えいした。

### [ドンキの電子マネー「majica」に不正アクセス、顧客情報約75万件漏えい クレカ番号や銀行口座番号、パスポート番号も](https://www.itmedia.co.jp/news/article/2612/19/2000004204/)
<sub>ITmedia NEWS ・ 12/19 16:41</sub>

約 75 万件の顧客情報が漏えいし、クレジットカード番号 547 件や銀行口座番号 582 件なども含まれる。

### [えきねっとに不正アクセス、「JRE ID」1万3336人分漏えい ロッカー予約サイトからも1694人分](https://www.itmedia.co.jp/news/article/2612/19/2000004203/)
<sub>ITmedia NEWS ・ 12/19 15:58</sub>

JRE ID の漏えいを受けて一時的にログインを停止し、18 日中に再開した。

### [ニコラ・テスラが100年以上前に発明した「テスラバルブ」で電子の流れを制御することに成功、逆方向の電気抵抗は最大40倍に](https://gigazine.net/news/20261219-electron-tesla-valve/)
<sub>はてなブックマーク IT 人気エントリー ・ 12/19 17:07</sub>

流体を一方向に流れやすくするテスラバルブを半導体上に再現し、電子の流れの制御に成功したという研究。

## 技術記事（Qiita / Zenn）

### [Light SDD の手順を GPU 1枚のオープンウェイトのモデルで回してみた — 完走できたが、遅く、文書に他の言語が混ざった](https://zenn.dev/kenichi_mishina/articles/5b3861e705d038)
<sub>Zenn: AI ・ 12/19 19:44</sub>

GPU 1 枚で動くオープンウェイトモデルを Claude Code の作業モデルにして、仕様駆動開発の手順を試した記録。完走はできたが、速度や文書の言語混在に課題が出たという。

### [OpenCodeで1回指示するとAPI料金はいくら？ Pythonでリクエストごとに検算する](https://zenn.dev/antirefusal/articles/4066260bac0ff2)
<sub>Zenn: LLM ・ 12/19 20:21</sub>

会話履歴が毎リクエストの入力に含まれるため、1 回の指示でも課金対象トークンが想定より増える点を、Python で検算しながら解説している。

### [3つのAIに台帳から仕事を取りに行かせたら、最初の1件が通るまで3回かかった](https://zenn.dev/kirinjimei1030/articles/ai-self-claim-first-order)
<sub>Zenn: AI ・ 12/19 17:30</sub>

複数の AI が共通の台帳からタスクを自分で取りに行く構成を作った体験記。最初の PR は 2 回差し戻され、3 回目で通ったという。

### [経験から学んだことは Claude Code が考慮に入れる理由であり、CLAUDE.md に書くと指示に変わる](https://zenn.dev/timnish/articles/a-lesson-is-a-reason-to-weigh)
<sub>Zenn: LLM ・ 12/19 14:21</sub>

教訓を CLAUDE.md に書くと「理由」ではなく「禁止の指示」として扱われてしまう、という書き方の違いをたとえ話で論じている。

### [【診断スキル解剖 #1】Claude Code の /security-review は何を見て何を見ないか（上）結論と全体像](https://zenn.dev/zuck3r/articles/266535a8b4a6b4)
<sub>Zenn: AI ・ 12/19 17:56</sub>

Claude Code 標準の /security-review の設計を読み解くシリーズの第 1 回。上編では結論と全体の流れを扱う。

### [デジタル庁「AI駆動開発実践ガイドブック」（DS-930）を整理する](https://zenn.dev/gekal/articles/digital-agency-ai-driven-development-guidebook)
<sub>Zenn: LLM ・ 12/19 13:40</sub>

12 月 17 日に公表された、政府情報システムを AI コーディングエージェントで開発する際の考え方と進め方をまとめた A4・96 ページの文書の要点整理。

### [AI エージェントのハーネスって結局なんなの？](https://zenn.dev/t_kitamura/articles/81ee1b01ce124b)
<sub>Zenn: LLM ・ 12/19 13:26</sub>

AI エージェントの文脈で使われる「ハーネス」とは何かを、Claude Code などを例に噛み砕いて説明する入門寄りの解説。

### [Claude Code のスケジュールタスクで OAuth 認証の API を定期実行してみた【後編】](https://qiita.com/TsuchiyaK/items/39a8107713751f7117b4)
<sub>Qiita 人気記事 ・ 12/19 07:07</sub>

前編に続き、Claude Code のスケジュールタスクから OAuth 認証が必要な API を定期実行する方法を扱う後編。

## 日経

本日の該当記事はありません

---
<sub>取得: 2026-12-20 06:50 JST ／ 取得失敗: なし</sub>
