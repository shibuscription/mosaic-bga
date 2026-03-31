# リリースと運用参照

## 目的

この文書は、Board Game Arena（BGA）Studio における**リリース、デプロイ、その後の運用**を、Codexや人間が参照しやすい形で整理した内部向け資料です。

主に、

- いつ Alpha / Beta / Gold を意識するか
- 何を満たせば次の段階へ進めるか
- 本番公開後にどこへ注意すべきか
- どんな変更が危険か
- どうやって安全に更新するか

を実務寄りにまとめています。

これは公式Wikiの逐語訳ではなく、実装計画と運用判断のための構造化された要約です。

---

## 対象範囲

この文書では主に以下を扱います。

- lifecycle とリリース段階
- pre-release checklist の読み方
- Alpha / Beta の申請
- 本番更新の流れ
- 公開後のバグ対応
- live game を壊しうる変更
- options / statistics / schema 更新時の注意
- frontend/backend の version mismatch
- プレイヤー向け告知
- CodexがBGA運用をどう解釈すべきか

---

## BGAにおける「リリース」の考え方

BGA では、リリースは一回きりの出来事ではありません。

公式 lifecycle では少なくとも

- Pre-alpha
- Alpha
- Public beta
- Gold

が分かれており、それぞれ意味が違います。Alpha は review の段階、Public beta は全プレイヤー公開、Gold は安定した公式リリース段階です。さらに Beta には publisher approval や reviewer approvals が関わり、Gold では publisher からの公式リリース依頼メールも必要です。 :contentReference[oaicite:49]{index=49}

### 実務上の解釈

つまり BGA の「リリース」は、

- 開発完了
- 申請
- review
- 公開
- 公開後運用

まで含んだ継続的な運用フェーズとして考えるのが自然です。 :contentReference[oaicite:50]{index=50}

---

## 1. lifecycle の見方

Lifecycle ページでは、概ね次の流れが示されています。

- **Initial**: プロジェクトを選ぶ／作る
- **Assigned**: 開発開始
- **Pre-alpha**: 実装フェーズ
- **Alpha**: BGA review、publisher/designer review、alpha tester review
- **Public beta**: 全プレイヤーが遊べる
- **Gold**: 安定版として公式リリース段階

また、Beta では publisher approval と十分な reviewer approval が求められ、10+ approvals が推奨されています。Gold では publisher からBGAへのメール依頼が必要です。 :contentReference[oaicite:51]{index=51}

### 実務上の解釈

この段階分けは、単なる名前ではありません。

- Pre-alpha: まだ作り込み中心
- Alpha: review を受ける段階
- Beta: 広く公開して実地確認する段階
- Gold: 安定運用を前提とする段階

というように、優先順位が変わります。 :contentReference[oaicite:52]{index=52}

---

## 2. Alpha に進むとは何か

Pre-release checklist は、「BGA admins や publisher にレビューしてもらう準備ができたなら、まずこの checklist を見よ」と明言しています。そして最初のゲートとして、**BGA がそのゲームのライセンスを持っていること**が必要です。ライセンスが片付いていなければ、他の項目を進めていても production には移せません。 :contentReference[oaicite:53]{index=53}

### 実務上の解釈

Alpha に進むとは、

- だいたい動く
- 主ルールが入った

ではなく、

- 権利面が通る
- metadata / graphics / UI / server / client / testing まで整っている
- review を受ける準備がある

という意味です。 :contentReference[oaicite:54]{index=54}

---

## 3. pre-release checklist の主要カテゴリ

現行の Pre-release checklist は、Dev -> Alpha の確認項目を大きく次に分けています。

- License
- Metadata and graphics
- Server side
- Client side
- User Interface
- Special testing
- Cleanup
- Static analysis
- Finally move to Alpha

この構成自体が、BGA における「リリース準備」の骨格と見てよいです。 :contentReference[oaicite:55]{index=55}

### 実務上の解釈

内部チェックリストも、単に「未修正バグ一覧」ではなく、このカテゴリ構成に合わせて持つと抜けが減ります。 :contentReference[oaicite:56]{index=56}

---

## 4. metadata / graphics の準備

Pre-release checklist では、Alpha前に少なくとも次が求められています。

- `gameinfos.inc.php` が正しく最新である
- box graphics と publisher icon が正しい
- metadata 用画像が揃っている
- 不要画像が残っていない
- 複数画像は sprite 圧縮が望ましい
- 各画像は 4MB 以下
- 合計は 10MB 以下が目安
- 追加フォントは freeware でライセンス情報を添える
- DB schema は完成版と将来拡張を見据えて十分である

