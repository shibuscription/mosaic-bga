# 実務TIPSと落とし穴参照

## 目的

この文書は、BGA 開発で早めに知っておくと助かる**実務TIPSと落とし穴**を、日本語で整理した内部向け資料です。

framework の正式説明というより、

- つまずきやすい所
- 先に知ると楽な所
- 実装は合っていても運用上困る所

を集めています。

---

## 1. なぜ別文書にするのか

BGA docs には、

- `Tutorials checklist`
- `I wish I knew this when I started`
- `Tools and tips of BGA Studio`

のような、実務知見を集めたページがあります。

これはつまり、**正式APIだけでは足りない**ということです。

---

## 2. browser cache を疑う

CSS や画像や JS が変わっていないように見えるとき、原因が browser cache であることはかなりあります。

hard refresh や dev tools での cache 無効化を先に試すと、無駄な調査が減ります。

---

## 3. browser dev tools は主力武器

BGA 開発では browser dev tools がかなり重要です。

- DOM確認
- CSS確認
- JS debug
- live editing
- `debugger;` で停止

など、frontend 系の調査ではまずここを使うのが速いです。

---

## 4. 視点切り替えは Studio 機能を活用する

別アカウントを毎回ログインし直さなくても、Studio 側には test user 視点切り替えの補助があります。

複数視点確認を重い作業だと思い込みすぎないほうがよいです。

---

## 5. `debug_...` は早めに作ると楽

`debug_` で始まる PHP メソッドは Studio 側から呼べます。

これはかなり便利で、

- 特定 state に飛ぶ
- 局面を作る
- 終盤ケースを作る
- setup を補助する

といったことができます。

---

## 6. PHP global に状態を置かない

BGA では、普通の PHP global variable に状態を持たせても、次の action まで生き続けると考えてはいけません。

永続状態は、

- DB
- framework globals
- 正式な保存領域

に置く必要があります。

これは初学者がかなり引っかかりやすい所です。

---

## 7. notification 思考を徹底する

BGA の ajax action は、普通の Web アプリの「リクエストの返り値で全部返す」感覚とは違います。

大事なのは、

- action を受ける
- server が確定する
- notification で各 client に変化を伝える

という流れです。

---

## 8. `getAllDatas()` との対応も必要

notification で表示を変えたなら、その変化は `getAllDatas()` でも再構築できる必要があります。

そうしないと、

- refresh
- reconnect
- 途中参加時の再構築

で壊れます。

---

## 9. tutorial 対応は replay 設計とつながる

Tutorials checklist では、

- replay が最後まで通ること
- replay の各 action を手作業でも再現できること
- UI 要素に comment/highlight を付けられること

が求められています。

さらに、notification の中や callback の中から `ajaxcall` / `bgaPerformAction` を programmatic に呼ぶのは危険だとされています。

---

## 10. UX が複数でも action 契約は揃える

同じ操作でも、UI 経路によって別URLや別引数になると、tutorial/replay の扱いが難しくなります。

実装上は、

- UX は複数でもよい
- でも underlying action contract は揃える

という意識が大事です。

---

## 11. UI 要素は target しやすくしておく

tutorial の highlight/comment を考えると、重要 UI 要素は

- DOM 上で存在が明確
- 個別に掴みやすい
- 過度にブラックボックス化していない

ほうがよいです。

これは debugging や保守にも役立ちます。

---

## 12. console の小技は効く

例えば、

- `gameui.GameModule` から触る
- browser console で軽く試す
- CSS をその場で変える
- `debugger;` を置く

といった小技は、反復速度をかなり上げます。

---

## 13. Project Check も活用する

Project Check は静的解析だけでなく、文言チェックや spelling review の導線としても役立ちます。

player-facing English は後から直すコストが高いので、早めに揃えておく価値があります。

---

## 14. CSS 小技も地味に大事

例えば、

- `em` 単位でスケールさせる
- dev tools で live 調整する
- selector を工夫して状態別スタイルを作る

など、framework 変更なしで改善できることも多いです。

---

## 15. Codex向けの要点

Codex が BGA 実装支援をするときは、次を意識するとよいです。

- frontend の変化が見えないときは cache を疑う
- dev tools を積極的に使う
- `debug_...` helper を惜しまない
- PHP global に状態を持たせない
- notification と `getAllDatas()` をセットで考える
- UX 経路が増えても action 契約は揃える
- UI 要素を target しやすく保つ

---

## 16. MOSAIC向け補足

MOSAIC では特に、

- 盤面更新の再構築
- edge case 局面の debug helper
- board cell の target しやすさ
- 複数 UI 導線があっても同じ action へ収束させること

が重要になりそうです。

---

## 参照

詳細は公式の

- Studio
- Tutorials checklist
- I wish I knew this when I started
- Tools and tips of BGA Studio

を参照すること。