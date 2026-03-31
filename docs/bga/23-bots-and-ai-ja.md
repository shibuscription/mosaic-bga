# Bots / AI 参照

## 目的

この文書は、BGA における**bot / AI 的な実装の位置づけ**を、日本語で整理した内部向け資料です。

主に、

- BGA で bot はどこまで公式対応なのか
- testing bot と production bot の違い
- 実際にやるならどんな形になるか
- 初期スコープに入れるべきか

を扱います。

---

## 1. まず大前提

現行の Bots and Artificial Intelligence ページでは、一般的な framework support は無い、とかなり明確に書かれています。

つまり BGA の bot / AI は、

- 標準機能をONにする
ではなく
- game-specific な custom work

として考える必要があります。

---

## 2. testing bot と production bot を分ける

ここはかなり大事で、

- **testing bot**
- **production bot**

を分けて考えたほうがよいです。

docs では、testing bot として

- Studio only
- JS でボタンを押す
- state 変化に反応して動く

ようなものが有用だとされています。

これは公開 bot でなくても十分価値があります。

---

## 3. JS AI は本番向きでは弱い

docs では、browser 側 JS だけで production AI をやるのは厳しいとされています。

理由は、

- 実ブラウザ接続
- 実プレイヤー文脈

に依存しやすいからです。

つまり「client JS に bot を置けばいい」は、あまり現実的ではありません。

---

## 4. 正式な bot player は普通の道ではない

docs では、普通に使える汎用 bot account 的な仕組みは想定しにくいことが示されています。

つまり、

- framework が bot player をそのまま用意してくれる

と考えないほうがよいです。

---

## 5. 実務的な production path

実際に production でやるなら、docs は **server bot as game state action** の方向を示しています。

つまり、

- bot の思考や行動は server 側で処理
- fake player 的な状態を自前管理
- state processing の一部として動かす

という形です。

これは普通の人間プレイヤーとはかなり違う扱いです。

---

## 6. fake bot 用のデータ設計が必要

bot を普通の player table にそのまま入れて自然に扱えるわけではないので、docs では `playerextra` のような別テーブルを作る方向が示されています。

つまり bot を入れるなら、

- 名前
- 色
- 順番
- score
- bot フラグ

などを自前で持つ設計が必要になります。

---

## 7. action 設計も bot 向けに分離する

docs の重要な実務ポイントとして、

- action は `$player_id` などを受けられるようにする
- ajax entry と実処理ロジックを分ける

という話があります。

こうしておくと、

- 人間プレイヤーの操作
- bot の state action

の両方から同じルール処理を呼びやすくなります。

---

## 8. player panel / notification も bot 対応が要る

bot を見える存在として扱うなら、

- fake player name
- fake player color
- player panel 表示
- notification の `player_name`
- `getAllDatas()` に bot 情報を載せる

まで一貫して支える必要があります。

つまり bot はロジックだけでなく、UI / data model 全体に影響します。

---

## 9. 初期スコープから外す判断はかなり合理的

bot は framework 標準ではなく、設計負荷も高いので、初期スコープから外すのはかなり自然です。

特に、

- 対人オンラインが主目的
- まずは Alpha/Beta へ持っていきたい

なら、後回しでよいことが多いです。

---

## 10. それでも testing bot は価値がある

公開 bot を作らなくても、Studio only の testing bot はかなり役立ちます。

例えば、

- 単純作業の繰り返し
- 長いフローの確認
- state/notification 変更後の smoke test
- 手早い regression check

に向いています。

つまり bot 的な発想は、対人ゲームでもテスト用途では価値があります。

---

## 11. Codex向けの要点

Codex が BGA で bot を扱うときは、次を意識すると安全です。

- framework default ではなく custom work として扱う
- testing bot と production bot を分ける
- production なら server-driven を基本に考える
- 初期スコープは小さく保つ
- 人間用 ajax entry とルール本体を分離する

---

## 12. MOSAIC向け補足

MOSAIC では、bot / AI は初期スコープではなく後半テーマでよさそうです。

ただし testing bot は、

- move sequence の反復確認
- state/notification 変更後の regression
- board update の smoke test

には役立つ可能性があります。

production bot は、初期公開目標には必須ではなさそうです。

---

## 参照

詳細は公式の

- Studio
- Bots and Artificial Intelligence

を参照すること。