特に schema は、あとから変えるのが難しいので早めに固めるべきだとされています。 :contentReference[oaicite:57]{index=57}

### 実務上の解釈

BGA の review-ready とは、コードだけでなく、

- 画像資産管理
- metadata の正確さ
- 不要物の整理
- 先を見据えた schema

まで含む状態です。 :contentReference[oaicite:58]{index=58}

---

## 5. server side の準備

Checklist は server side についても具体的です。

- 手番を渡すとき `giveExtraTime()` を使う
- `getGameProgression()` を実装する
- `zombieTurn()` を実装する
- 意味のある statistics を定義する
- 意味のある notification message を出す
- tie-breaker を aux score で実装し metadata にも反映する
- 通常運用中に transaction/schema 変更系クエリを乱用しない
- schema を十分に設計する

これらは「ゲームが動く」以上の、BGAのオンライン運用前提の要件です。 :contentReference[oaicite:59]{index=59}

### 実務上の解釈

Alpha-ready な server とは、

- タイマー面
- 離脱プレイヤー対応
- 順位決定
- 統計
- DB安全性
- ログ/通知の分かりやすさ

まで揃っていることです。 :contentReference[oaicite:60]{index=60}

---

## 6. client side / UI の準備

Checklist は client/UI にも明確な要求を出しています。

- `ajaxcall` / `bgaPerformAction` を programmatic に乱用しない
- UI Guidelines を見直す
- 英語メッセージは punctuation / capitalization / present tense / gender neutrality を意識する
- 横方向に余る要素は中央寄せ
- 説明なしでは分からない graphic には tooltip
- 文字列は translation-ready にする
- CSS class には prefix をつけて衝突を避ける

つまり UI 品質や翻訳準備も、Alpha の条件です。 :contentReference[oaicite:61]{index=61}

### 実務上の解釈

「機能的には動いている」だけでは、BGAでは review-ready と言いにくいです。  
UI/文言/翻訳準備も、本番品質の一部です。 :contentReference[oaicite:62]{index=62}

---

## 7. special testing の範囲

Checklist は、Alpha前に次のテストを要求しています。

- minified JS/CSS での確認
- spectator としての確認
- 直近手からの replay 確認
- 最初から最後までの replay 確認
- Chrome / Firefox、できれば Edge / Safari
- mobile 端末または mobile 相当確認
- realtime mode 確認
- 3D mode（関係あるなら）
- waiting screen まわり確認

かなり広いですが、これが BGA の release-ready 基準です。 :contentReference[oaicite:63]{index=63}

### 実務上の解釈

Alpha前には、

- spectator
- replay
- minified assets
- mobile
- realtime

まで見ておくのが前提に近いです。 :contentReference[oaicite:64]{index=64}

---

## 8. cleanup と static analysis

Checklist は最後に cleanup も要求しています。

- 不要な `console.log`
- 不要な PHP debug logging
- 正しい copyright header
- main folder の不要ファイル削除
- `img/` の未使用画像削除

さらに Control Panel から **Check project** を使う静的解析の流れも示されています。 :contentReference[oaicite:65]{index=65}

### 実務上の解釈

リリース準備は、実装だけでなく「片付け」でもあります。  
debug 残骸や asset の置きっぱなしは、review 観点では立派な未完了事項です。 :contentReference[oaicite:66]{index=66}

---

## 9. Alpha の申請手順

Checklist によると、準備が整ったら次を行います。

- 可能なら正式ゲーム名と一致する project 名にする
- Manage Game から build を作る
- build が成功し、“Versions available for production” に出ることを確認する
- **Request ALPHA status** を押す
- 必要なら **private Alpha** を希望する

最初の Alpha deploy は developer 自身ではなく admins が行います。 :contentReference[oaicite:67]{index=67}

### 実務上の解釈

Alpha は単なる「公開」ではなく、**正式な review 申請**です。 :contentReference[oaicite:68]{index=68}

---

## 10. Beta の申請

Lifecycle と checklist を合わせると、Beta には概ね次が必要です。

- publisher approval（public domain でない場合）
- 十分な reviewer approval（10+ 推奨）
- 大きな未解決 issue が少ない
- そのうえで **Request BETA status** を押す

ここで初めて広く全プレイヤーに開かれる段階になります。 :contentReference[oaicite:69]{index=69}

### 実務上の解釈

Beta は「人に見せて直す」ではなく、**かなり安定しているから広く使ってもらう**段階だと考えるとよいです。 :contentReference[oaicite:70]{index=70}

