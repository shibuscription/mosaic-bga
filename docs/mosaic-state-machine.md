# MOSAIC state machine メモ

## この文書について
この文書は、BGA 版 MOSAIC の state machine を整理するための内部仕様メモです。

目的:
- BGA の PHP state 実装時に迷わないようにする
- 各 state の責務、入力、出力、遷移先を明確にする
- Phase 1（MOSAICミニ）を最小構成で完成させる
- 将来の通常 MOSAIC / MOSAICクオ拡張に備える

関連文書:
- `docs/mosaic-rules.md`
- `docs/mosaic-bga-spec.md`
- `docs/mosaic-phase1-plan.md`

---

## 1. Phase 1 の前提

### 1-1. 対象
- MOSAICミニ
- 2人用
- 5×5
- 各プレイヤー 27 個
- 基本ルールは通常 2 人用 MOSAIC と同じ想定

### 1-2. Phase 1 の state machine 方針
- できるだけ state 数を増やしすぎない
- プレイヤー入力とサーバー解決を分離する
- 連鎖処理はサーバー側で完結させる
- クライアントは state を見て表示と入力可否を切り替える

---

## 2. Phase 1 の基本 state 一覧

### `gameSetup`
責務:
- variant 決定
- 盤面サイズ決定
- 初期盤面構築
- プレイヤーごとの残りコマ数設定
- 開始プレイヤー決定
- 最初の state へ進む

主な処理:
- `boardSize = 5`
- `piecesPerPlayer = 27`
- 盤面データ初期化
- 必要なら中央中立コマの仮設定

遷移先:
- `playerTurn`

---

### `playerTurn`
責務:
- 現在手番プレイヤーの入力を待つ
- 合法手候補をクライアントに示す
- 着手 action を受け付ける

プレイヤーに見せたいこと:
- 現在手番
- 合法手候補
- 残りコマ数

受け付ける action:
- `actPlacePiece(x, y, ...)`

遷移条件:
- 正常な着手入力を受けたら `resolvePlacement` へ

---

### `resolvePlacement`
責務:
- 着手 action をサーバー側で確定する
- 手番確認
- 合法手確認
- 残りコマ数確認
- 盤面へ通常着手を反映
- 自動配置判定の起点情報を作る

主な処理:
- 入力座標を検証
- 通常着手を記録
- 残りコマ数を減らす
- `piecePlaced` notification
- 自動配置候補の探索準備

遷移先:
- 自動配置候補があるかどうかにかかわらず `resolveChains`

---

### `resolveChains`
責務:
- 自動配置と連鎖を最後まで解決する
- 必要な notification を飛ばす
- 一手の結果を確定させる

主な処理:
1. 新たに成立した最小正方形を調べる
2. 自動配置条件を満たす箇所を列挙する
3. 自動配置を 1 回分または規定順で反映する
4. `pieceAutoPlaced` notification
5. 新たな候補が出たら再度評価する
6. 候補がなくなったら終了

遷移先:
- `checkEnd`

備考:
- Phase 1 では、連鎖処理順はサーバー側で固定ルールとして決める
- クライアントは確定結果を notification で受け取るだけにする

---

### `checkEnd`
責務:
- 勝利条件を判定する
- まだ続行するかゲーム終了か決める

主な処理:
- いずれかのプレイヤーの残りコマ数が 0 か確認
- 勝者がいればゲーム終了処理
- そうでなければ次プレイヤーへ進行

遷移先:
- 勝者あり → `gameEnd`
- 勝者なし → `nextPlayer`

---

### `nextPlayer`
責務:
- 次の手番プレイヤーを決める
- 次手番の state へ渡す

主な処理:
- 2人用なので、相手プレイヤーへ切り替える
- 必要なターン情報更新

遷移先:
- `playerTurn`

---

### `gameEnd`
責務:
- 勝者を確定する
- BGA のゲーム終了状態に入る

主な処理:
- 勝者設定
- スコアまたは勝敗情報の確定
- `gameWon` notification
- 終局ログ出力

遷移先:
- なし

---

## 3. 遷移図（簡易）

    gameSetup
      -> playerTurn
      -> resolvePlacement
      -> resolveChains
      -> checkEnd
         -> gameEnd
         -> nextPlayer
            -> playerTurn

