# Game Components Reference 概要

## 目的

この文書は、BGA の**公式 reusable components** を、日本語でざっくり把握するための概要版です。

英語版 `13-game-components-reference-en.md` を主参照としつつ、

- どんな部品があるか
- どんな場面で向いているか
- 無理に使わないほうがよい場面

を短く整理します。

---

## 基本方針

BGA では、何かを自作する前に

**「公式 component で近いものはないか」**

を確認する価値があります。

ただし逆に、無理やり component に合わせると分かりにくくなることもあります。

基本は、

- 合うなら使う
- 合わないなら素直に自前実装

です。

---

## PHP components

### `Deck`
カード系の操作向けです。

- 山札
- 手札
- ドロー
- シャッフル
- 捨て札

など、**カードらしい振る舞い**があるときに向いています。

盤面上の幾何的な駒配置には普通は向きません。

### `PlayerCounter` / `TableCounter`
数値カウンタ向けです。

- プレイヤーごとの資源
- 共有カウンタ
- 手数
- スコア

などに向いています。

ただし、複雑な状態を無理やり数字1個に押し込む用途には向きません。

---

## JavaScript components

### `Counter`
client 側で数値を表示する補助です。

### `Draggable`
drag-and-drop が自然なときに使います。

ただし mobile では扱いづらいことも多いので、click/tap のほうが安全な場合もあります。

### `ExpandableSection`
折りたたみ可能な補助UI向けです。

### `Scrollmap`
広い盤面やパン操作が必要なとき向けです。  
固定盤面なら不要なことも多いです。

### `Stock`
「表示されたアイテム集合」を扱うのに向いています。

### `Zone`
「あるエリアに複数アイテムが集まって見える」用途に向いています。

### `bga-animations`
アニメーションを整理して扱うのに重要です。  
Promise ベースで notification 駆動と相性がよいです。

### `bga-cards`
カードUI向けです。

### `bga-dice`
ダイスUI向けです。

### `bga-autofit`
狭いUI内で文字をうまく収めたいときに向いています。

### `bga-score-sheet`
ゲーム終了時のスコア表示向けです。

---

## 使い分けの考え方

### `Stock` と `Zone`
- `Stock`: アイテム集合を見せる感じ
- `Zone`: ある場所にまとまって集まる感じ

### `PlayerCounter/TableCounter` と `Counter`
- PHP側 authoritative state -> `PlayerCounter` / `TableCounter`
- client 表示補助 -> `Counter`

### `Draggable` と click/tap
drag が気持ちよさそうでも、mobile では click/tap のほうが安全なことがあります。

### `Scrollmap` と固定盤面
大きい盤面なら `Scrollmap`、収まる盤面なら普通のレスポンシブ表示のほうがシンプルです。

---

## Codex向けの要点

Codex が component 選定をするときは、次を確認すると安全です。

- いま解こうとしている問題は何か
- その component は概念的に合っているか
- mobile でも使いやすいか
- custom 実装より本当に簡単になるか
- authoritative state と表示補助を混同していないか

---

## MOSAIC向けに見ると

MOSAIC では、特に候補になりそうなのは

- `bga-animations`
- `Counter`
- `PlayerCounter` / `TableCounter`
- `bga-autofit`

あたりです。

逆に、

- `Deck`
- `bga-cards`
- `bga-dice`

は基本ゲームにはあまり関係なさそうです。

`Draggable` や `Scrollmap` は、盤面設計次第で要検討です。

---

## 参照

詳細は英語版 `13-game-components-reference-en.md` を主参照とする。