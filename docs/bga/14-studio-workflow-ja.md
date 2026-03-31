# Studioワークフロー参照

## 目的

この文書は、Board Game Arena（BGA）における**Studio全体の開発ワークフロー**を、Codexや人間が参照しやすい形で整理した内部向け資料です。

個別APIの説明ではなく、

- Studioでどう始めるか
- どう学ぶか
- どう実装を進めるか
- どの段階で何を意識するか

といった、開発の流れそのものを整理することを目的にしています。

これは公式Wikiの逐語訳ではなく、実装計画と運用判断のための構造化された要約です。

---

## 対象範囲

この文書では主に以下を扱います。

- Studioでの開始手順
- プロジェクト作成と起動
- 推奨される学習順
- チュートリアルから実ゲーム開発への移行
- modern framework と legacy material の見分け方
- 実装の進め方の順序
- lifecycle の見方
- commit / バージョン管理の考え方
- CodexがBGA開発フローをどう解釈すべきか

---

## 現行フレームワークの方向性について

現在のBGAドキュメントは、古いPDFや旧来チュートリアルと比べると、かなりモダン化が進んでいます。

特に現在の資料では、

- `Game.php`
- `Game.js`
- JSON設定ファイル
- attribute-based action declarations

といった modern framework の方向が明示されています。さらに Complete Walkthrough は、明確に「modern framework を対象にしている」と述べています。 :contentReference[oaicite:20]{index=20}

一方で、周辺資料や旧資料では、

- `states.inc.php`
- `material.inc.php`
- `gameoptions.inc.php`
- `stats.inc.php`
- `.tpl`
- `.view.php`
- Dojo中心の書き方

などもまだ出てきます。 :contentReference[oaicite:21]{index=21}

加えて現行の Guidelines では、

- `.tpl` は単一divだけにするか削除
- `.view.php` はもう使わない
- JS template strings を使う

という方向も示されています。 :contentReference[oaicite:22]{index=22}

### 実務上の解釈

つまり、今のBGA資料は

- **古い情報も残っている**
- **でも新規開発の主軸は modern framework 側**

という過渡期的な状態です。

Codex向けには、

- 新規開発では modern を優先
- legacy は既存コード読解用

と考えるのが安全です。

---

## 1. 全体の流れ

BGA Studio の実務的な開発フローは、だいたい次のように整理できます。

1. Studioに入れる状態になる
2. まずチュートリアル用プロジェクトを触る
3. ローカル開発環境とファイル同期を整える
4. チュートリアルやWalkthroughで流れを理解する
5. 実際に作るゲームを選ぶ
6. 実プロジェクトを作る
7. まず画面・レイアウトの骨格を作る
8. サーバー／クライアントのルール実装を進める
9. テストとデバッグを回す
10. review前提の整理をする
11. alpha -> beta -> gold の段階へ進む

これは、現在の First steps / Complete Walkthrough / Lifecycle の並びから見ても自然な流れです。 :contentReference[oaicite:23]{index=23}

---

## 2. First steps の意味

First steps with BGA Studio では、最初の流れとして次のことが案内されています。

- developer account で Studio にログインする
- Control Panel -> Manage Games に入る
- そこから新規プロジェクトを作る
- Studioメールで届いたSFTP情報を使ってファイル同期する
- Studioからゲームを起動して、提供された skeleton を編集しながら動作確認する

さらに、

- 通常の複数人開発では **Express start** が便利
- solo では例外的に Start Game のほうが良い
- Studio commit だけに頼らず、ローカル git や GitHub を併用すべき

という実務的な話も書かれています。 :contentReference[oaicite:24]{index=24}

### 実務上の解釈

ここから分かるのは、

- Studio起動
- SFTP同期
- Express start
- 複数devアカウント切り替え
- 外部バージョン管理

まで含めて、BGA開発環境そのものだということです。

---

## 3. 実ゲームの前にチュートリアルをやる意味

Complete Walkthrough では、実ゲーム開発の前提として、

- Studio全体像を読む
- 使用言語をある程度理解している
- 開発環境を整える
- **少なくとも1つはチュートリアルを完了する**

ことが求められています。しかも「チュートリアルを終える前に実ゲームを始めるな」とかなり明確に書かれています。 :contentReference[oaicite:25]{index=25}

### 実務上の解釈

