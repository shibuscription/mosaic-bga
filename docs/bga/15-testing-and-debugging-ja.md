# テストとデバッグ参照

## 目的

この文書は、Board Game Arena（BGA）Studio における**テストとデバッグ**の考え方を、Codexや人間が参照しやすい形で整理した内部向け資料です。

主に、

- 何をどう検証すべきか
- Studio上で何を確認すべきか
- どの症状をどう疑うべきか
- どんな debug 手段があるか

を実務寄りにまとめています。

これは公式Wikiの逐語訳ではなく、実装確認と不具合調査のための構造化された要約です。

---

## 対象範囲

この文書では主に以下を扱います。

- BGAにおけるテストの考え方
- ローカルとStudio上のデバッグの使い分け
- `debug_...` 関数
- `setupNewGame` のデバッグ
- Studio logs の見方
- production error の見方
- よくある詰まり方と原因
- refresh / 再構築確認の重要性
- Codexがどう検証を進めるべきか

---

## BGAにおけるテストの前提

BGA のテストは、単にロジックが合っているかを見るだけでは足りません。

オンライン・状態遷移・通知駆動という性質上、少なくとも次を含めて確認する必要があります。

- サーバー側ルールの正しさ
- クライアント表示の正しさ
- refresh / reconnect の安全性
- notification の流れ
- 複数プレイヤー視点の整合性
- Studio固有の起動・ログ・運用確認

Studio の user guide 領域でも、Practical debugging、Testing by developer、Studio logs、Troubleshooting がまとまって並んでおり、これらがBGA開発の標準的な検証セットだと分かります。 :contentReference[oaicite:30]{index=30}

---

## 1. 全体の検証モデル

BGA の実務的なテストは、だいたい次の層で考えると分かりやすいです。

1. ロジック単体確認
2. Studioテーブルでの動作確認
3. 複数アカウント／複数視点確認
4. refresh / 再構築確認
5. replay-safe な notification 確認
6. 症状ベースの troubleshooting

これは、現在のBGA文書の分かれ方とも整合しています。 :contentReference[oaicite:31]{index=31}

---

## 2. Testing by developer の意味

Studio user guide には **Testing by developer** という専用ページがあります。 :contentReference[oaicite:32]{index=32}

そこでは、BGAプロジェクトでも proper な PHP テストを書けることが示されていて、`tests/BoardManagerTest.php` のような PHPUnit 形式の例や、stub / autoload の整え方が紹介されています。つまり現在のBGAでは、ローカル単体テストは十分に実務的な手段として扱ってよい、ということです。 :contentReference[oaicite:33]{index=33}

### 実務上の解釈

ローカルテストが特に向くのは次のようなものです。

- 合法手生成
- 盤面評価
- 得点計算
- ターン解決の補助ロジック
- state machine に依存しない utility logic

### Codex向けの判断

純粋関数に近いロジックや、盤面→結果のような決定的処理は、Studioで毎回クリック確認するより、先にローカルで検証できる形に寄せたほうが強いです。

---

## 3. Studio上での検証は別物として必要

ローカルテストがあっても、それだけでは不十分です。

BGAでは、Studio上の本番に近い流れでしか確認できないものがあります。

- state machine のつながり
- notifications
- クライアント描画
- プレイヤーごとの視点差
- 複数アカウントの整合性
- refresh / reconnect の挙動

First steps や workflow 系資料が、複数アカウント切り替えやテーブル作成を前提にしているのも、そのためです。 :contentReference[oaicite:34]{index=34}

### 実務上のルール

BGA では、

- ロジックが正しい
- 画面が出る

だけでは「テスト済み」とは言いにくいです。

少なくとも、

- Studioテーブル上で動く
- 対象プレイヤー視点で見える
- notification で更新される
- refresh しても崩れない

まで見ておくと安心です。

---

## 4. デバッグ手段の使い分け

Practical debugging では、