---

## 11. Gold と公式リリース

Lifecycle によると、Gold はゲームが BGA 上で安定している段階で、publisher がメールで official release を依頼し、BGA と一緒に launch date を決め、BGA news で告知されます。その後も Post-release phase に従って修正や最適化は可能です。 :contentReference[oaicite:71]{index=71}

### 実務上の解釈

Gold は「これで触れなくなる」段階ではなく、**安定運用を前提に変更管理が厳しくなる段階**です。 :contentReference[oaicite:72]{index=72}

---

## 12. 公開後の bug 対応

Post-release phase は、ゲームが BGA に載った後も bug fix や最適化は普通に起こるとしたうえで、BGA bugs page を、特に公開直後の日々はよく見るように勧めています。 :contentReference[oaicite:73]{index=73}

### 実務上の解釈

公開後運用には、

- bug report を見る
- hotfix を用意する
- 変更の安全性を判断する
- 必要なら告知する

まで含まれます。 :contentReference[oaicite:74]{index=74}

---

## 13. 本番更新の流れ

Post-release phase が示す通常の production update の流れは次の通りです。

- Build a new release version に release notes を書く
- **Commit & build a new version now**
- build 成功を確認
- production に deploy
- deploy 成功を確認
- online version が更新されたことを確認
- 必要なら group page に告知する

また人気ゲーム向けの保護策として、

- 新規 table creation の lock
- refresh 強制

も案内されています。 :contentReference[oaicite:75]{index=75}

### 実務上の解釈

BGA の本番更新は、**build + deploy + verification + communication** のセットで考えるのが自然です。 :contentReference[oaicite:76]{index=76}

---

## 14. live game を壊す変更

Post-release phase は、「公開後でも何でも変えられるが、いくつかは要注意」と明言したうえで、ongoing game を壊しうる例として次を挙げています。

- DB schema の変更
- ゲーム途中で参照される global variable / game option の追加
- 既存 game state ID の変更
- state flow の変更

この種の変更は可能な限り避け、必要ならまとめて行い、BGA に明示して一時的 block を手伝ってもらうべきだとしています。 :contentReference[oaicite:77]{index=77}

### 実務上の解釈

本番変更では毎回、

**「これは進行中ゲームに対して安全か？」**

をチェック項目に入れるべきです。 :contentReference[oaicite:78]{index=78}

---

## 15. game options 更新時の注意

Post-release phase は、option を追加したら arena mode 用の値を知らせる必要があること、option を削除したり option ID を変えると arena configuration を壊しうること、そして **production では option ID を変えてはいけない** と強く注意しています。 :contentReference[oaicite:79]{index=79}

### 実務上の解釈

option ID は本番では、ほぼ API 契約のように扱うべきです。 :contentReference[oaicite:80]{index=80}

---

## 16. statistics 更新時の注意

同じく Post-release phase は statistics についても、

- 新しい statistic を足すと ongoing game では履歴が揃わない
- 更新するときは remove/create でなく同じ ID を保つ
- published 後に消すと historical data が失われる

と警告しています。 :contentReference[oaicite:81]{index=81}

### 実務上の解釈

statistics も安易に作り直さず、安定 ID を前提に保守するのが大事です。 :contentReference[oaicite:82]{index=82}

---

## 17. DB schema 更新時の注意

Post-release phase は `dbmodel.sql` の更新について特に厳しく、

- Beta以降で一般公開済みなら事前にBGAへ連絡
- `upgradeTableDb($from_version)` に反映
- `DBPREFIX_` と `applyDbUpgradeToAllDB(...)` を使う
- production revision に戻して Studio 上で upgrade 経路を検証する
- undo support があるなら再実行にも耐えるようにする

といった具体的手順まで書いています。加えて、DB変更は risky なのでできれば避けるべきとも何度も述べています。 :contentReference[oaicite:83]{index=83}

### 実務上の解釈

公開後の schema 変更は、単なる修正ではなく **migration 作業** と考えるべきです。 :contentReference[oaicite:84]{index=84}

---

## 18. translation 対象文字列の更新

Post-release phase は、翻訳対象文字列を変更すると、BGA community が積み上げた既存翻訳が失われると警告しています。そのうえで、

- 単なる英語 typo か
- 意味が変わったのか
- 既存の近い文言を再利用できないか

を先に考えるべきだとしています。 :contentReference[oaicite:85]{index=85}

### 実務上の解釈

公開後の英語文言は、軽く書き換えるものではなく、かなり安定資産として扱ったほうがよいです。 :contentReference[oaicite:86]{index=86}

