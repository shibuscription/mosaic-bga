# BGAゲームステート概要

## この文書の目的

この文書は、BGA におけるゲームステートの考え方を、実装しやすい形で整理した要約です。
人間開発者と AI コーディング支援の両方が参照することを想定しています。

元の資料を全文再現するのではなく、実装時に重要になる考え方を抜き出しています。

## なぜゲームステートが重要なのか

BGA では、ゲーム進行を有限状態機械として扱います。

これは補助的な仕組みではなく、かなり本質的なものです。
現在の state によって、次のことが決まります。

- UI に何を表示するか
- 誰が操作できるか
- どの操作が許可されるか
- サーバ側の自動処理をいつ動かすか
- 次にどの状態へ進むか :contentReference[oaicite:8]{index=8}

BGA の実装では、常に「いまどの state にいるか」を中心に考えること。

---

## ゲームステートはどこに書くか

ゲームステートは次のファイルで定義します。

- `states.inc.php`

このファイルには、game state id をキーとした PHP 配列を定義します。 :contentReference[oaicite:9]{index=9}

特別な予約済み state は次の2つです。

- `1` = `gameSetup`
- `99` = `gameEnd` :contentReference[oaicite:10]{index=10}

これらはフレームワーク側の特別扱いとして考えます。

---

## 4種類の state type

BGA には、主に4種類の state type があります。

### 1. `activeplayer`
1人だけが active になり、行動できます。

使いどころ:
- 通常の手番制で、1人だけが手を選ぶ場面

### 2. `multipleactiveplayer`
複数のプレイヤーが同時に active になります。

使いどころ:
- 同時選択
- 秘密選択
- 並列入力フェーズ

### 3. `game`
プレイヤー入力を待たず、サーバ側が自動処理を行う state です。

使いどころ:
- 次プレイヤー決定
- 効果解決
- 終局判定
- 後処理

### 4. `manager`
セットアップやゲーム終了のための、フレームワーク特別 state です。 :contentReference[oaicite:11]{index=11}

---

## active player と current player の違い

この2つは常に同じとは限りません。

- **active player** = 現在の手番や入力権を持つプレイヤー
- **current player** = 今そのリクエストを送ったプレイヤー

多くの場合は一致しますが、必ずしも同じではないので注意が必要です。 :contentReference[oaicite:12]{index=12}

権限判定や操作制御では、この違いを意識すること。

---

## state 定義によく含まれる項目

1つの state 定義には、典型的には次のような項目があります。

- `name`
- `description`
- `descriptionmyturn`
- `type`
- `possibleactions`
- `transitions`
- `action`（自動処理する `game` state 用）
- `args`（追加の表示情報が必要な場合）

すべての state で全部使うわけではないけれど、主要な構成要素はこのあたりです。

---

## state の説明文

### `description`
他プレイヤー向けに status bar に表示する文言。

### `descriptionmyturn`
active player 本人向けに表示する文言。

これらは state 定義に含まれ、現在フェーズを明確に示す役割を持ちます。 :contentReference[oaicite:13]{index=13}

例:

- `${actplayer} must play a disc`
- `${you} must play a disc`

文言は短く、今プレイヤーに何を求めているかが分かるようにすること。

---

## possibleactions

`possibleactions` は、その state で有効な操作を列挙するものです。

BGA はこれをもとに、クライアント側から送られてきた操作を受け付けるかどうか判断します。

操作は常時有効にせず、
**その state にふさわしいものだけを明示する**
のが基本です。

---

## transitions

`transitions` は、次にどこへ進めるかを定義します。

state 定義の中で、遷移名から次の state id への対応を書きます。 :contentReference[oaicite:14]{index=14}

例:

- `nextTurn` → 次の手番 state
- `cantPlay` → 特殊処理 state
- `endGame` → 終局 state

PHP 側では、たとえば

- `nextState('nextTurn')`

のように呼びます。

遷移名は意味を表し、
実際の遷移先 id は `states.inc.php` に定義されます。

---

## おすすめの考え方

BGA の実装では、常に次の順で考えると分かりやすいです。

1. いまどの state にいるか
2. この state では誰が行動できるか
3. いま何の操作が有効か
4. 操作が成功したら、どの transition で次へ進むか
5. 次の処理は手動か、自動か

単に画面単位で考えるより、こちらのほうが BGA 的です。

---

## 資料中の Reversi 例

資料では Reversi を例に、次のような流れが紹介されています。

- `gameSetup`
- `playerTurn`
- `nextPlayer`
- `gameEnd` :contentReference[oaicite:15]{index=15}

典型的には、

- `playerTurn` は `activeplayer`
- `nextPlayer` は `game`
- `gameEnd` は終端

という理解になります。

2人対戦・手番制ゲームの初期構造としてかなり参考になります。

---

## 実装上の基本パターン

シンプルな手番制ボードゲームなら、よくある構成は次のようになります。

- セットアップ
- プレイヤー手番
- 自動解決
- 次プレイヤー確認
- 終局確認
- ゲーム終了

もちろんゲームによって複雑さは増えるけれど、
最初は **最小限で正しい state machine** を作るのがよいです。

---

## Codex に持たせたい前提

BGA コードを編集するとき、Codex には次を前提としてほしいです。

- ゲーム進行は明示的な state として表現される
- transitions が設計の中心になる
- UI の操作は `possibleactions` と整合している必要がある
- 自動処理は `game` state に置く
- status bar 文言は state と一致させる
- 新しいゲームフェーズを足すときは、新しい state の追加や既存 state の整理を考える

状態遷移を曖昧な条件分岐の散らばりで済ませず、
必要なら state machine 側を明示的に更新すること。

---

## よくある誤り

- state を単なるラベルだと思ってしまう
- ロジックをクライアント JavaScript 側に寄せすぎる
- 間違った state で操作を許可してしまう
- 分岐結果ごとの transition を定義し忘れる
- 手動フェーズと自動フェーズの境目が曖昧
- status bar の文言が実際のフェーズと合っていない

---

## MOSAIC に当てはめると

MOSAIC の BGA 版では、最初はたとえば次のような state 構成から始められそうです。

- `gameSetup`
- `playerTurn`
- `resolveMove`
- `nextPlayer`
- `gameEnd`

ルールに応じて、あとから次のような自動処理 state を増やすことも考えられます。

- 構造生成の解決
- 連鎖判定
- 得点処理
- 終局条件確認

大事なのは、

**実物ゲームの流れの中で概念的に別フェーズなら、BGA でも state を分ける価値が高い**

ということです。

---

## まとめ

ゲームステートは、BGA 実装の背骨です。

常に次の問いで考えること。

- いまどの state か
- 誰が active か
- いま何が起きうるか
- 次にどの transition で進むか

この4つが明確なら、BGA の実装はかなり整理しやすくなります。