# 環境とツール参照

## 目的

この文書は、BGA Studio 開発まわりの**環境構築・ツール選定・ビルド運用**を、日本語で整理した内部向け資料です。

主に、

- どんな開発環境が実用的か
- TypeScript / SCSS をどう使うか
- build / watch / upload をどう考えるか
- 公式情報と community 情報をどう分けるか

を扱います。

---

## この文書の位置づけ

これはゲームルールの資料ではなく、**作業しやすい開発土台**の整理です。

BGA 開発では、コードそのもの以上に、

- Studio への反映方法
- ローカルでの編集体験
- 型情報
- build の明確さ
- 引き継ぎやすさ

が生産性に強く効きます。

---

## 1. 基本構成

実務的には、次の層で考えると分かりやすいです。

1. Studio アカウントとプロジェクト
2. ローカル作業フォルダ
3. Studio への同期手段
4. Studio 外のバージョン管理
5. 必要なら frontend build
6. 必要なら typing 強化

Studio だけで完結させるというより、**Studio を含むローカル開発環境**として考えるのが自然です。

---

## 2. 同期の考え方

BGA では、ローカルで編集して Studio へ反映する流れが基本です。

方法は色々ありますが、実務的には

- SFTP 系同期
- 自動アップロード
- 必要ならコマンドライン転送

が主になります。

TypeScript / SCSS を使う場合は、**生成された JS/CSS だけを適切に同期する**意識が大事です。

---

## 3. VSCode 前提の考え方

Studio docs には VSCode ベースの案内があります。

必ずしも VSCode 必須ではないですが、考え方としては、

- 編集
- build
- upload
- terminal
- 補完

が一箇所にまとまるのが便利です。

---

## 4. TypeScript / SCSS の位置づけ

現行 docs の `Using Typescript and Scss` は、

- TS を書く
- SCSS を書く
- JS/CSS を自動生成する
- BGA は生成された JS/CSS を使う

という流れです。

これは Guidelines の

- source と build の両方を置く
- BGA が直接使うのは JS/CSS

という考え方とも一致しています。

---

## 5. よくある構成

よくある形は次のような感じです。

- `src/` に TS / SCSS
- `modules/js/Game.js` に build 出力
- `yourgamename.css` に build 出力
- `package.json`
- `rollup.config.mjs`
- `tsconfig.json`

この形だと source と build の役割分担が見えやすいです。

---

## 6. TypeScript の利点

TypeScript は特に次の点で相性がよさそうです。

- `gamedatas` の型整理
- notification 引数の明確化
- 補完
- 分割した client code の保守
- 大きめプロジェクトのリファクタ

client 側が育つほど恩恵が出やすいです。

---

## 7. SCSS の利点

SCSS は、

- 変数管理
- 共通スタイル
- ネスト整理
- レスポンシブ分岐
- アニメーション補助

が多い UI で便利です。

見た目が複雑になるほど、素の CSS より整理しやすくなります。

---

## 8. `bga-framework.d.ts`

TS を使うなら `bga-framework.d.ts` が重要です。

- framework 側の型情報
- code completion
- 書き間違いの抑制

に効きます。

ignore 設定で誤って落とさないよう注意したほうがよいです。

---

## 9. build / watch

実務的には、

- `npm run build`
- `npm run watch`

のような build/watch 導線があるとかなり楽です。

大事なのは、

- source を書く
- 生成物が更新される
- 生成物だけが Studio 実行対象になる

という流れを明確にすることです。

---

## 10. auto-upload の考え方

watch を使うなら、アップロード対象は基本的に

- 生成された JS
- 生成された CSS

中心に絞るのが安全です。

逆に、

- `node_modules`
- editor 設定
- ローカル補助ファイル

などは同期しない前提にしておいたほうが扱いやすいです。

---

## 11. modern libs の扱い

現行 docs では、ES module 的な import と、旧来 Dojo lib の読み込みが混在しうることも示されています。

つまり実務上は、

- modern な書き方
- 旧来資産との共存
- BGA公式 libs の利用

を整理して扱う必要があります。

---

## 12. Type Safe Template

BGA Type Safe Template は community 側の仕組みで、公式サポートそのものではありません。

ただし、

- typed project を早く始められる
- 構成が整理されやすい
- 現代的な frontend 開発感覚に近い

という利点があります。

使うなら、**便利な補助線**として扱うのがよさそうです。

---

## 13. Vue について

Vue の案内もありますが、これは必須ではありません。

向いていそうなのは、

- UI がかなり複雑
- チームが Vue に慣れている
- 導入コストを飲める

ときです。

そうでなければ、TS + JS modules で十分なことも多そうです。

---

## 14. そのほか便利な道具

Studio docs には、環境面の実務的な工夫として次も出てきます。

- Studio 上の one-click start / stop
- 複数 test user 切り替え
- DB / logs への導線
- lftp のような転送ツール
- ローカル PHP CLI
- ImageMagick などの画像ツール

こうしたものは地味ですが、反復速度にかなり効きます。

---

## 15. 現行 Studio 環境の前提

Studio overview には、現時点の環境前提として

- Dojo 1.15
- PHP 8.4
- MySQL 5.7
- Font Awesome 4.7 / 6.4.0
- 利用可能 PHP extensions

が出ています。

これは、

- どの言語機能を当てにするか
- どんな依存を避けるか
- 何が素で使えるか

の前提になります。

---

## 16. 実務向けのおすすめ

新規のしっかりした BGA プロジェクトなら、だいたい次が無難です。

- ローカル git
- エディタ + 同期
- browser dev tools
- 必要なら TypeScript
- 必要なら SCSS
- source と build の両方を明示
- Studio ランタイム前提は保守的に見る

---

## 17. Codex向けの要点

Codex が環境やツールを提案するときは、

- 公式 guidance と community template を分ける
- build 生成物を明示する
- Studio 制約を壊さない
- 過剰な依存を持ち込まない
- maintainability を上げる道具として扱う

のが安全です。

---

## 18. MOSAIC向け補足

MOSAIC では特に、

- ローカル git
- TS 寄り client code
- modular rendering
- 必要なら SCSS
- Vue はたぶん必須ではない

という構成が相性よさそうです。

---

## 参照

詳細は公式の

- Studio
- Tools and tips of BGA Studio
- Using Typescript and Scss
- BGA Type Safe Template
- Using Vue
- BGA Studio Guidelines

を参照すること。