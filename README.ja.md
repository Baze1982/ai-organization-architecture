# AI組織のアーキテクチャ及びガバナンス基盤

[English](README.md) | 日本語

**役割、決裁権限及びトレーサビリティを明確化したAI支援業務の組織設計。**

ブラウザ版AIサービス、既存のツール拡張及び外部情報保管を用いて、複数のAI実行主体による組織的な業務遂行を支える技術研究です。ベンダー非依存性を設計要求とし、専用のAPIベースの中央オーケストレーターを必須としない構成を検討しています。

[Personal AI-Assisted Engineering Infrastructure](https://github.com/Baze1982/personal-ai-engineering-infrastructure) の組織設計・ガバナンス層に位置付けられます。

## 公開技術報告書

| 報告書 | 日本語 | English | 公開範囲 |
| --- | --- | --- | --- |
| AI組織のアーキテクチャ及びガバナンス基盤（2026年12月10日） | [PDF](AI_Organization_Architecture_JA.pdf) | [PDF](AI_Organization_Architecture_EN.pdf) | 正式版技術報告書・設計と限定的な運用実績 |
| AI通信基盤（2026年12月16日） | [PDF](docs/communication-platform/AI_Communication_Platform_Development_Report_JA.pdf) | [PDF](docs/communication-platform/AI_Communication_Platform_Development_Report_EN.pdf) | R0.10.1 限定PoC |

## 組織設計

| 設計原則 | 責務 |
| --- | --- |
| 人間の決裁権 | 最終判断及び承認は人間の利用者に留保する。 |
| 共通規約 | 共通原則の定義元を一元化する。 |
| 役割・権限の分離 | 論理的な役割・実行主体・実効権限を分離する。 |
| 検証と証跡 | 独立した評価と正本の保全。 |
| 業務効率 | 既存機能を優先し、管理負荷を最小化する。 |
| 実行制御 | 前提条件・証拠の未確認又は競合時は対象業務を保留する。 |

規約、決裁、業務状態及び情報資産を、個々のAI実行主体の会話履歴から分離します。

**公開済み基準（2026年12月10日）：** 2規約が一つの管理組織に限定して正式発効しました。ほかの8規約は整備・候補承認済みですが未発効です。限定的な参照確認及び通常通信の運用実績が報告されています。同日時点では、ベンダー間の等価性・相互運用性、厳格な技術的強制、自動起動、常時監視及び組織全体の自律運用は実証されていません。

これは当時の記録であり、現時点のシステム全体の受入認定を示すものではありません。

## AI通信基盤

**運用状況（2026年12月19日）：** ChatGPTへのブラウザ拡張機能を介した自動通信は、適用される利用規約との適合性確認のため一時停止しています。過去の限定PoCの結果は変更しません。本注記はOpenAIによる適合性判断又は承認を意味するものではありません。

PBXの考え方を応用した限定PoCでは、AIの判断・文章生成と決定論的な通信制御を分離しています。Python製の常駐Bot（EXCHANGE）、Chrome拡張機能（ADAPTER）、SQLiteによる状態管理・永続メッセージキューで構成され、MCPやLLM APIの直接呼出しを必要としません。

| R0.10.1の評価項目 | 公開済み結果 |
| --- | --- |
| チャット間通信・キュー管理・返信配送 | 限定試験範囲で確認済み。統合試験の一部では手動復旧を実施 |
| 利用者起点のデータ往復 | 確認済み |
| 中央管理担当から利用者へのデータ往復 | 発信登録後の確認を保留中 |
| ネットワーク間・異種AI環境間通信及び完全無人の本番運用 | 未実証 |

[AI通信基盤：開発報告書・検証範囲・運用状況](docs/communication-platform/README.md)

## 研究方針 — From EDA to AAD, Toward ADA

![EDA（電子設計自動化）→ AAD（AI支援設計）→ ADA（AI設計自動化）](https://raw.githubusercontent.com/Baze1982/Baze1982/main/assets/research-direction.png)

EDAの技術思想を基盤として、人間主体のAI支援設計（AAD）から、人間の統制下における複数AIによる設計自動化（ADA）への移行を支えるアーキテクチャです。役割分離、独立した評価、品質保証及びトレーサビリティを重視します。開発業務全体の自律運用は研究目標であり、実証済みの能力ではありません。

## 関連プロジェクト

- [Personal AI-Assisted Engineering Infrastructure](https://github.com/Baze1982/personal-ai-engineering-infrastructure) — 全体アーキテクチャ、開発プロセス及び共通ライブラリ。
- [AI Engineering Standard Library](https://github.com/Baze1982/ai-engineering-standard-library) — 決定論的処理、型付き情報交換及びローカル搬送。
- [AI Organization Observations](https://github.com/Baze1982/ai-organization-observations) — AI組織行動の継続観測及び暫定的な分析。
- [エンジニアリングプロフィール・ポートフォリオ](https://github.com/Baze1982)。

## 公開範囲

本リポジトリは技術報告書及び関連文書の公開を目的とするものであり、配備可能なソフトウェア製品ではありません。内部規約の原本、非公開の詳細設定、個別案件の記録及び詳細な内部証跡は含みません。

本資料について、別途のオープンソース又はオープンコンテンツライセンスは指定していません。