BGAは普通のWebアプリとは違って、

- turn/state machine
- notifications
- replay
- Studio独特の起動・テストフロー

など、平台特有の流儀が強いです。

なのでチュートリアルは単なる練習ではなく、**BGA流の身体化**としてかなり重要です。

---

## 4. 実プロジェクトを選ぶときの考え方

Complete Walkthrough では、最初の実ゲームは

- Available Licenses
- Public Domain

から選ぶべきだとされています。さらに、

- ライセンスが通らないゲームで始めても公開できない
- 既に他の人が開発していないか確認する

といった注意もあります。 :contentReference[oaicite:26]{index=26}

### 実務上の解釈

MOSAIC のような案件でも、

- 権利面
- publisher/designer 側との合意
- 既存プロジェクト有無

を早めに確認しておくのが大事です。

---

## 5. modern と legacy を混ぜない

現在の Walkthrough は modern framework を前提にしています。そこでは、

- PHP state classes
- TypeScript 推奨
- JSON config
- attribute-based actions

が現行パターンとして扱われています。 :contentReference[oaicite:27]{index=27}

一方で、他ページには旧世代のファイル名や構成もまだ残っています。 :contentReference[oaicite:28]{index=28}

### Codex向けの判断基準

新規実装では、

- 現行Walkthrough/Guildelines寄りを主採用
- 旧資料は既存コードの読解や差分理解に使う

という切り分けがよいです。

---

## 6. 実装順のおすすめ

Complete Walkthrough では、まず **layout と graphics から始める** ことが勧められています。具体的には、

- 盤面やプレイヤーエリアの配置
- ピースやトークンの見た目
- プレイヤー数や色との連動
- player panels への表示
- 静的データの準備

などを先に進める流れです。 :contentReference[oaicite:29]{index=29}

### 実務向けの順序

BGA向けには、次の順がかなり相性がいいです。

1. 環境構築
2. 見た目の骨格
3. プレイヤーパネルやレスポンシブ構造
4. 仮素材や静的データ
5. サーバー側データ構造
6. 状態遷移
7. action validation
8. notifications
9. polish / replay / mobile / review準備

これは、普通の「バックエンドから全部固める」よりも、BGAでは実践的です。

---

## 7. Studio上での反復開発

First steps には、かなり具体的な反復手順が書かれています。

- Studioからゲームを開く
- training table を作る
- Express start を使う
- skeleton を編集する
- ブラウザをリロードする
- 別devアカウント視点に切り替える
- 止めてまた作り直す

という流れです。 :contentReference[oaicite:30]{index=30}

### 実務上の解釈

つまり BGA では、

- 1人画面で見られればOK
- ローカル単独の動作確認だけで十分

ではなく、

- 複数アカウント前提
- 視点切り替え前提
- テーブル作り直し前提

の反復が標準です。

---

## 8. バージョン管理の考え方

First steps では、Studio commit は存在するけれど、それとは別にローカル git / GitHub などを使うべきだと明言されています。 :contentReference[oaicite:31]{index=31}

### 実務上の整理

役割分担としては、

- **Studio commit**: Studio側の節目保存
- **ローカルgit**: 本来の開発履歴管理

と考えるのがよいです。

Codex向けには、

- 差分レビュー
- ロールバック
- ブランチ管理
- 協調開発

はローカルgit側で考える前提が自然です。

---

## 9. Lifecycle の見方

BGA game Lifecycle では、段階として

- Initial
- Assigned
- Pre-alpha
- Alpha
- Public beta
- Gold

が示されています。さらに、

- Alpha では BGA review / publisher review / alpha tester review が入る
- Public beta では全プレイヤーが遊べる
- Gold では安定状態として公式リリースに向かう

という流れが説明されています。 :contentReference[oaicite:32]{index=32}

### 実務上の解釈

この段階は単なる名前ではなく、

- いま何を優先すべきか
- 誰のレビューを受ける段階か
- バグ修正中心か構造設計中心か

を決める目安になります。

---

## 10. Guidelines がワークフローに与える影響

BGA Studio Guidelines には、次のような運用寄りの要求があります。

- コードは読みやすく理解しやすくする
- コード内は英語にする
- 他の開発者が引き継げるようにする
- generated code は source と build の両方を置く
- 実際に使われるのは JS/CSS
- `.tpl` より JS template strings
- `.view.php` は使わない方向