---

## 19. プレイヤーコミュニティへの告知

Post-release phase は、bug fix や機能追加をしたら group newsfeed などでプレイヤーに伝えることを勧めています。これは単なる宣伝ではなく、プレイヤーコミュニティにケアが届いていることを示す行為として扱われています。 :contentReference[oaicite:87]{index=87}

### 実務上の解釈

BGA 運用では、技術的に安全な更新だけでなく、**プレイヤーへの見えるケア** も大事です。 :contentReference[oaicite:88]{index=88}

---

## 20. major changes の扱い

Post-release phase は、次のような major changes をした場合は知らせるよう求めています。

- 新 expansion の導入
- 大規模な書き直し / refactoring

必要なら game を Gold から Public beta に戻して bug report を促すこともありうる、とされています。 :contentReference[oaicite:89]{index=89}

### 実務上の解釈

大きな更新は、静かな保守パッチではなく、**再度の安定化フェーズ** を伴う mini-release と考えるのが安全です。 :contentReference[oaicite:90]{index=90}

---

## 21. frontend/backend の version mismatch

Post-release phase の中でも特に重要なのが version mismatch の話です。そこでは、

- PHP backend は deploy 後すぐ新コードになる
- しかし JS/HTML/CSS frontend は、プレイヤーが refresh するまで旧コードのまま

と説明されていて、このズレによって old JS と new PHP が噛み合わず、再現しづらい不具合が起きると警告されています。さらに、**force players to refresh after new deploy** 的な仕組みを入れるべきだと推奨しています。 :contentReference[oaicite:91]{index=91}

### 実務上の解釈

BGA の live deploy では、deploy 成功だけでは十分ではなく、**現在接続中のクライアントとのバージョン整合**まで考える必要があります。 :contentReference[oaicite:92]{index=92}

---

## 22. Codex向けの運用指針

Codex が BGA の release / operations を支援するときは、次を意識するとよいです。

### 22.1 lifecycle 段階込みで提案する
Alpha / Beta / Gold は別々の運用環境です。 :contentReference[oaicite:93]{index=93}

### 22.2 pre-release checklist のカテゴリで見る
ライセンス、metadata、assets、server、client、UI、testing、cleanup、static analysis をまとめて見る。 :contentReference[oaicite:94]{index=94}

### 22.3 公開後変更は live-game 安全性で評価する
ongoing game を壊すかどうかを毎回確認する。 :contentReference[oaicite:95]{index=95}

### 22.4 ID は安定契約と考える
options / states / statistics の ID を軽く変えない。 :contentReference[oaicite:96]{index=96}

### 22.5 schema 変更は migration として扱う
単なる修正ではない。 :contentReference[oaicite:97]{index=97}

### 22.6 version mismatch を前提に考える
deploy だけでなく refresh 戦略まで考える。 :contentReference[oaicite:98]{index=98}

### 22.7 告知も運用の一部
更新内容はプレイヤーに見える形で伝える。 :contentReference[oaicite:99]{index=99}

---

## 23. MOSAIC向け補足

MOSAIC を BGA に載せる文脈では、特に次が重要そうです。

- publisher / 権利まわりは Alpha 以前の強いゲート条件
- 視覚品質が review-ready 判定に強く効きそう
- replay / spectator / refresh 安全性は release criteria と考えたほうがよい
- Beta 以降で盤面構造や state flow を大きく変える変更は慎重に扱うべき
- 将来の大きな機能追加は、mini-release 的に再安定化を前提にしたほうがよい

これは現行BGA文書を踏まえたプロジェクト解釈であり、公式文言そのものではありません。

---

## 24. 次に読むとよい文書

この次は、以下が自然です。

1. `17-common-topics-ja.md`

---

## 25. Codex向け確認チェックリスト

Alpha / Beta / 公開後更新を提案する前に、次を確認すること。

- 今の lifecycle 段階はどこか
- ライセンス / publisher 条件は満たされているか
- pre-release checklist の必要項目は満たしたか
- この変更は ongoing game に安全か
- option ID / state ID / statistic ID に影響しないか
- DB migration が必要ではないか
- frontend/backend mismatch への対策はあるか
- プレイヤー向け告知が必要ではないか

どれか曖昧なら、リリース計画はまだ未完成と考えるほうが安全です。

---

## 参考

この要約で主に参照したBGAページ:

- BGA game Lifecycle
- Pre-release checklist
- Post-release phase

正確なAPIや最新の運用ルールは、公式BGAドキュメントを参照すること。