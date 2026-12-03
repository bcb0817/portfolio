# SNS自動運用Bot群

X（旧Twitter）の情報収集・投稿を自動化するBot群です。複数アカウントで定常運用しています。

## 公開リポジトリ

| リポジトリ | 内容 |
|---|---|
| [finance-narrative](https://github.com/bcb0817/finance-narrative) | 市場動向テーマの情報収集・投稿Bot（Python） |
| [politics-narrative](https://github.com/bcb0817/politics-narrative) | 政治テーマの情報収集・投稿Bot（Python） |

## 技術スタック

- Python
- X API
- スケジュール実行基盤（定期収集→生成→投稿のパイプライン）

## ポイント

- テーマごとに収集ソースと投稿ロジックを分け、複数アカウントを並行運用
- 生成コンテンツの品質チェックと、人間の承認を挟む運用フローを組み合わせています