---

## 4. 各 state の責務分離

### 4-1. `playerTurn` に入れないこと
以下は `playerTurn` に持ち込まない。

- 着手の最終確定
- 勝利判定
- 連鎖処理
- 自動配置の確定

これらはサーバー側解決 state で行う。

### 4-2. `resolvePlacement` の役割
ここは「通常着手を 1 手反映する」ことに集中する。  
連鎖をここで完結させず、次の `resolveChains` に明確に分ける。

### 4-3. `resolveChains` の役割
MOSAIC の本体ロジック。  
1 手の副作用をすべてここで解決する。

### 4-4. `checkEnd` の役割
終局判定だけに集中する。  
「次の手番へ行くか」「終わるか」の分岐点として置く。

---

## 5. action と state の対応

### `actPlacePiece`
呼び出し可能 state:
- `playerTurn`

入力:
- x
- y
- 必要なら z または target 情報

サーバー側でやること:
- 本人手番確認
- 合法手確認
- 着手データの一時保存または即時確定

次 state:
- `resolvePlacement`

---

## 6. notification と state の対応

### `piecePlaced`
発火タイミング:
- `resolvePlacement`

意味:
- プレイヤーが通常手で 1 個置いた

### `pieceAutoPlaced`
発火タイミング:
- `resolveChains`

意味:
- 自動配置で 1 個置かれた

### `chainResolved`
発火タイミング:
- `resolveChains` 終了時（必要なら）

意味:
- その一手の連鎖処理が完了した

### `gameWon`
発火タイミング:
- `gameEnd`

意味:
- 勝利確定

---

## 7. Phase 1 での最小実装優先順位

### 優先度 A
- `gameSetup`
- `playerTurn`
- `resolvePlacement`
- `checkEnd`
- `nextPlayer`
- `gameEnd`

まずは「通常着手だけで動く骨組み」を通す。

### 優先度 B
- `resolveChains`

次に自動配置・連鎖を入れる。

### 優先度 C
- `chainResolved` などの見栄え改善用 notification

最後に調整する。

---

## 8. 実装時の注意点

### 8-1. state を増やしすぎない
BGA では state を細かく分けすぎると、初期実装が重くなる。  
Phase 1 は最小でよい。

### 8-2. クライアントは正としない
- 合法手の見た目はクライアントで出してよい
- ただし最終判定は必ずサーバー側で行う

### 8-3. 連鎖はサーバーで完結
- 途中をクライアント入力にしない
- 再現可能な固定順序で解決する

### 8-4. 将来拡張を意識する
4人用では以下の追加が必要になる可能性がある。
- 上がったプレイヤーを飛ばす
- チーム勝利判定
- 特殊な最終着手選択 state

---

## 9. 将来の拡張 state 候補

### `chooseFinalPlacement`
用途:
- 4人用で最後の 1 個をどこに置いて上がるかを選ぶ必要がある場合

### `skipFinishedPlayers`
用途:
- 4人用で上がったプレイヤーを除外しながら次手番決定する場合

### `checkTeamEnd`
用途:
- 4人用のチーム勝利条件を評価する場合

---

## 10. Phase 1 の完成判定（state machine 観点）
以下が満たされれば、state machine として Phase 1 は成立。

- `gameSetup` から開始できる
- `playerTurn` で手番プレイヤーが 1 手選べる
- `resolvePlacement` で通常着手が反映される
- `resolveChains` で自動配置と連鎖が解決される
- `checkEnd` で終了判定できる
- 終了しなければ `nextPlayer` を経て再び `playerTurn` に戻る
- 勝利時は `gameEnd` へ遷移する

---

## 11. 未確定事項
- MOSAICミニの中立コマ有無
- 自動配置が複数同時成立した場合の処理順
- 連鎖を 1 個ずつ notification するか、まとめて処理するか
- クライアント描画に最適な盤面モデル

---

## 12. 備考
- この文書は BGA 実装の state 設計用メモであり、公式ルール説明の代替ではない
- 詳細ルールは `docs/mosaic-rules.md` を参照する
- 実装時には、この文書をもとに `modules/php/States/...` を具体化していく