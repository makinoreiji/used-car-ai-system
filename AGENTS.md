# AGENTS.md

## Repository Purpose

この repository は、中古車 AI システム PJ の正本ドキュメントを管理する repository である。

この repo には、以下を残す。

- プロダクト実行基盤に関する資料
- MLOps 基盤に関する資料
- 機能要件、実現方式、設計方針
- モデル選定、PoC、調査資料
- 提案資料、Issue、意思決定、未確定事項

## Core Rule

- この repo を used-car AI system PJ の正本として扱う
- 会話ログではなく、repo 内のファイルを正本として参照する
- 新しい判断や整理を行った場合は、該当する docs 配下のファイルに反映する
- 一時ファイルや raw artifact は正本にしない
- 既存ファイルを重複作成せず、まず関連ファイルを確認してから更新する

## Directory Policy

- `docs/current-status.md`: 現在地
- `docs/roadmap.md`: 今後の進め方
- `docs/decisions.md`: 意思決定
- `docs/open-issues.md`: 未確定事項
- `docs/repo-map.md`: ディレクトリ・ファイル構造の map
- `docs/requirements/`: 機能要件
- `docs/realization/`: 実現方式検討
- `docs/architecture/`: 全体設計・API設計・データ設計
- `docs/mlops/`: MLOps / SageMaker 関連
- `docs/model-selection/`: モデル選定
- `docs/poc/`: PoC 検証
- `docs/research/`: 調査・学習メモ
- `docs/proposals/`: 提案資料
- `docs/issues/`: 作業 issue
- `docs/migration/`: 移行ログ

## Working Rules

- まず `README.md`、`docs/current-status.md`、`docs/roadmap.md`、`docs/repo-map.md` を読む
- タスクに応じて該当ディレクトリの README または関連ファイルを読む
- 変更前に既存ファイルを確認し、重複資料を作らない
- 調査結果は、単なるリンク集ではなく PJ で使える判断材料として整理する
- 未確定事項は `docs/open-issues.md` に残す
- 確定した判断は `docs/decisions.md` に残す
- 提案資料の元 Markdown と PDF は両方残す

## Output Style

- 資料本文は簡潔に書く
- 結論、理由、詳細の順で整理する
- 専門用語は必要な場合だけ使い、初見でも分かる言葉を優先する
- 会話で出た細かい検討内容は、必要に応じて正本資料へ蒸留する
