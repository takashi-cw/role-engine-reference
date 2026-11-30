# Role Engine Reference

**複数ペルソナ・複数モードを切り替えるチャットアプリケーションの、再利用可能な
アーキテクチャパターン集**

実際のプロダクトコード・固有の機能名・ファイルパスは一切含みません。
「こういう設計の選び方がある」という参考資料として公開しています。

---

## 概要

複数の「人格／役割（ペルソナ）」を切り替えられるチャットアプリケーションを
1つのバックエンドで提供する場合、役割ごとに生成ロジック・会話圧縮・検索要否・
補助機能が微妙に（時には大きく）異なる。これらを1つの巨大な分岐へ詰め込まず、
どう構造化するかを、ある本番プロダクトの実装から抽出・一般化してまとめている。

## 収録内容

| ファイル | 内容 |
|---|---|
| [`ARCHITECTURE_PATTERNS.md`](./ARCHITECTURE_PATTERNS.md) | 日本語版 |
| [`ARCHITECTURE_PATTERNS.en.md`](./ARCHITECTURE_PATTERNS.en.md) | English version |

主な収録トピック：

1. 全体のリクエストフロー（薄いエントリーポイント／コーディネーター／レジストリの3層分離）
2. 役割（ロール）実装の分類（実装コストの使い分け）
3. 共有サービス層の設計：注入の粒度
4. 横断的な分岐ロジックの一覧化
5. 役割に依存しない機能をロール分岐より手前で独立させる設計
6. 多段階の会話圧縮・要約戦略
7. 会話履歴の送信順序とプロンプトキャッシュの整合性
8. 目的別に意図して分離するID集合
9. 陥りやすい罠（設計上の既知の複雑さ）
10. この設計を選んだ理由とトレードオフ
11. このパターンが向くケース・向かないケース

## 想定読者

- 複数ペルソナ・複数モードを持つLLMチャットアプリケーションの設計者
- 「god function」的な巨大分岐を避けたいエンジニア
- プロンプトキャッシュを正しく効かせたい人
- 設計判断の理由（トレードオフ）まで含めて参考にしたい人

## ライセンス

本リポジトリは二階建てのライセンス構成です。

- **設計パターン自体**（実装への応用）：実質MITライセンス相当
  （アイデア・設計思想は著作権の保護対象外であるため、自由に利用可）
- **本ドキュメントの文章そのもの**の引用・転載・再配布：
  [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
  （表示・非営利・継承）

詳細は [`LICENSE`](./LICENSE)（英語、正本）・
[`LICENSE.ja.md`](./LICENSE.ja.md)（Creative Commons公式日本語訳）・
[`LICENSING_NOTES.md`](./LICENSING_NOTES.md) を参照してください。

## 著者

志賀高史（Takashi Shiga） — shigatakashi.cw@gmail.com

---
---

# Role Engine Reference (English)

**Reusable architecture patterns for designing multi-persona, multi-mode
chat applications**

Contains no actual product code, product-specific feature names, or file
paths. Published as a reference resource documenting "here's one way to
structure this kind of problem."

## Overview

When a single backend serves multiple switchable "personas" in a chat
application, each persona can differ — sometimes subtly, sometimes
dramatically — in generation logic, conversation compression, search
behavior, and auxiliary features. This repository extracts and
generalizes, from a real production system, how to structure this without
collapsing everything into one giant branch.

## Contents

| File | Content |
|---|---|
| [`ARCHITECTURE_PATTERNS.md`](./ARCHITECTURE_PATTERNS.md) | Japanese version |
| [`ARCHITECTURE_PATTERNS.en.md`](./ARCHITECTURE_PATTERNS.en.md) | English version |

Main topics covered:

1. Overall request flow (thin entry point / coordinator / registry, three-layer separation)
2. Classifying role implementations (matching implementation cost to complexity)
3. Shared service layer: choosing the injection granularity
4. Enumerating cross-cutting branching policy in one place
5. Keeping role-independent features out of the role-dispatch path
6. A multi-tier conversation compression/summarization strategy
7. Message ordering and prompt-cache consistency
8. Deliberately keeping purpose-scoped ID sets separate
9. Common pitfalls (known sources of confusion)
10. Why this design, and its tradeoffs
11. When this pattern fits — and when it doesn't

## Who This Is For

- Designers of multi-persona, multi-mode LLM chat applications
- Engineers who want to avoid "god function" branching
- Anyone who wants to get prompt caching right
- Readers who want the reasoning (tradeoffs), not just the pattern names

## License

This repository uses a two-layer license structure.

- **The design patterns themselves** (as applied to implementation):
  effectively MIT-equivalent (ideas/design concepts are not protectable
  under copyright, so they are free to use)
- **The text of this document itself** (quoting, reproducing,
  redistributing): [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
  (Attribution, NonCommercial, ShareAlike)

See [`LICENSE`](./LICENSE) (English, canonical),
[`LICENSE.ja.md`](./LICENSE.ja.md) (official Japanese translation published
by Creative Commons), and [`LICENSING_NOTES.md`](./LICENSING_NOTES.md) for
details.

## Author

Takashi Shiga (志賀高史) — shigatakashi.cw@gmail.com
