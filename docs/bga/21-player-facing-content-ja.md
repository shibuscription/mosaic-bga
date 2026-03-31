# プレイヤー向け内容参照

## 目的

この文書は、BGA における**プレイヤー向けヘルプ・ルール説明・補足情報**を、日本語で整理した内部向け資料です。

主に、

- game page に何を置くとよいか
- UI 文言と何が違うか
- tutorial や tooltip とどうつながるか
- 公開後どう保守するか

を扱います。

---

## 1. なぜ必要か

Studio overview では `Player Resources` が game development process の中にあり、「game page に player help / rules を追加する」ものとして扱われています。

つまり、プレイヤー向け説明は**任意の飾り**ではなく、実装の一部と考えてよさそうです。

---

## 2. UI 文言とは別物

プレイヤー向け内容は、少なくとも次と分けて考えると整理しやすいです。

1. ライブ UI の短い文言
2. notifications / log 文言
3. ルール説明やヘルプのまとまった内容

全部英語 source ではあっても、役割が違います。

---

## 3. 何を書くとよいか

実務的には、例えば次が候補になります。

- 短いルール要約
- 手番の流れ
- アイコンやパネルの意味
- FAQ 的な補足
- scoring / tie-break の説明
- 誤解されやすい edge case
- 更新情報の案内

---

## 4. 単なるルール全文貼りでは足りない

BGA 上の player-facing content で特に価値があるのは、

- オンライン化で分かりにくくなる所
- UI でどう表現されるか
- 物理ゲームとの対応
- アイコンやパネルの読み方

の補足です。

つまり紙ルールをそのままなぞるだけではなく、**BGA 版として何が見え方のポイントか**を書くのが大事です。

---

## 5. tutorial との関係

Tutorials checklist を見ると、tutorial は

- replay が通る
- action が再現できる
- UI 要素に highlight/comment を付けられる

ことが前提です。

つまり player guidance には段階があります。

- game page の固定ヘルプ
- tutorial overlay
- in-game tooltip / hint

これらは別物ですが、内容がズレないほうがよいです。

---

## 6. translation との関係

プレイヤー向け内容も、英語 source を安定させる意識が大事です。

後から毎回書き換えると、

- 翻訳負担
- 保守負担
- 内容のぶれ

が増えます。

---

## 7. post-release ともつながる

公開後に、

- 同じ質問がよく出る
- アイコンが伝わらない
- 特殊ルールが誤解される

といったことが見えてきたら、player-facing content を更新したほうがよいことがあります。

つまりこれは**初回だけの仕事ではなく、運用対象**でもあります。

---

## 8. 良い内容の条件

プレイヤー向け内容は、だいたい次の性質があると使いやすいです。

- 短い
- 構造化されている
- オンライン実装に即している
- 探しやすい
- 頻繁に揺れない
- 実際の UI と一致している

---

## 9. 特に書く価値が高いもの

優先度が高いのは、例えば次です。

- BGA 上での1手番の流れ
- 合法手がどう見えるか
- 特殊ケースがどう表現されるか
- 得点や tie-break
- spectator 視点に関わること
- 分かりにくいアイコンやマーカー

---

## 10. Codex向けの要点

Codex が player-facing content を考えるときは、

- help/rules と UI microcopy を分ける
- 紙ルールだけでなく online-specific な見え方を書く
- 文言を安定させる
- tutorial / tooltip / help の整合を取る
- プレイヤーの混乱報告を設計改善のヒントとして扱う

のがよさそうです。

---

## 11. MOSAIC向け補足

MOSAIC では特に、

- 盤面構造の見方
- 合法配置候補の意味
- 終局や tie-break の読み方
- 将来 tutorial 化しやすい UI 構造

が player-facing content と相性がよさそうです。

---

## 参照

詳細は公式の

- Studio
- Player Resources
- Tutorials checklist
- Translations
- Post-release phase

を参照すること。