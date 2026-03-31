# MOSAIC データモデルメモ

## この文書について
この文書は、BGA 版 MOSAIC の実装におけるデータモデルを整理するための内部仕様メモです。

目的:
- サーバー側で何を保持するか明確にする
- クライアント側へ何を返すか整理する
- 着手、自動配置、連鎖、勝利判定を支える土台を作る
- Phase 1（MOSAICミニ）を実装しやすくする
- 将来の通常 MOSAIC / MOSAICクオ拡張に備える

関連文書:
- `docs/mosaic-rules.md`
- `docs/mosaic-bga-spec.md`
- `docs/mosaic-phase1-plan.md`
- `docs/mosaic-state-machine.md`

---

## 1. 基本方針

### 1-1. Phase 1 の前提
まずは以下を固定として扱う。

- variant: `mini`
- playerCount: 2
- boardSize: 5
- piecesPerPlayer: 27

### 1-2. 設計方針
- 最初は分かりやすさ優先でよい
- ただし、後で 7×7 や 4 人用に広げやすい形にする
- クライアントはサーバーが返す状態を描画する
- 勝敗や合法手や連鎖解決の最終責任はサーバーに持たせる

### 1-3. 変えやすくしておきたいもの
以下は固定値ベタ書きにしすぎない。

- variant
- boardSize
- piecesPerPlayer
- neutralCenter の有無
- 自動配置判定ルール
- 勝利判定ルール

---

## 2. データモデル全体像

MOSAIC 実装で最低限必要なデータは、以下の 4 層に分かれる。

### 2-1. ゲーム設定データ
- variant
- boardSize
- piecesPerPlayer
- neutralCenter
- playerCount

### 2-2. プレイヤーデータ
- playerId
- playerColor
- remainingPieces
- teamId（将来の 4 人用）
- finishedFlag（将来の 4 人用）

### 2-3. 盤面データ
- どこにコマがあるか
- そのコマの色は何か
- 高さは何か
- 中立コマがあるか
- 次に置ける候補はどこか

### 2-4. 解決中データ
- 直前の通常着手
- 自動配置候補
- 連鎖処理キュー
- 直近の連鎖回数
- 勝者候補

---

## 3. 設定データ

### 3-1. variant 設定
内部的には以下のいずれかを想定する。

- `mini`
- `standard`
- `quo`

Phase 1 では `mini` 固定でもよい。

### 3-2. 設定値の例
| variant | playerCount | boardSize | piecesPerPlayer | neutralCenter |
|---|---:|---:|---:|---|
| mini | 2 | 5 | 27 | 未確認 |
| standard | 2 | 7 | 70 | true |
| quo | 4 | 7 | 35 | true |

### 3-3. サーバー側で持ちたい設定構造の例
以下は概念例であり、実コードではない。

- variant
- playerCount
- boardSize
- piecesPerPlayer
- neutralCenter
- autoPlaceRuleType
- winConditionType

---

## 4. プレイヤーデータ

### 4-1. Phase 1 で最低限必要な項目
- playerId
- color
- remainingPieces

### 4-2. 将来を見据えた項目
- teamId
- finishedFlag
- finishOrder

### 4-3. remainingPieces の扱い
- 通常着手で 1 減る
- 自動配置で増減するかどうかはルールに従って整理する
- Phase 1 では、置かれたコマがプレイヤーの持ち駒から消費されるという前提で管理する
- 連鎖で置かれるコマも、最終的にどの色のコマが置かれたかに基づいて管理できる構造にする

### 4-4. 画面表示用に欲しい情報
クライアントには以下を返したい。

- playerId
- playerName
- playerColor
- remainingPieces
- isCurrentPlayer
- finishedFlag（将来用）

---

## 5. 盤面データ

## 5-1. 盤面表現の候補
MOSAIC は上に積み上がるため、2 次元だけでは不十分。  
少なくとも高さ情報が必要。

候補は大きく 2 つある。

### 案A: stack 方式
各平面座標 `(x, y)` に対して、積み上がったコマの配列を持つ。

例:
- board[x][y] = [piece1, piece2, piece3]

長所:
- 描画イメージと直感的に対応しやすい
- 平面位置ごとの管理が分かりやすい

短所:
- 最小正方形判定で「同じ高さの 4 点」を見る処理がやや面倒になる可能性がある

### 案B: 3D 座標方式
各コマを `(x, y, z)` で独立して管理する。

例:
- occupiedCells = [{x, y, z, color}, ...]

長所:
- 「この高さの正方形」を扱いやすい可能性がある
- 自動配置で上にできる位置を表現しやすい

短所:
- クライアント描画用にまとめ直す必要があるかもしれない

### 5-2. 初期方針
現時点では、**サーバー処理の見通しを優先して選ぶ**。  
最初から美しい抽象化を狙いすぎず、合法手・自動配置・連鎖が書きやすい方式を採用する。

---

## 6. 推奨する盤面モデル（初期案）

Phase 1 では、以下のような **3D 座標ベース + 描画用整形** が扱いやすそう。

### 6-1. 基本単位
1 個のコマを 1 レコードとして持つ。

持ちたい項目:
- x
- y
- z
- color
- ownerType

### 6-2. ownerType の例
- `player1`
- `player2`
- `neutral`
- 将来は `player3`, `player4`

