# Framework Reference - Other Components 概要

## 目的

この文書は、BGA の**周辺ファイル・補助機能**について、日本語でざっくり把握するための概要版です。

英語版 `12-framework-other-components-en.md` を主参照としつつ、

- core 以外で重要な構成要素
- options / preferences
- translations / replay / metadata
- official reusable components とのつながり

を短く整理します。

---

## この領域の位置づけ

BGA では core となる

- server side
- client side

以外にも、実運用で重要な補助要素があります。

例えば、

- game metadata
- game options / user preferences
- translations
- replay
- reusable components
- assets / images / sounds

などです。

これらは脇役に見えて、実際には review-ready や release-ready にかなり効きます。

---

## 主な対象ファイル・領域

### `gameinfos.inc.php`
ゲームの meta-information を持つファイルです。

- ゲーム情報
- platform 側が知るべき設定
- 作品としての基本情報

などを扱います。

ルール本体を書く場所ではありません。

### `gameoptions.json`
試合全体に効くルールバリエーションです。

例：
- variant
- optional rule
- match 条件の違い

### `gamepreferences.json`
プレイヤー個人の見た目や操作上の好みです。

例：
- 表示方法
- UI の好み
- 補助表示のオンオフ

### 実務上の区別
- 全員の試合条件が変わる -> option
- その人だけの見え方が変わる -> preference

---

## translations

BGA の translation は client side で効くので、英語 source string の安定性が大事です。

- 同じ意味なら同じ表現を使う
- 後から軽く書き換えすぎない
- notification 文言も translation を意識する

という姿勢が重要です。

---

## replay

replay は framework が持ってくれますが、前提として

- notification 駆動で client が更新される
- local callback 依存にしない

ことが重要です。

つまり replay 対応は、後付け機能というより設計方針に近いです。

---

## official reusable components

BGA にはいくつかの公式コンポーネントがあります。

例：

- Deck
- PlayerCounter / TableCounter
- Draggable
- ExpandableSection
- Scrollmap
- Stock
- Zone
- bga-animations
- bga-cards
- bga-dice
- bga-autofit
- bga-score-sheet

全部使う必要はなく、**問題に合うものだけ使う**のが基本です。

---

## assets / metadata の重要性

この領域では、

- 画像
- 音
- metadata 向け素材
- 不要ファイル削除
- ファイルサイズ管理

なども重要です。

review-ready / release-ready を考えると、見た目資産や整理状態も品質の一部になります。

---

## Codex向けの要点

Codex がこの領域を扱うときは、次を確認すると安全です。

- これは rule logic か metadata/config か
- option と preference を混同していないか
- translation を壊しやすい文言設計になっていないか
- replay を意識した通知設計になっているか
- official component で済むのに自作しようとしていないか

---

## MOSAIC向けに見ると

MOSAIC では、

- metadata / visuals
- replay-safe な通知設計
- 公式 component の取捨選択
- option / preference を増やしすぎない整理

あたりが特に効きそうです。

---

## 参照

詳細は英語版 `12-framework-other-components-en.md` を主参照とする。