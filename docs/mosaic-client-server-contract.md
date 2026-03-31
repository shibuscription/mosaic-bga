# MOSAIC client-server contract メモ

## この文書について
この文書は、BGA 版 MOSAIC における **サーバー（PHP）とクライアント（Game.js）間の受け渡し仕様** を整理するための内部仕様メモです。

目的:
- `gamedatas` の shape を明確にする
- action の入力 payload を明確にする
- notification の payload を明確にする
- Codex が PHP / JS の境界を実装しやすくする

関連文書:
- `docs/mosaic-rules.md`
- `docs/mosaic-bga-spec.md`
- `docs/mosaic-data-model.md`
- `docs/mosaic-state-machine.md`

---

## 1. Phase 1 の前提

### 1-1. 対象
- MOSAICミニ
- 2人用
- 5×5
- 各プレイヤー 27 個

### 1-2. 方針
- まずは Phase 1 に必要な最小 contract を定義する
- 将来の standard / quo に拡張しやすい構造を意識する
- クライアントは描画と入力に集中し、最終判定はサーバーを正とする

---

## 2. `gamedatas` で返したい内容

### 2-1. ルート構造案
`getAllDatas` で、最低限以下を返す想定。

- `variant`
- `boardSize`
- `neutralCenter`
- `currentPlayerId`
- `players`
- `occupiedCells`
- `validMoves`
- `uiState`（必要なら）

### 2-2. `variant`
例:
- `mini`
- `standard`
- `quo`

Phase 1 では `mini` 固定でもよい。

### 2-3. `boardSize`
数値。Phase 1 では `5`。

### 2-4. `neutralCenter`
例:
- `true`
- `false`
- 未確定の場合でも最終的には boolean で返したい

### 2-5. `currentPlayerId`
現在手番のプレイヤー ID。

---

## 3. `players` の shape

### 3-1. 基本方針
BGA 標準の player 情報に加えて、MOSAIC 用の表示情報を返す。

### 3-2. 各プレイヤーに欲しい項目
- `id`
- `name`
- `color`
- `remainingPieces`
- `isCurrentPlayer`

### 3-3. 将来用項目
- `teamId`
- `finished`
- `finishOrder`

### 3-4. 例
    players: [
      {
        id: 12345,
        name: "Player A",
        color: "ff0000",
        remainingPieces: 27,
        isCurrentPlayer: true
      },
      {
        id: 67890,
        name: "Player B",
        color: "0000ff",
        remainingPieces: 27,
        isCurrentPlayer: false
      }
    ]

---

## 4. `occupiedCells` の shape

### 4-1. 基本方針
クライアントが盤面を描画できるよう、置かれているコマの一覧を返す。

### 4-2. 各要素に欲しい項目
- `x`
- `y`
- `z`
- `ownerType`
- `color`

### 4-3. `ownerType` の想定
- `player1`
- `player2`
- `neutral`
- 将来は `player3`, `player4`

### 4-4. 例
    occupiedCells: [
      { x: 2, y: 2, z: 0, ownerType: "neutral", color: "888888" },
      { x: 1, y: 2, z: 0, ownerType: "player1", color: "ff0000" },
      { x: 3, y: 2, z: 0, ownerType: "player2", color: "0000ff" }
    ]

---

## 5. `validMoves` の shape

### 5-1. 基本方針
現在手番プレイヤーが置ける候補を返す。

### 5-2. 各要素に欲しい項目
- `x`
- `y`
- `z`

### 5-3. 将来用に持てる項目
- `kind`
- `isFinishingMove`
- `previewAutoPlacementCount`

### 5-4. 例
    validMoves: [
      { x: 0, y: 0, z: 0 },
      { x: 0, y: 1, z: 0 },
      { x: 1, y: 0, z: 0 }
    ]

---

## 6. `uiState` の shape（任意）

### 6-1. 用途
クライアント表示の補助。

### 6-2. 候補
- `stateName`
- `canPlay`
- `message`