- `var_dump(...)` と停止
- ローカルPHPデバッグ
- `debug_...` 関数
- `setupNewGame` 専用の考え方

など、かなり実戦的な方法が紹介されています。特に複雑なロジックは、外部呼び出しを stub してローカルでデバッグするのがよいと明記されています。 :contentReference[oaicite:35]{index=35}

### 実務上の3分類

デバッグは次の3種類に分けて考えると整理しやすいです。

1. **ローカルロジックデバッグ**
   - 合法手や計算ロジック向け

2. **Studio実行系デバッグ**
   - state / notification / 画面更新向け

3. **ログ主導デバッグ**
   - 起動失敗や原因不明の停止向け

### Codex向けの判断

不具合の種類に応じて、最初に向く場所が違います。

- 合法手がおかしい -> ローカル
- 画面が更新されない -> Studio + logs
- テーブルが立たない -> troubleshooting + logs
- refresh で崩れる -> Studio + refresh確認

---

## 5. `debug_...` 関数はかなり重要

Practical debugging では、`debug_` で始まる関数は Studio の debug menu に出てくると説明されています。引数あり／なしの両方に対応し、`debug_initMyTables()` や `debug_goToState(...)` のような例も示されています。 :contentReference[oaicite:36]{index=36}

### 何がうれしいか

これを使うと、

- 特定stateへ飛ぶ
- 特定局面を作る
- 初期化をやり直す
- 端のケースだけ再現する
- 毎回最初から進めなくて済む

といったことができます。

### どういう用途が向くか

例えば次のような用途に向いています。

- 盤面を既知状態へリセット
- 特定stateへ jump
- リソースや得点を意図的に注入
- 終局直前局面を作る
- テーブル再初期化の補助

### Codex向けの考え方

複雑なゲームでは、debug helper は「困ったら足すもの」ではなく、最初から設計に含めてもよいくらい価値があります。

---

## 6. `setupNewGame` のデバッグは分けて考える

Practical debugging では、`setupNewGame` は通常の tracing が効きにくいので、テンプレに近い形を保ちつつ、実際の初期化ロジックは `initMyTables()` のような別メソッドに逃がして、それを `debug_...` から呼ぶ形で検証することが勧められています。さらにこの段階では notification が使えず、active/current player にも普通には触れないため、必要なプレイヤー情報は `loadPlayersBasicInfos()` を使うべきだと書かれています。 :contentReference[oaicite:37]{index=37}

### 実務上の解釈

これはかなり大事で、

- `setupNewGame` 自体を肥大化させない
- 実初期化は別メソッドに分離する
- まずその別メソッドを安定させる

という構えが安全です。

### Codex向けの判断

初期化が重くなりそうなら、最初から分離しておくと後が楽です。

---

## 7. Studio logs の役割

Studio logs のページでは、

- request/response の見方
- SQL log
- custom trace
- unexpected exceptions
- production 側エラー表示

などが説明されています。特に、

- `[notice]` が通常レスポンス
- `$this->trace(...)`
- `$this->dump(...)`

が使えること、unexpected exceptions には stacktrace が出ることが示されています。 :contentReference[oaicite:38]{index=38}

### 実務上の使いどころ

Studio logs は特に次のときに強いです。

- 画面だけでは何が起きたか分からない
- リクエストが通ったのか怪しい
- SQLが怪しい
- 例外が起きていそう
- state遷移の途中で止まる

### 見るべき観点

ログを見るときは、例えば次を確認します。

- リクエストは正常終了したか
- 例外は出ていないか
- 想定SQLは流れたか
- 自分の trace が通ったか
- どこで止まったか

---

## 8. Production error と Sentry 的な見え方

Studio logs のページでは、game page 下部から recent production errors を見られることや、frontend/backend の issue 集約的な仕組みがあることも説明されています。 :contentReference[oaicite:39]{index=39}

### 実務上の意味

これは alpha/beta 以降で特に重要ですが、早めに知っておくとよいです。

