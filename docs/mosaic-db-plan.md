# MOSAIC DB設計メモ

## この文書について
この文書は、BGA 版 MOSAIC の Phase 1 実装に向けて、DB で何を持つかを整理するための内部仕様メモです。

目的:
- `dbmodel.sql` に何を書くかの方針を決める
- Codex に SQL 草案を作らせやすくする
- PhpMyAdmin での確認・実行の前提を整理する

関連文書:
- `docs/mosaic-data-model.md`
- `docs/mosaic-bga-spec.md`
- `docs/mosaic-phase1-plan.md`

---

## 1. 前提

### 1-1. BGA 側の基本方針
- BGA には既定テーブルがある
- 必要に応じて `player` に列追加できる
- 独自テーブルは `dbmodel.sql` で定義する
- 実行前に PhpMyAdmin で確認する運用を前提にする

### 1-2. Phase 1 の対象
- MOSAICミニ
- 2人用
- 5×5
- 各プレイヤー 27 個

---

## 2. DB 設計の基本方針

### 2-1. 最小構成で始める
最初から複雑にしすぎない。

Phase 1 では最低限:
- variant
- プレイヤー残りコマ数
- 盤面状態

が持てればよい。

### 2-2. サーバーメモリに寄せてよいもの
以下は毎回 DB に持たなくてもよい。
- 連鎖処理中の一時キュー
- 今回だけの候補一覧
- 一時的な描画補助データ

### 2-3. DB に持ちたいもの
- ゲームの永続状態
- 再読み込みしても復元できる盤面
- プレイヤー残りコマ数
- variant
- 勝敗情報に必要な情報

---

## 3. 必要そうな保存対象

## 3-1. variant
案:
- ゲーム全体で 1 つ持つ

候補:
- `mini`
- `standard`
- `quo`

Phase 1 では `mini` 固定でもよいが、将来を見て保持できる構造が望ましい。

---

## 3-2. プレイヤー残りコマ数
案:
- `player` テーブルに追加する

候補列:
- `player_remaining_pieces`

将来用候補:
- `player_team_id`
- `player_finished_flag`
- `player_finish_order`

Phase 1 ではまず:
- `player_remaining_pieces`

だけでも十分。

---

## 3-3. 盤面状態
最重要。  
コマ 1 個を 1 レコードとして持つ案が分かりやすい。

必要項目:
- x
- y
- z
- owner_type
- color_key
- created_turn 的な順序情報（必要なら）

---

## 4. 独自テーブル案

## 4-1. `board_piece`
用途:
- 盤面上に存在するコマを 1 件ずつ保持する

想定カラム案:
- `piece_id`
- `piece_x`
- `piece_y`
- `piece_z`
- `piece_owner_type`
- `piece_color_key`
- `piece_created_turn`

### 4-1-1. 主キー
- `piece_id`

### 4-1-2. インデックス候補
- `(piece_x, piece_y, piece_z)`
- `(piece_owner_type)`

### 4-1-3. 備考
- `piece_created_turn` は必須ではないが、デバッグや表示順で役立つかもしれない

---

## 4-2. `game_config`
用途:
- ゲーム全体の設定を保持する

想定カラム案:
- `config_key`
- `config_value`

または、より専用的に:
- `variant`
- `board_size`
- `neutral_center`

### 4-2-1. 方針
Phase 1 では、BGA の global 値や PHP 定数で済ませられるなら、専用テーブルはなくてもよい。  
ただし、variant を DB 的に明示したいなら小さな設定テーブルを持つ選択肢もある。

---

## 5. まずの推奨案

Phase 1 の最初の推奨はこれ。

### 5-1. `player` に列追加
- `player_remaining_pieces`

### 5-2. 独自テーブル
- `board_piece`

### 5-3. variant はどうするか
最初は:
- PHP 側の固定設定でもよい

後で:
- `gameoptions`
- または独自設定テーブル
に広げる

---

## 6. `board_piece` で持つ理由

### 6-1. 分かりやすい
- 1 コマ = 1 行
- 盤面再構築しやすい

### 6-2. 連鎖ロジックに対応しやすい
- 新しいコマが増えるたびに 1 行追加するだけでよい

### 6-3. クライアントに返しやすい
- そのまま `occupiedCells` に近い形へ変換しやすい

---

## 7. `player` に追加したい列

### Phase 1 必須
- `player_remaining_pieces`

### 将来候補
- `player_team_id`
- `player_finished_flag`
- `player_finish_order`

### 方針
Phase 1 では増やしすぎない。  
4人用に進むタイミングで追加してもよい。

---

## 8. SQL 草案の方向性

### 8-1. `player` 追加列
例の方向性:
- `ALTER TABLE player ADD player_remaining_pieces ...`

### 8-2. `board_piece`
例の方向性:
- `CREATE TABLE IF NOT EXISTS board_piece (...)`

### 8-3. 注意
- BGA 既定テーブルを壊さない
- `global`, `stats`, `gamelog` は触らない
- まずは PhpMyAdmin で試す
- 通ったら `dbmodel.sql` に反映する

---

## 9. Codex にお願いする範囲

Codex に依頼したいもの:
- `dbmodel.sql` 草案
- `ALTER TABLE player ...` の SQL
- `CREATE TABLE board_piece ...` の SQL
- カラム型の提案
- インデックスの提案

しぶやんがやること:
- PhpMyAdmin で確認
- 実行
- エラー確認
- 通った版を確定

---

## 10. Phase 1 で後回しにできるもの
- team 系列
- finished 系列
- variant を DB テーブルで持つこと
- 統計用の専用テーブル
- ログ用の独自テーブル

---

## 11. 未確定事項
- MOSAICミニの中立コマを DB にどう表すか
- `board_piece` に turn 順序列が必要か
- variant を DB に持つか PHP 定数で済ませるか
- owner_type と color_key を両方持つべきか

---

## 12. まずの結論
Phase 1 の最初の DB 方針としては、以下が無難。

- `player` に `player_remaining_pieces` を追加
- `board_piece` を作る
- variant は最初は固定でもよい
- 連鎖中の一時データは DB に持たない

---

## 13. 次にやること
この文書の次段では、以下を作ると実装に入りやすい。

- `dbmodel.sql` 初版草案
- `docs/mosaic-sql-notes.md`
- Codex に渡す最初の DB 実装依頼文