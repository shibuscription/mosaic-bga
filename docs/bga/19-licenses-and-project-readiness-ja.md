# ライセンスとプロジェクト準備性参照

## 目的

この文書は、BGA Studio における**ライセンス面と、実プロジェクトとして進める準備があるか**を、日本語で整理した内部向け資料です。

主に、

- 何が「公開可能な案件」なのか
- available licenses をどう見るか
- 既に誰かが作っていないか
- publisher/designer との関係をいつ重視すべきか

を扱います。

---

## 1. BGA におけるライセンスとは

public domain でないゲームは、BGA がそのオンライン適応を公開・運用するための許諾が必要です。

つまり、ライセンスは

- 「作ってみることができるか」
ではなく
- 「最終的に BGA 上で公開できるか」

を決める重要条件です。

---

## 2. まず確認すべき2つ

実プロジェクトとして進める前に、少なくとも次を見ます。

- そのゲームは BGA 上でライセンス済み／ライセンス取得可能か
- 既に別の開発者が進めていないか

この2つは別問題なので、両方確認したほうが安全です。

---

## 3. ライセンスなしでも Studio では始められる

BGA は、available licenses に無いゲームでも Studio 上でプロジェクトを始めること自体は許しています。

ただし、公開申請時点で proper license が無ければ review で reject されます。

つまり、

- 試作はできる
- 公開は保証されない

ということです。

---

## 4. public domain は例外

public domain のゲームは、ライセンス面の大きな壁が比較的小さいです。

ただし当然、

- 品質
- UI
- review-ready
- release-ready

といった別の基準は残ります。

---

## 5. publisher/designer との関係は早めに重視する

ライセンス資料では、publisher/designer との contact を早めに取ることが勧められています。

理由は、

- 一度ライセンスがあっても今も有効か確認したい
- asset の準備状況を確認したい
- Alpha 以降で publisher support が必要になる

からです。

つまり、権利面は書類上の話だけでなく、**関係性の話**でもあります。

---

## 6. asset 準備も readiness の一部

available licenses に載っているゲームでも、画像素材がすぐ揃うとは限りません。

そのため、早めに

- image files をもらえるか
- BGA 側に既にあるか
- publisher に改めて依頼が必要か

を確認するのが大事です。

---

## 7. 同じ publisher に複数同時要求しない前提

ライセンス資料では、一般に同一 publisher へ同時に複数ゲームを要求しない方針が示されています。

このため、「同じ publisher の別ゲームをやりたい」は、技術だけでなく順番の問題にもなります。

---

## 8. prototype / unpublished game の注意

prototype や未出版ゲームも Studio 上で作れますが、BGA docs はかなり慎重です。

特に、

- もうすぐ出版予定
- デザインが本当に固まっている
- 大人数テストで微調整したい

といった条件がないと、あまり向かないとされています。

さらに、買えないゲームは private alpha を超えにくい、という注意もあります。

---

## 9. 人気ゲームほど難しいことがある

もし有名ゲームが available licenses に無いなら、

- BGA が既に交渉済みで難しかった
- 事情があって扱えない

可能性が高いと考えたほうが安全です。

「有名だからいけそう」ではなく、「有名だから難しいかも」と見るほうが現実的です。

---

## 10. 実装前に確認したいこと

実装へ大きく踏み込む前に、次を確認すると整理しやすいです。

- public domain か、すでに licensed か
- 別開発者の project が進んでいないか
- publisher/designer との関係は良好か
- 必要 asset は揃いそうか
- private な試作止まりで終わらないか
- 初BGA案件なら、もっと素直な案件のほうが良くないか

---

## 11. Codex向けの要点

Codex が project readiness を考えるときは、

- ライセンスを hard constraint として扱う
- 試作可能性と公開可能性を分ける
- publisher/designer coordination を早期リスクとして出す
- asset 準備も readiness に含める
- 出口が弱い案件へ過剰投資しない

のが安全です。

---

## 12. MOSAIC向け補足

MOSAIC では、このテーマは特に重要です。

publisher/designer 側との関係がクリアなら、技術計画も Alpha/Beta を見据えて進めやすいです。

逆にそこが曖昧なら、技術的には作れても、公開前提の計画としては慎重に扱うべきです。

---

## 参照

詳細は公式の

- Studio
- BGA Game licenses
- BGA game Lifecycle
- Pre-release checklist

を参照すること。