### 6-3. 例
    uiState: {
      stateName: "playerTurn",
      canPlay: true,
      message: "コマを1つ置いてください"
    }

---

## 7. action 契約

## 7-1. Phase 1 の主要 action
### `actPlacePiece`
用途:
- 現在手番プレイヤーが 1 手打つ

入力 payload:
- `x`
- `y`
- `z`

最小構成では:
- `x`
- `y`
- `z`

または、内部設計によっては:
- `moveKey`

でもよい。

### 7-2. 例
    {
      x: 2,
      y: 1,
      z: 0
    }

### 7-3. サーバー側で検証すること
- 本人手番か
- 合法手か
- 残りコマ数があるか
- その位置に通常着手できるか

### 7-4. クライアント側でやること
- 手番プレイヤーだけ送信
- 候補地点クリックで送信
- 二重送信防止

---

## 8. notification 契約

## 8-1. `piecePlaced`
用途:
- 通常着手が反映されたことを知らせる

payload:
- `playerId`
- `x`
- `y`
- `z`
- `color`
- `remainingPieces`

例:
    {
      playerId: 12345,
      x: 2,
      y: 1,
      z: 0,
      color: "ff0000",
      remainingPieces: 26
    }

---

## 8-2. `pieceAutoPlaced`
用途:
- 自動配置が起きたことを知らせる

payload:
- `x`
- `y`
- `z`
- `ownerType`
- `color`

例:
    {
      x: 2,
      y: 2,
      z: 1,
      ownerType: "player1",
      color: "ff0000"
    }

---

## 8-3. `chainResolved`
用途:
- 一手分の連鎖解決が終わったことを知らせる

payload:
- `chainCount`

例:
    {
      chainCount: 2
    }

必須ではない。  
Phase 1 では省略可能。

---

## 8-4. `gameWon`
用途:
- 勝者が決まったことを知らせる

payload:
- `winnerPlayerId`

例:
    {
      winnerPlayerId: 12345
    }

---

## 9. クライアント側の責務

### 9-1. `gamedatas` を使ってやること
- 盤面描画
- 残りコマ数表示
- 現在手番表示
- 合法手候補表示

### 9-2. action 時にやること
- 候補クリック
- `actPlacePiece` 呼び出し
- 送信中の UI ロック

### 9-3. notification 受信時にやること
- 盤面更新
- 残りコマ数更新
- 必要なら簡易演出
- 勝利表示

---

## 10. サーバー側の責務

### 10-1. `getAllDatas`
- 現在の盤面状態を返す
- プレイヤー情報を返す
- 合法手候補を返す

### 10-2. `actPlacePiece`
- 入力検証
- 通常着手反映
- 残りコマ数更新
- 状態遷移

### 10-3. state 解決
- 自動配置
- 連鎖
- 終局判定

### 10-4. notification 発行
- 通常着手
- 自動配置
- 勝利

---

## 11. Phase 1 の最小 contract
Phase 1 の最小構成では、これだけあればよい。

### `gamedatas`
- `boardSize`
- `currentPlayerId`
- `players`
- `occupiedCells`
- `validMoves`

### action
- `actPlacePiece`

### notification
- `piecePlaced`
- `pieceAutoPlaced`
- `gameWon`

---

## 12. 将来拡張時の追加候補

### standard 対応時
- `variant`
- `neutralCenter`
- 7×7 用の盤面表示補助

### quo 対応時
- `teamId`
- `finished`
- `winnerTeamId`
- `playerFinished`
- `chooseFinalPlacement` 用 payload

---

## 13. 未確定事項
- MOSAICミニの中立コマ有無
- `validMoves` に z が必要かどうか
- 連鎖通知を細かく分けるかどうか
- ownerType と color の役割分担

---

## 14. 備考
- この文書は contract の初版整理であり、最終形ではない
- 実装開始時には、Codex が扱いやすいように具体フィールド名を微調整してよい
- ただし、サーバー正・クライアント従の方針は崩さない