- ローカルで再現しない不具合がある
- frontend/backend 両方の観測が必要になる
- 本番寄りの状況で初めて見える問題がある

### Codex向けの判断

後半フェーズのデバッグ計画では、Studio logs だけでなく production observability も視野に入れたほうがよいです。

---

## 9. よくある症状と典型原因

Troubleshooting はかなり実用的で、症状ベースで原因候補が整理されています。

特に重要なものを挙げると、

- **Blank page**  
  `view.php` の syntax error、view class 名不一致、`getGameName()` 不一致などが原因になりうる。 :contentReference[oaicite:40]{index=40}

- **"Ooooops, this page does not exists :/"**  
  action PHP file が欠けている、または名前が違う可能性。 :contentReference[oaicite:41]{index=41}

- **HTTP 500**  
  `getAllDatas()` などのロード中失敗、例えば PHP type error など。legacy な `gameoptions.inc.php` まわりでも起こりうる。 :contentReference[oaicite:42]{index=42}

- **"Move recorded, waiting for update ..." のまま止まる**  
  リクエスト自体は通ったが、PHP側で notification を送っていない可能性が高い。 `notify->all` / `notify->player` を見直す。 :contentReference[oaicite:43]{index=43}

- **"Sending move to server..." から戻らない／巻き戻る**  
  無限ループや timeout の可能性。ログを増やして止まり箇所を追う。 :contentReference[oaicite:44]{index=44}

- **"Ajaxcall error: empty answer"**  
  legacy action 処理で `self::ajaxResponse();` がない、または引数処理の問題。 :contentReference[oaicite:45]{index=45}

### 実務上の解釈

このへんの症状は、BGA特有の“あるある”として覚えておくと、切り分けがかなり速くなります。

---

## 10. refresh 確認は必須

現行 Guidelines では、page refresh に関してかなり明確に要求されています。

- refresh 後も完全に同じ状態へ戻ること
- 一時UIも含めて復元されること
- server が source of truth であること
- client-only memory に依存しないこと :contentReference[oaicite:46]{index=46}

### 実務上の解釈

つまり refresh 確認は、後回しの仕上げではなく、**正しさの一部**です。

少なくとも重要機能については、

- 自分の手番中にrefresh
- 中間UI状態でrefresh
- 手を打った直後にrefresh
- 相手視点でrefresh

くらいは見ておくとよいです。

### Codex向けの判断

「リロードしなければ動く」は、BGA では完成扱いにしにくいです。

---

## 11. action だけでなく notification をテストする

Troubleshooting の「Move recorded, waiting for update ...」は、とても象徴的です。

- action request は成功した
- でも client は更新待ちで止まった

という状態で、問題は notification 側にあります。 :contentReference[oaicite:47]{index=47}

### 実務上の確認ポイント

1つの手をテストするときは、最低でも次を見ます。

1. サーバーは手を受け付けたか
2. サーバーは通知を出したか
3. クライアントは通知で更新されたか

---

## 12. custom trace の使い方

Studio logs のページでは、

- `$this->trace("...")`
- `$this->dump("label", $value)`

といった custom trace が使えることが示されています。 :contentReference[oaicite:48]{index=48}

また error log 側には `self::warn()` を一時的に使う方法も紹介されていますが、不要な tracing は残すべきでないと注意されています。 :contentReference[oaicite:49]{index=49}

### 実務上の使い方

例えば次のような確認に向いています。

- ここを通ったか
- どの state 分岐に入ったか
- 重要変数の中身は何か
- どこで止まっているか

### Codex向けの判断

value のある trace を、意味のある境目に置くのが大事です。  
無差別に増やしすぎると逆に読みにくくなります。

---

## 13. ローカルデバッグの価値

Practical debugging は、複雑なロジックはローカル PHP で stub してデバッグしたほうがよいと明言しています。 :contentReference[oaicite:50]{index=50}

### 特に向いているもの

- 盤面解析
- 合法手生成
- 得点計算
- 連鎖解決
- AI評価ロジック

