# modern stack 選択肢参照

## 目的

この文書は、BGA project で使える**modern frontend stack の選択肢**を、日本語で整理した内部向け資料です。

主に、

- 素の modern JS modules
- TypeScript + SCSS
- Type Safe Template
- Vue

の位置づけを整理します。

---

## 1. なぜ分けるのか

今の BGA は、古い Dojo 前提の資料だけではなく、かなり modern な frontend の道も見えてきています。

ただし、

- どこまでが比較的公式寄りか
- どこからが community / optional か
- 本当にそこまで要るか

は分けて考えたほうがよいです。

---

## 2. 素の modern JS modules

一番無難な modern path は、

- 現行 `Game.js`
- ES modules
- 必要に応じた helper 分割
- 追加ツールは最小限

です。

これは、

- UI がそこまで巨大ではない
- 公式 docs から大きく離れたくない
- setup を軽くしたい

ときに向きます。

---

## 3. TypeScript + SCSS

これはかなり実務的な modern path です。

向いているのは、

- client code が育ちそう
- `gamedatas` や notification を型で整理したい
- CSS が複雑化しそう
- modular に保ちたい

場合です。

新しすぎず、でも整理しやすい、というバランスがあります。

---

## 4. Type Safe Template

Type Safe Template は community 寄りの、より強い型付き scaffolding です。

向いているのは、

- 最初から型を強くしたい
- scaffolding を早く整えたい
- team がその手の構成に慣れている

場合です。

ただし、公式そのものではないので、過信せず補助線として扱うのがよいです。

---

## 5. Vue

Vue はさらに一段強い選択肢です。

向いているのは、

- UI がかなり複雑
- team が Vue に慣れている
- framework 化の恩恵が大きい

場合です。

逆に、

- UI が比較的シンプル
- docs との距離を近くしたい
- 将来の引き継ぎを軽くしたい

なら、やや重いかもしれません。

---

## 6. 選ぶ順番のおすすめ

実務的には、次の順で考えるとバランスがよいです。

1. plain modern JS modules
2. TypeScript + SCSS
3. Type Safe Template
4. Vue は本当に必要なら

つまり、必要に応じて少しずつ重くする感じです。

---

## 7. トレードオフ

### 軽い stack
良い点:
- 公式資料に近い
- build が軽い
- 引き継ぎしやすい

注意点:
- 型安全は弱め
- client code が大きいと整理しづらい

### 重い stack
良い点:
- 型や構造が強い
- 大きい UI に向く
- モジュール整理しやすい

注意点:
- build / 設定が増える
- 学習コストが上がる
- 公式例と少し離れやすい

---

## 8. Codex向けの要点

Codex が stack を提案するときは、

- UI は本当にどれだけ複雑か
- 将来どれくらい client code が育つか
- 引き継ぎ側がどこまで許容できるか
- speed 重視か maintainability 重視か
- 公式寄りか community 寄りか

を先に見るとよいです。

---

## 9. MOSAIC向け補足

MOSAIC では今のところ、

- plain modern JS modules
または
- TypeScript + SCSS

が一番自然そうです。

Vue は必須ではなさそうで、Type Safe Template はチームの好み次第、という印象です。

---

## 参照

詳細は公式/関連資料の

- Studio
- Using Typescript and Scss
- BGA Type Safe Template
- Using Vue
- BGA Studio Guidelines

を参照すること。