これらは単なる趣味ではなく、プロジェクト構成や引き継ぎ性に直接関わります。 :contentReference[oaicite:33]{index=33}

### Codex向けの意味

Codex は、

- 読みやすい命名
- 英語ベース
- 生成物と元ソースの対応
- JS主導レイアウト

を前提として提案したほうが、BGAの現行方針に合いやすいです。

---

## 11. 互換性も早めに意識する

Compatibility のページでは、BGA本体は比較的広いブラウザ互換性を意識していて、同様の targets を使うことが推奨されています。必要なら Babel 等での後方互換対応も想定されています。 :contentReference[oaicite:34]{index=34}

### 実務上の解釈

つまり、

- 最新ブラウザだけを想定したコード
- モダンすぎる構文前提
- モバイル未考慮

では危ない可能性があります。

ワークフロー上も、互換性は後回しではなく、構成段階から気にしておくほうがよいです。

---

## 12. この文書としての要点

First steps / Complete Walkthrough / Guidelines / Lifecycle を合わせて見ると、BGA Studio の開発フローとして大事なのは次の点です。

- まずチュートリアルを通る
- Studioの流儀込みで開発する
- 新規実装は modern framework 寄りで考える
- 見た目の骨格を早めに作る
- Studio commit とローカルgitを併用する
- lifecycle を意識して段階ごとに優先順位を変える
- 可読性・英語化・引き継ぎ性を重視する

---

## 13. Codex向けワークフロー指針

Codex が BGA 開発を支援するときは、次を意識するとよいです。

### 13.1 framework 世代を確認する
modern か legacy かを最初に見極める。 :contentReference[oaicite:35]{index=35}

### 13.2 Studio 固有の作業を“前提条件”ではなく“開発本体の一部”として扱う
SFTP、Studio起動、Express start、複数devアカウント確認は、BGAでは通常フローです。 :contentReference[oaicite:36]{index=36}

### 13.3 段階的に作る
まず layout/skeleton、そのあと authoritative rule flow、そのあと検証・磨き込み。 :contentReference[oaicite:37]{index=37}

### 13.4 lifecycle 段階ごとの最適解を意識する
pre-alpha と alpha では、優先タスクが違います。 :contentReference[oaicite:38]{index=38}

### 13.5 maintainability を落とさない
英語・可読性・引き継ぎ性は、BGA側の期待でもあります。 :contentReference[oaicite:39]{index=39}

### 13.6 Studio commit だけに依存しない
本格的な履歴管理はローカルgitで持つ前提が安全です。 :contentReference[oaicite:40]{index=40}

---

## 14. MOSAIC向け補足

MOSAIC を BGA に載せる文脈では、特に次が重要そうです。

- publisher / 権利まわりを早めに確認する
- 盤面が視覚的なので layout を先に作る利点が大きい
- 旧PDFを読むとしても、新規実装方針は modern framework を優先したい
- replay / mobile / compatibility を比較的早めに視野に入れる
- review 段階に入ったら lifecycle を強く意識する

これはBGA文書そのものの直訳ではなく、現行資料を踏まえたプロジェクト解釈です。

---

## 15. 次に読むとよい文書

このワークフロー整理の次は、以下が自然です。

1. `15-testing-and-debugging-ja.md`
2. `16-release-and-operations-ja.md`
3. `17-common-topics-ja.md`

---

## 16. Codex向け確認チェックリスト

BGA の開発手順を提案する前に、次を確認すること。

- 対象コードは modern か legacy か
- チュートリアル相当の理解は済んでいるか
- Studio / SFTP / ローカルgit は整っているか
- 対象ゲームは権利的に進められるか
- いまは骨格作りか、ルール実装か、review準備か
- 現行 Guidelines と矛盾する構成を提案していないか
- lifecycle 段階に合った提案になっているか
- 互換性と maintainability を後回しにしていないか

曖昧なら、現行Studio文書を確認してから方針を固定する。

---

## 参考

この要約で主に参照したBGAページ:

- First steps with BGA Studio
- Create a game in BGA Studio: Complete Walkthrough
- Tutorial reversi
- BGA game Lifecycle
- BGA Studio Guidelines
- Compatibility

正確なAPIや最新の運用ルールは、公式BGAドキュメントを参照すること。