### Codex向けの判断

Studioの前にローカルで落ち着いて確認できるよう、helper class 化しておくのはかなり有効です。

---

## 14. 可読性はデバッグ性でもある

Guidelines では、

- コードは読みやすく
- 英語で
- 他開発者が引き継げるように

とされていて、加えて refresh 安全性や generated code の扱いも整理されています。 :contentReference[oaicite:51]{index=51}

### 実務上の意味

デバッグしやすさは、実装後に追加するものではなく、構造でかなり決まります。

- 名前が明確
- 責務分離されている
- refresh 前提で設計されている
- source/build 関係が明快

こうしたものは、原因特定の速さに直結します。

---

## 15. 1機能あたりのおすすめ検証順

1つの新機能については、次の順で見ると整理しやすいです。

1. 可能ならローカルロジック確認
2. Studioで1アカウント確認
3. 関係する別視点でも確認
4. 曖昧ならログ確認
5. refresh 確認
6. 必要なら `debug_...` で edge case 確認
7. そこまで通して安定扱い

これは Testing by developer / Practical debugging / Studio logs / Troubleshooting / Guidelines を踏まえた実務的な並びです。 :contentReference[oaicite:52]{index=52}

---

## 16. Codex向けの検証指針

Codex が BGA のテスト・デバッグ支援をするときは、次を意識するとよいです。

### 16.1 ロジック不具合と統合不具合を分ける
ローカルで見られるものと、Studioでしか見えないものを分ける。 :contentReference[oaicite:53]{index=53}

### 16.2 `debug_...` を積極的に使う
これは裏技ではなく、Studio上の正規の生産性向上手段としてかなり有用。 :contentReference[oaicite:54]{index=54}

### 16.3 `setupNewGame` を太らせすぎない
複雑初期化は分離する。 :contentReference[oaicite:55]{index=55}

### 16.4 曖昧なら早めに logs を見る
推測で粘るより速いことが多い。 :contentReference[oaicite:56]{index=56}

### 16.5 refresh を後回しにしない
BGA では refresh 安全性は正しさの一部。 :contentReference[oaicite:57]{index=57}

### 16.6 notification も機能の一部として扱う
action 成功だけでは不十分。 :contentReference[oaicite:58]{index=58}

### 16.7 症状ベースの切り分け語彙を持つ
blank page、HTTP 500、waiting for update forever などは、BGA特有の典型症状として覚えておく。 :contentReference[oaicite:59]{index=59}

---

## 17. MOSAIC向け補足

MOSAIC を BGA に載せるなら、検証では特に次が重要そうです。

- 合法手生成や構造解決はローカルテストしやすい
- 盤面更新は notification 駆動で検証すべき
- refresh で完全再構築できることが重要
- edge case 局面を作る debug helper が役立つ
- 複数視点で turn / 表示整合性を見る必要がある

これは現行BGA文書を踏まえたプロジェクト解釈であり、公式文言そのものではありません。

---

## 18. 次に読むとよい文書

この次は、以下が自然です。

1. `16-release-and-operations-ja.md`
2. `17-common-topics-ja.md`

---

## 19. Codex向け確認チェックリスト

BGA の機能について「十分テストした」と言う前に、次を確認すること。

- 可能ならロジック単体確認をしたか
- Studioテーブル上で動かしたか
- 関係する別プレイヤー視点も見たか
- 曖昧な挙動はログで確認したか
- refresh 後も同じ状態に戻るか
- 必要な notification は出ているか
- edge case を少しは触ったか
- 一時的な debug trace は意図的なものだけか

どれか曖昧なら、まだ検証継続中と考えるほうが安全です。

---

## 参考

この要約で主に参照したBGAページ:

- Studio overview
- Testing by developer
- Practical debugging
- Studio logs
- Troubleshooting
- BGA Studio Guidelines

正確なAPIや最新の運用ルールは、公式BGAドキュメントを参照すること。