# Architecture

各プロダクトのシステム構成図です。いずれも「人間が目的と判断を担い、AIエージェントと自動化基盤が実行を担う」形で設計しています。

## 1. Wisdom Voice（LINE Mini App・受託）

```mermaid
flowchart LR
    U[利用者] -->|LINE認証で利用開始| APP[LINE Mini App<br/>Wisdom Voice]
    APP --> DB[(Supabase<br/>データ基盤)]
    APP -.配信.-> V[Vercel]
    GH[GitHub<br/>コード管理] -->|変更を安全に反映| APP
    AG[AIエージェント] -->|毎朝 日次運用レポート| SL[Slack<br/>運営チーム]
    AG -->|1時間ごとに稼働確認<br/>異常時のみ通知| APP
    DB --> AG
    GH --> AG
```

ポイント：作って終わりにせず、AIエージェントによる日次レポートと稼働監視まで含めて「運営」を仕組み化しています。事例の詳細は https://sekitaka.com/ に掲載しています。

## 2. 入札公告ナビ（nyusatsunavi.com）

```mermaid
flowchart LR
    SRC[官公庁の公告ページ群] --> COL[収集基盤<br/>定期クロール]
    COL --> PRC[整形・重複排除<br/>期限情報の付与]
    PRC --> PUB[公開サイト<br/>Cloudflare]
    PUB --> RD[閲覧者]
    MON[稼働監視] -.異常検知.-> COL
```

ポイント：収集→整形→公開が毎日無人で回るパイプライン。データの鮮度が価値になるサービスを、少人数でも運営できる形にしています。

## 3. Agent SFA（開発中製品・概念構成）

```mermaid
flowchart LR
    S[営業担当者] -->|音声・テキストで報告| AI[AIエージェント<br/>AIドライブ]
    AI -->|内容を構造化| CORE[Agent SFA 本体<br/>顧客・案件・対応履歴]
    AI -->|画面操作で書き戻し| EXT[既存SFA<br/>API非公開のシステムを含む]
    AI -->|API連携| F[freee 等の外部サービス]
    CORE --> S
```

ポイント：連携の主経路をAPIだけに依存させない設計です。APIが閉じた既存SFAでも、AIエージェントの画面操作で書き戻しが成立します（実証済み）。ソースコードは開発中製品のため非公開です。