### 6-3. color の例
- プレイヤー色をそのまま識別子として持つ
- もしくは内部キーを持つ

### 6-4. 盤面状態のイメージ
- occupiedCells: 置かれているコマ一覧
- boardIndex: 高速参照用の辞書的構造
- validMoves: 現時点で合法な手一覧（必要に応じて）

---

## 7. 座標の考え方

### 7-1. 平面座標
盤面サイズを `boardSize` としたとき、平面座標は以下を基本とする。

- x: `0 .. boardSize - 1`
- y: `0 .. boardSize - 1`

### 7-2. 高さ座標
- z: 0 が最下段
- 上にコマが置かれるごとに z が増える

### 7-3. 中心の扱い
- standard / quo では中央の位置に中立コマを置く
- mini は未確認なので、variant 設定で切り替えられるようにする

### 7-4. クライアント表示用の補助
クライアントには、必要に応じて以下も返すとよい。

- top piece only の一覧
- 最大高さ
- 視覚化用の screen position ヒント

---

## 8. 合法手データ

### 8-1. 合法手とは
現在手番プレイヤーが通常着手として置ける位置。

### 8-2. Phase 1 で最低限持ちたい情報
- x
- y
- z
- その手で通常着手かどうか

### 8-3. 将来ほしい情報
- その手で起きうる自動配置候補の概要
- UI ハイライト用分類
- あがり候補かどうか（4人用向け）

### 8-4. 合法手の返し方
以下のどちらかでよい。

- 毎ターン計算して `gamedatas` に含める
- 必要時に計算して state 進入時に返す

Phase 1 では、まずは **分かりやすい方法** を優先する。

---

## 9. 自動配置・連鎖の中間データ

### 9-1. なぜ必要か
通常着手のあとに、複数段の自動配置が起きる可能性があるため、  
処理途中の情報を持てる構造が必要。

### 9-2. 持ちたい情報
- 起点となった通常着手
- 調査対象の正方形一覧
- 自動配置候補一覧
- すでに解決済みの候補
- 連鎖回数

### 9-3. 連鎖キューのイメージ
- pendingSquares
- pendingAutoPlacements
- resolvedAutoPlacements
- chainCount

### 9-4. 処理順の扱い
- 同時に複数候補が成立した場合の処理順は未確定事項
- データモデル上は、複数候補を並べて持てる形にする

---

## 10. 勝利判定データ

### 10-1. Phase 1 で必要なもの
- 各プレイヤーの remainingPieces
- winnerPlayerId

### 10-2. 将来必要になるもの
- winnerTeamId
- finishOrder
- finishedPlayers

### 10-3. 判定タイミング
- 通常着手後
- 自動配置・連鎖解決後
- 1 手全体が確定したあと

---

## 11. gamedatas に返したい形

### 11-1. 基本方針
クライアントが描画に必要な情報を、過不足なく返す。  
サーバー内部の生データを全部返す必要はない。

### 11-2. 最低限返したい内容
- variant
- boardSize
- neutralCenter
- currentPlayerId
- players
- occupiedCells または描画用 board state
- validMoves
- gamePhase 的な補助情報（必要なら）

### 11-3. players の例
各プレイヤーについて:
- id
- name
- color
- remainingPieces

### 11-4. occupiedCells の例
各コマについて:
- x
- y
- z
- color
- ownerType

### 11-5. validMoves の例
各合法手について:
- x
- y
- z

---

## 12. DB とメモリの役割分担

### 12-1. DB に置くもの
- variant
- 手番情報
- プレイヤー残りコマ数
- 盤面の永続状態
- 勝敗情報

### 12-2. 一時的にメモリで扱ってよいもの
- 今回の着手に伴う候補正方形
- 連鎖処理中のキュー
- 一時的な描画補助データ

### 12-3. 方針
- 永続的なゲーム状態は DB に乗る形にする
- 一時処理はサーバー処理中のローカル変数や配列でよい

---

## 13. Phase 1 で最初に固定してよいもの

最初は以下を固定して進めてよい。

- variant = mini
- playerCount = 2
- boardSize = 5
- piecesPerPlayer = 27

そのうえで、コード内では次のような思想を守る。

- 5 や 27 を散らしてベタ書きしすぎない
- 設定値をまとめる
- 盤面やコマ数を差し替えやすくする

---

## 14. 未確定事項

### 14-1. MOSAICミニ
- 中央中立コマの有無
- 標準 2 人用との細かな差分

### 14-2. 盤面モデル
- stack 方式と 3D 座標方式のどちらが実装しやすいか
- BGA クライアント表示にどちらが合うか

### 14-3. 自動配置同時成立時
- 処理順
- 連鎖中の通知単位
- UI 演出単位

---

## 15. 実装上の推奨

### 15-1. Phase 1 ではこれで十分
- occupiedCells をサーバーの正とする
- players.remainingPieces を持つ
- validMoves を state 進入時に計算する
- クライアントには描画しやすい整形済みデータを返す

### 15-2. 後から改善できるもの
- index 構造の最適化
- 描画用キャッシュ
- アニメーション用の差分通知
- 4人用の team 拡張

---

## 16. 備考
- この文書は初版のデータモデル案であり、最終決定ではない
- 実装着手時には、Codex が扱いやすいように具体例や補助図を追加してもよい
- まずは Phase 1 の完成を優先し、必要以上の抽象化は避ける