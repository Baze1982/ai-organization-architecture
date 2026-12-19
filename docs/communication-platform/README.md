# AI Communication Platform / AI通信基盤

Development report / 開発報告書 — 16 December 2026 / 2026年12月16日

## Operational status update / 運用状況の追記 (19 December 2026 / 2026年12月19日)

Automated communication with ChatGPT through the browser extension is temporarily suspended while compliance with applicable Terms of Use is being assessed. The development report remains available as a historical record of the limited proof of concept and tests. Research on the exchange architecture, communication protocols and standard libraries is treated separately from service-specific integration. This notice does not represent a determination or approval by OpenAI.

ChatGPTとのブラウザ拡張機能を介した自動通信は、適用される利用規約との適合性を確認するため、現在一時停止しています。本開発報告書は過去の限定PoCと試験の記録として維持します。交換機の設計、通信プロトコル及び標準ライブラリの研究開発は、特定サービスに依存する接続方式と区別して扱います。本注記はOpenAIによる適合性判断又は承認を意味するものではありません。

## Documents / 資料

| Language / 言語 | Document / 資料 |
| --- | --- |
| English | [Development report (PDF)](AI_Communication_Platform_Development_Report_EN.pdf) |
| 日本語 | [開発報告書（PDF）](AI_Communication_Platform_Development_Report_JA.pdf) |

## Overview

The R0.10.1 limited PoC applies concepts from private branch exchanges (PBXs) to communication between AI chats and between a designated chat and a user. Its core is a persistent Python bot (EXCHANGE) and Chrome extension (ADAPTER), with SQLite for persistent state and message queues. AI handles reasoning and message generation; deterministic communication control is handled by software. It does not use MCP or call an LLM API directly.

Chat-to-chat communication and user-initiated data round trips were verified within the documented test scope. The integrated bidirectional test included manual recovery. A central-management-initiated round trip to the user remains pending after outbound registration. Cross-network and cross-AI-environment communication are future concepts, not implemented capabilities. This publication contains reports only, not runnable code or a production-certified system.

## 概要

R0.10.1の限定PoCは、PBXの考え方をチャット間通信及び指定チャット－利用者間通信に応用したものです。Python製の常駐Bot（EXCHANGE）とChrome拡張機能（ADAPTER）の組み合わせを中核とし、SQLiteで状態及びメッセージキューを永続化します。AIは判断・文章生成を、プログラムは決定論的な通信制御を担います。MCP及びLLM APIの直接呼出しは使用しません。

報告書に記載した範囲でチャット間通信及び利用者起点のデータ往復を確認しました。双方向統合試験には手動復旧が含まれます。中央管理担当から利用者への往復は発信登録後の確認が保留です。ネットワーク間・異種AI環境間通信は将来構想であり、実装済み機能ではありません。公開対象は報告書のみで、実行コードや本番品質認定済みの製品は含みません。

[Back to architecture / アーキテクチャへ戻る](../../README.md)
