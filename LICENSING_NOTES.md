# Licensing Notes — Role Engine Reference

最終更新: 2026/11/30

このドキュメントは、本リポジトリのライセンス適用根拠を説明するものです。
法的効力を持つライセンス条文は `LICENSE`（CC BY-NC-SA 4.0）を参照してください。

---

## 本リポジトリの構成とライセンスの対象

本リポジトリの内容物は「実装コードそのものではなく、設計パターンを解説した
文書」です。対象となる著作物は、性質の異なる2層に分かれます。

### 1. 文書そのもの（本文・章立て・説明・表現） → CC BY-NC-SA 4.0

`ARCHITECTURE_PATTERNS.md`・`ARCHITECTURE_PATTERNS.en.md`に記載された文章表現は、
通常の著作物として著作権の対象になります。これらの文章を引用・転載・翻訳・
再配布する場合は、`LICENSE`に記載のCC BY-NC-SA 4.0の条件
（表示 - 非営利 - 継承）に従ってください。

### 2. 設計パターン・アイデアそのもの → 実質MIT相当（そもそも著作権の保護対象外）

本リポジトリが解説する設計パターン（Role Engine Coordinator/Registryパターン、
共有サービス層の注入粒度、横断機能の分離、多段階圧縮戦略、メッセージ送信順序と
プロンプトキャッシュの整合性、等）は「アイデア・設計思想」そのものであり、
著作権法上の保護対象外です（アイデアと表現を区別する、著作権法の基本原則
「アイデア・表現二分論」による）。したがって、これらのパターンをあなた自身の
実装コードへ反映・応用することは、そもそも著作権的に自由であり、本リポジトリ
では分かりやすさのためにこれを**MITライセンス相当**として明記しています。
出典表示の義務もありません。

> 要するに：「この設計の考え方を自分のプロダクトに取り入れる」のは自由。
> 「このリポジトリの文章そのものをコピーして別の場所に載せる」場合は
> CC BY-NC-SA 4.0の条件に従う必要がある。

---

## 著作者表記

- 著作者名: 志賀高史（Takashi Shiga）
- 連絡先: shigatakashi.cw@gmail.com

表示（BY）条件を満たす際は、上記の著作者名および本リポジトリへのURL・リンクを
明記してください。

---

## このリポジトリの性質に関する補足

- 本リポジトリは、ある本番プロダクトのアーキテクチャから、再利用可能な
  設計パターンのみを抽出・一般化して新規に書き起こしたものです。
- 実際のプロダクトのコード・ファイルパス・固有の機能名（役割名等）は
  一切含まれません。
- 特定プロダクトの実装仕様書ではなく、一般的な参考資料として公開しています。

---

## 関連ドキュメント

- `LICENSE` — CC BY-NC-SA 4.0 ライセンス条文・英語（正本）
- `LICENSE.ja.md` — 同条文・Creative Commons公式日本語訳
  （参考訳ではなく、CC自身の翻訳プログラムによる公式訳。解釈に齟齬が
  生じた場合は`LICENSE`の英語原文を優先）
- `README.md` — リポジトリの概要・目次

---
---

# Licensing Notes — Role Engine Reference (English)

*Last updated: 2026/11/30*

This document explains the licensing basis for this repository. The
legally binding license text is in `LICENSE` (CC BY-NC-SA 4.0).

---

## What This Repository Contains, and What the License Covers

This repository's content is documentation explaining design patterns,
not implementation code itself. The copyrightable material here splits
into two layers with different natures:

### 1. The documents themselves (text, structure, wording) → CC BY-NC-SA 4.0

The written text in `ARCHITECTURE_PATTERNS.md` and
`ARCHITECTURE_PATTERNS.en.md` is ordinary copyrightable expression.
Quoting, reproducing, translating, or redistributing this text must
comply with the CC BY-NC-SA 4.0 terms in `LICENSE` (Attribution,
NonCommercial, ShareAlike).

### 2. The design patterns / ideas themselves → effectively MIT-equivalent (not copyrightable to begin with)

The design patterns described in this repository (the Role Engine
Coordinator/Registry pattern, shared-service injection granularity,
separating cross-cutting features from role dispatch, the multi-tier
compression strategy, message ordering for prompt-cache consistency,
etc.) are ideas and design concepts, which are not protectable under
copyright law (the idea-expression dichotomy, a foundational principle of
copyright law). Applying these patterns in your own implementation code
is therefore already free under copyright law regardless of any license
notice; we state this explicitly as **MIT-equivalent** for clarity, with
no attribution requirement.

> In short: adopting these design ideas in your own product is free to
> do. Copying the text of this repository itself onto another page
> requires complying with CC BY-NC-SA 4.0.

---

## Attribution Details

- Author name: Takashi Shiga (志賀高史)
- Contact: shigatakashi.cw@gmail.com

When satisfying the Attribution (BY) condition, please credit the above
author name and link back to this repository.

---

## A Note on This Repository's Nature

- This repository was newly written by extracting and generalizing only
  the reusable design patterns from a specific production product's
  architecture.
- It contains no actual product code, file paths, or product-specific
  feature names (e.g. persona/role names).
- It is published as a general reference resource, not as a specification
  for any specific product.

---

## Related Documents

- `LICENSE` — CC BY-NC-SA 4.0 license text, English (canonical)
- `LICENSE.ja.md` — The same text, official Japanese translation published
  by Creative Commons itself (not an unofficial reference translation; if
  any discrepancy arises, the English text in `LICENSE` governs)
- `README.md` — Repository overview and table of contents
