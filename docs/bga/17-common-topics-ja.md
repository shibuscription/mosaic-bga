# 共通トピック参照

## 目的

この文書は、Board Game Arena（BGA）Studio における**横断的な共通知識**を、Codexや人間が参照しやすい形で整理した内部向け資料です。

server side / client side / workflow といった個別領域ではなく、プロジェクト全体に繰り返し効いてくるテーマをまとめています。

これは公式Wikiの逐語訳ではなく、実装判断のための構造化された要約です。

---

## 対象範囲

この文書では主に以下を扱います。

- translations
- replay
- compatibility
- mobile-awareness
- legacy から modern への migration の考え方
- 世代混在しているBGA資料の読み方

これは、現在の一連の BGA 参照Markdown の最後に置く、横断テーマ整理の位置づけです。

---

## これらが「共通トピック」である理由

BGA Studio のトップページでは、次が **Guides for Common Topics** として並んでいます。

- `Translations`
- `Game Replay`
- `Mobile Users`
- `Compatibility`

さらに user-guide 側には別途 **BGA Studio Migration Guide** もあります。つまりこれらは、

- 特定ファイルだけの話ではなく
- プロジェクト全体に繰り返し効くもの

として整理されていると考えてよいです。 ([Studio](https://en.doc.boardgamearena.com/Studio))

---

## 1. なぜ横断テーマとして扱うのか

これらは一つの層に閉じません。

例えば、

- translations は notification / UI文言 / ログに効く
- replay は server notification と client rendering に効く
- compatibility は JS/CSS/build 方針に効く
- mobile-awareness は interaction 設計や密度設計に効く
- migration は file structure や API の読み方に効く

というように、設計全体へ影響します。 ([Studio](https://en.doc.boardgamearena.com/Studio))

### 実務上の解釈

これらは後付けの仕上げではなく、**初期の設計条件**として持っておくほうが安全です。

---

## 2. Translations

## 2.1 基本モデル

Translations ページは、BGA translation で最も重要なこととして、

- localization は **client side** で行われる
- ゲームは **English** で開発すべき

と説明しています。つまり英語の source string を送り、各プレイヤー側でそれぞれの言語へ表示が解決されるモデルです。 ([Translations](https://en.doc.boardgamearena.com/Translations))

### 実務上の解釈

BGA の翻訳は、

- server が最終文字列を各人向けに作る

のではなく、

- 英語 source string を基準にして
- 各 client 側で最終表示が決まる

という考え方です。

これは notifications や logs にも効いてきます。 ([Translations](https://en.doc.boardgamearena.com/Translations))

## 2.2 文言作成のルール

Translations ページでは、具体的に次のような方針が挙げられています。

- 同じ意味なら同じ文を再利用する
- 文脈がないと意味が分からない短い文字列を避ける
- 不自然な分割をしない
- 現在形を使う
- gender-specific wording を避ける
- singular “their” を避ける

これは単なる言い回しの好みではなく、翻訳負荷や保守性に関わります。 ([Translations](https://en.doc.boardgamearena.com/Translations))

### Codex向けの判断

文言を作るときは、

- 安定した英語表現にする
- 似たものを乱立させない
- 文脈なしでも意味が分かるようにする

のが大事です。

## 2.3 公開後にも効く話

公開後に translation 対象の文字列を変えると、既に蓄積されたコミュニティ翻訳が失われる可能性があります。これは post-release 系の注意ともつながっています。 ([Translations](https://en.doc.boardgamearena.com/Translations), [Post-release phase](https://en.doc.boardgamearena.com/Post-release_phase))

### 実務上の解釈

translation-friendly に書くことは、単に翻訳者に優しいだけではなく、**将来の運用コストを下げること**でもあります。

---

## 3. Replay

## 3.1 replay は framework 管理

Game Replay ページでは、replay は framework が管理しており、開発者が特別な replay ロジックを書く必要はないとされています。ただし例外として、client interface の更新は framework notification system を通じて行うべきで、`ajaxcall` callback や `bgaPerformAction` の promise に依存すべきではないと明言されています。 ([Game Replay](https://en.doc.boardgamearena.com/Game_replay))

## 3.2 replay の仕組み

同ページでは replay の仕組みとして、

- ゲーム開始時点の static files を保存
- browser に送った notifications を保存
- replay 時にはその static files を読み込み、notifications を再送する

と説明していて、「exact recording」に近いものだとしています。 ([Game Replay](https://en.doc.boardgamearena.com/Game_replay))

### 実務上の解釈

replay を壊さない設計とは、

- 目に見える変化が notifications で表現される
- client は notification を受けて描画する
- ローカルな callback だけで成立する更新に依存しない

ということです。

## 3.3 preview video の話

Game Replay ページでは、preview video は `target=video` 付きで生成され、一部の popup などはその文脈では隠したほうがよいとされています。 ([Game Replay](https://en.doc.boardgamearena.com/Game_replay))

### 実務上の解釈

これは core gameplay ではないですが、後半の polish では知っておくと便利です。

---

## 4. Compatibility

## 4.1 広いブラウザ互換の前提

Compatibility ページでは、BGA 本体が Safari / Firefox / Chrome / Edge / Internet Explorer 11 などで動くことを意識しており、ゲーム側も同様の互換性目標に合わせるよう勧めています。また必要に応じて Babel などで JavaScript 互換性を確保することも推奨しています。 ([Compatibility](https://en.doc.boardgamearena.com/Compatibility))

### 実務上の解釈

つまり BGA は、

- 最新の Chromium だけ見ればよい

という前提ではありません。

そのため、次に影響します。

- JS 構文選び
- build / transpile 方針
- CSS 機能の前提
- テスト対象ブラウザ
- mobile browser への注意

## 4.2 だからといって古さだけを優先するわけではない

Compatibility の趣旨は、「新しい技術を使うな」ではなく、「BGA の target 環境を意識して使え」というものです。 ([Compatibility](https://en.doc.boardgamearena.com/Compatibility))

### Codex向けの判断

提案時には、

- transpile 前提で安全か
- 新しすぎる feature に依存しすぎていないか
- compatibility を壊さないか

を見るとよいです。

---

## 5. Mobile-awareness

## 5.1 なぜ共通トピックなのか

Studio トップでは **Mobile Users** が common topics に入っていて、さらに framework reference 側でも “Your game mobile version” が client-side 項目にあります。つまり mobile は単なる CSS 微調整ではなく、BGA が最初から想定している設計テーマです。 ([Studio](https://en.doc.boardgamearena.com/Studio))

## 5.2 実務上の意味

mobile を考えると、例えば次の判断が変わります。

- drag 操作は本当に妥当か
- board と side panel の密度は適切か
- hover 前提にしてよいか
- action button は押しやすいか
- label/tooltips は読めるか
- scaling / panning / reflow のどれが向くか

これは Guidelines や pre-release checklist の UI / mobile testing の話とも整合します。 ([Studio](https://en.doc.boardgamearena.com/Studio), [Pre-release checklist](https://en.doc.boardgamearena.com/Pre-release_checklist))

### Codex向けの判断

mobile 対応は最後に CSS を足すだけではなく、**interaction 設計そのものに影響する**と考えるのが自然です。

---

## 6. Migration と世代混在ドキュメント

## 6.1 なぜ migration が共通テーマなのか

現在の BGA 資料は世代が混ざっています。

例えば Studio トップには今でも、

- `states.inc.php`
- `material.inc.php`
- `.view.php`
- `.tpl`
- `X.action.php`

などが並んでいます。 ([Studio](https://en.doc.boardgamearena.com/Studio))

一方で Migration Guide は、framework の大きな刷新を説明しています。 ([BGA Studio Migration Guide](https://en.doc.boardgamearena.com/BGA_Studio_Migration_Guide))

つまり、同じ BGA ドキュメント空間の中に、

- legacy の読み方が必要な情報
- modern を前提にした新しい情報

が同居しています。

## 6.2 Migration Guide の重要ポイント

Migration Guide では、特に次の対応関係が重要です。

- `gameoptions.inc.php` -> `gameoptions.json` + `gamepreferences.json`
- `<gamename>.game.php` -> `modules/php/Game.php`
- `<gamename>.action.php` -> remove
- `<gamename>.view.php` / `<gamename>_<gamename>.tpl` -> remove
- `stats.inc.php` -> `stats.json`
- `states.inc.php` -> `modules/php/States`
- `material.inc.php` -> optional
- `<gamename>.js` -> `modules/js/Game.js`

また、`gameinfos.inc.php` には `exception_on_warning` を追加できることも案内されています。 ([BGA Studio Migration Guide](https://en.doc.boardgamearena.com/BGA_Studio_Migration_Guide))

### 実務上の解釈

これはかなり重要で、BGA のサンプルや資料を読むときに、

- いま見ているのは現行主流なのか
- 旧来コードの解釈資料なのか

を意識しないと、世代の違う要素を混ぜてしまいやすいです。

## 6.3 世代を雑に混ぜない

起こりがちな事故は、

- 古い file structure
- 新しい API
- migration 中の前提

を無自覚に混ぜてしまうことです。

### Codex向けの判断

迷ったら、

- 新規開発では current walkthrough / migration guide を優先
- legacy ページは旧コード読解用とみなす
- その提案が modern / legacy / migration のどれ前提かを明示する

のが安全です。

---

## 7. BGA ドキュメントの読み方

BGA 資料は量も多く、しかも世代が混ざっています。  
そのため、読む順も工夫したほうがよいです。

### 新規開発向けのおすすめ順

1. Studio overview
2. Complete Walkthrough
3. Migration Guide
4. 必要に応じて file/component reference
5. 共通トピック系ページ

この順なら、最初に legacy に引っ張られにくいです。 ([Studio](https://en.doc.boardgamearena.com/Studio), [BGA Studio Migration Guide](https://en.doc.boardgamearena.com/BGA_Studio_Migration_Guide))

### 実務上の解釈

BGA 資料は矛盾しているというより、**層が重なっている**感じです。  
どの層を今のプロジェクトの基準にするかが大事です。

---

## 8. これらの共通トピックは相互に関係する

### 8.1 Translations と release
安定した英語文言は translator に優しいだけでなく、公開後の翻訳リセットを減らします。 ([Translations](https://en.doc.boardgamearena.com/Translations), [Post-release phase](https://en.doc.boardgamearena.com/Post-release_phase))

### 8.2 Replay と notifications
replay-safe にするには notification-driven な client 更新が必要です。 ([Game Replay](https://en.doc.boardgamearena.com/Game_replay))

### 8.3 Compatibility と build
互換性要件は transpile 前提や JS/CSS の選び方に影響します。 ([Compatibility](https://en.doc.boardgamearena.com/Compatibility))

### 8.4 Mobile と interaction
touch 制約は drag / hover / 密度の設計に直接効きます。 ([Studio](https://en.doc.boardgamearena.com/Studio), [Pre-release checklist](https://en.doc.boardgamearena.com/Pre-release_checklist))

### 8.5 Migration と architecture
framework 世代の理解は file layout, options, actions, client/server 構成にまで影響します。 ([BGA Studio Migration Guide](https://en.doc.boardgamearena.com/BGA_Studio_Migration_Guide))

---

## 9. Codex向けの共通指針

Codex が BGA 開発を支援するときは、次を意識するとよいです。

### 9.1 英語 source string を丁寧に扱う
文言は使い捨てではなく、translation cost を持つ資産と考える。 ([Translations](https://en.doc.boardgamearena.com/Translations))

### 9.2 replay を壊さないよう通知中心で考える
visible change は notification 経由で client が更新できるようにする。 ([Game Replay](https://en.doc.boardgamearena.com/Game_replay))

### 9.3 compatibility を技術選定に通す
最新ブラウザだけ前提の提案を避ける。 ([Compatibility](https://en.doc.boardgamearena.com/Compatibility))

### 9.4 mobile を interaction 設計に入れる
小画面・touch 前提で危ないUIを早めに避ける。 ([Studio](https://en.doc.boardgamearena.com/Studio), [Pre-release checklist](https://en.doc.boardgamearena.com/Pre-release_checklist))

### 9.5 framework 世代を最初に確認する
modern / legacy / migration のどれ前提かを見極める。 ([BGA Studio Migration Guide](https://en.doc.boardgamearena.com/BGA_Studio_Migration_Guide))

### 9.6 Studio overview を地図として使う
Studio ページは、framework / components / workflow / common topics の位置関係を把握する索引として役立つ。 ([Studio](https://en.doc.boardgamearena.com/Studio))

---

## 10. MOSAIC向け補足

MOSAIC を BGA に載せる文脈では、特に次が重要そうです。

- logs / prompts / tooltips が増えるなら translation discipline が効く
- 盤面の変化履歴が重要なので replay-safe 設計が重要
- board 表示や interaction は compatibility / mobile-awareness の影響を強く受ける
- 今の BGA 資料は旧新混在なので、migration 意識がかなり重要

これは現行BGA文書を踏まえたプロジェクト解釈であり、公式文言そのものではありません。

---

## 11. Codex向け確認チェックリスト

BGA 実装判断を固める前に、次を確認すること。

- 英語文言は安定していて translation-friendly か
- replay は notifications だけで再現できるか
- BGA の browser 互換性期待に合っているか
- mobile / touch でも成立するか
- いま参照しているのは modern か legacy か
- framework 世代を無自覚に混ぜていないか

曖昧なら、該当する common-topic ページを先に確認する。

---

## 参考

この要約で主に参照したBGAページ:

- Studio
- Translations
- Game Replay
- Compatibility
- BGA Studio Migration Guide
- Pre-release checklist
- Post-release phase

正確なAPIや最新の運用ルールは、公式BGAドキュメントを参照すること。