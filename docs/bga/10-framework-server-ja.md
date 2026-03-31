# Framework Reference - Game Logic（Server Side）概要

## 目的

この文書は、BGA の**サーバー側実装**について、日本語でざっくり把握するための概要版です。

英語版 `10-framework-server-en.md` を主参照としつつ、

- サーバー側で何を担うのか
- どのファイルが重要か
- どういう考え方で実装するか

を短く整理します。

---

## この領域の中心的な考え方

BGA では **server が authoritative** です。

つまり、

- ルールの正しさを判定するのは server
- client は表示と入力補助をするだけ
- 合法手判定や状態更新は server が確定する

という構造になります。

この前提が、BGA 実装全体の土台です。

---

## 主な対象ファイル

### `Game.php` / 旧 `yourgamename.game.php`
サーバー側の中心ファイルです。

主に以下を担当します。

- 新規ゲーム初期化
- 現在状態の返却
- プレイヤーアクション受付
- ルール判定
- DB更新
- notification 発行
- state 遷移
- zombie player 対応

### `states.inc.php` または modern の States
ゲームの state machine を定義します。

- どんな state があるか
- どこへ遷移するか
- どの action が許されるか

を表します。

### `dbmodel.sql`
試合中に変化するデータを保存する DB schema です。

- 盤面
- ピース配置
- 所持情報
- 進行中フラグ

など、**可変状態**を持ちます。

### `material.inc.php`
固定の定義データを置く場所です。

- ピース種別
- 静的ラベル
- 定数
- 変化しないゲーム素材情報

など、**不変データ**向きです。

### `stats.json`
統計情報を定義します。

- table 単位
- player 単位

の統計を定義し、ゲーム中に更新します。

---

## サーバー側で大事な実装単位

### `setupNewGame`
ゲーム開始時の初期化です。

- プレイヤー初期化
- 初期盤面作成
- リソース配置
- 統計初期化

などを行います。

### `getAllDatas`
リロード時に client が再構築するための、現在の真の状態を返します。

これが弱いと refresh で壊れやすくなります。

### player action methods
プレイヤーの操作要求を受ける入口です。

ここでは基本的に、

1. state 的に許可されているか
2. ルール上合法か
3. DB更新
4. notification
5. nextState

の順で考えると整理しやすいです。

### state action / state args
state ごとに、

- 自動処理
- その state で必要な補助データ

を返す役目です。

---

## 特に重要な注意点

### `checkAction(...)`
プレイヤー action を受けるときの入口チェックとして重要です。

### active player と current player を混同しない
特に複数人同時系 state では注意が必要です。

### notification は結果の一部
server 側で正しく処理しても、notification が不足すると client が止まります。

### static data と mutable data を分ける
- 固定定義 -> `material.inc.php`
- 試合中に変わるもの -> DB / globals

という整理が基本です。

---

## Codex向けの要点

Codex が server 側を触るときは、まず次を確認すると安全です。

- 今どの state にいるか
- この action はその state で許可されているか
- acting player は誰か
- これは固定データか可変データか
- refresh 時に `getAllDatas` だけで復元できるか
- notification が正しく飛ぶか

---

## MOSAIC向けに見ると

MOSAIC では特に、

- 合法配置判定
- 盤面構造の解決
- ターン進行
- refresh 時の完全再構築

あたりが server 側の核心になりそうです。

---

## 参照

詳細は英語版 `10-framework-server-en.md` を主参照とする。