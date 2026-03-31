# Framework Reference - Game Interface（Client Side）概要

## 目的

この文書は、BGA の**クライアント側実装**について、日本語でざっくり把握するための概要版です。

英語版 `11-framework-client-en.md` を主参照としつつ、

- client 側の役割
- 主なファイル
- 通知駆動の考え方

を短く整理します。

---

## この領域の中心的な考え方

BGA では、

- **server が真実を持つ**
- **client は表示と操作入力を担当する**

という役割分担です。

client は見た目や操作感を作りますが、ルールの最終判定は server が行います。

---

## 主な対象ファイル

### `modules/js/Game.js`
client 側の中心ファイルです。

主に以下を担当します。

- 初期表示
- state ごとの UI 切り替え
- クリックや選択の受付
- server への action 送信
- notification 受信後の UI 更新
- アニメーションやハイライト

旧資料では `yourgamename.js` が出てきますが、現行では `Game.js` が主流です。

### `yourgamename.css`
見た目を作る CSS です。

- レイアウト
- 盤面表示
- ハイライト
- 選択状態
- アニメーション用 class
- レスポンシブ調整

などを担当します。

### `.view.php` と `.tpl`
旧来は HTML ベースレイアウトをここで作っていました。

ただし現行方針では、

- `.tpl` は最小限
- もしくは削減
- 動的UIは JS 側で構築

という方向が強くなっています。

---

## client 側で大事な実装単位

### `setup(gamedatas)`
リロード時や初回表示時に、現在状態から UI を作り直します。

これは `getAllDatas` に対応する client 側の再構築入口です。

### `onEnteringState(...)`
その state に入ったときの UI を作ります。

- 合法手ハイライト
- 操作可能UIの有効化
- state ごとの説明表示

などに向いています。

### `onLeavingState(...)`
一時的な表示やハイライトを片付けます。

### `notif_...(...)`
server からの notification を受けて、盤面や表示を更新します。

BGA client 実装では、ここがかなり重要です。

---

## action 送信の考え方

client は「こうしたい」という意図を server に送ります。

- client 側で軽い事前制御はしてよい
- ただし最終判定は server
- server が受理し notification を出して初めて確定

という考え方です。

現行では、旧 `ajaxcall(...)` より `bgaPerformAction(...)` を前提に考えるほうが自然です。

---

## notification が重要

BGA client は **notification 駆動** で更新される前提が強いです。

つまり、

- 手が通った
- 何が変わった
- client がどう描画更新するか

を notification ベースで組み立てるのが重要です。

これは replay や refresh 安全性にもつながります。

---

## `gamedatas` の考え方

`gamedatas` は、server から渡された「現在状態のスナップショット」です。

ただし、

- client 側の一時状態と混ぜすぎない
- authoritative state を client 側で勝手に作らない

ことが大事です。

---

## mobile も早めに意識する

client 実装では mobile を後付けにしすぎないほうが安全です。

- hover 前提にしすぎない
- drag が本当に必要か考える
- ボタン密度を詰めすぎない

など、interaction 設計そのものに影響します。

---

## Codex向けの要点

Codex が client 側を触るときは、次を確認すると安全です。

- これは rendering か rule 判定か
- `setup` / `onEnteringState` / `notif_...` のどこで扱うべきか
- refresh 後も再構築できるか
- notification 経由で正しく更新されるか
- mobile でも成立するか

---

## MOSAIC向けに見ると

MOSAIC では特に、

- 盤面の見せ方
- 合法配置候補の見せ方
- 通知に基づく盤面更新
- mobile でも触りやすい配置UI

が client 側の重要ポイントになりそうです。

---

## 参照

詳細は英語版 `11-framework-client-en.md` を主参照とする。