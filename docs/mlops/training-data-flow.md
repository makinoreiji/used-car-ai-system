# training data generation architecture

## 目的

カーセンサー等から教師データ候補を自動収集し、LLM / VLM と人間レビューを通して、本番学習に使えるデータへ変換する構成を整理する。

## コンポーネント一覧

| No | コンポーネント | 役割 |
|---:|---|---|
| 1 | データ取得元 | カーセンサー等の外部媒体。教師データ候補となる車両画像・メタデータの取得元 |
| 2 | 取得可否チェック | 規約、契約、robots、権利面を確認し、取得してよい範囲を決める |
| 3 | データ収集ジョブ | 対象ページやAPIから画像URL、画像本体、車両メタデータを収集する |
| 4 | Rawデータストレージ | 収集した画像、source_url、取得日時、車両ID、元メタデータを保存する |
| 5 | データ正規化ジョブ | 画像形式、重複、破損画像、メタデータ形式を整える |
| 6 | LLM / VLM ラベラー | 画像とメタデータを見て、分類ラベル、理由、confidence、review要否を出す |
| 7 | SAM3 疑似ラベル生成 | 検知、セグメンテーション、インペイント用のbbox / mask候補を作る |
| 8 | Pre-annotation ストア | LLM / VLM や SAM3 が作った下書きラベルを保存する |
| 9 | アノテーションツール | Label Studio / CVAT / Roboflow 等。作業者が下書きを確認・修正する画面 |
| 10 | 作業者 | pre-annotation を確認し、誤りを修正する |
| 11 | reviewer | 作業結果を品質確認し、本番学習に使えるか承認する |
| 12 | Goldデータストア | review済みで本番学習OKになった正解データを保存する |
| 13 | 学習データ変換ジョブ | Goldデータを ResNet50 / YOLOX / DeepLabV3+ / LaMa の学習形式へ変換する |
| 14 | モデル学習ジョブ | 各モデルを評価・再学習する |
| 15 | モデルレジストリ | 学習済みモデル、version、対応dataset、評価結果を管理する |
| 16 | 評価レポート | 新旧モデルの精度、NG例、採用可否をまとめる |
| 17 | 改善ループ管理 | 失敗例をラベル定義、収集条件、LLM prompt、作業ルールへ戻す |

## 全体構成図

```mermaid
flowchart LR
  A["データ取得元<br/>カーセンサー等"] --> B["取得可否チェック<br/>規約 / 契約 / 権利"]
  B --> C["データ収集ジョブ<br/>画像URL / 画像 / メタデータ"]
  C --> D["Rawデータストレージ<br/>image / source_url / metadata"]
  D --> E["データ正規化ジョブ<br/>重複除去 / 形式統一 / 破損除外"]

  E --> F["LLM / VLM ラベラー<br/>分類label / reason / confidence"]
  E --> G["SAM3 疑似ラベル生成<br/>bbox / mask 候補"]

  F --> H["Pre-annotation ストア"]
  G --> H

  H --> I["アノテーションツール<br/>Label Studio / CVAT / Roboflow"]
  I --> J["作業者<br/>確認 / 修正"]
  J --> K["reviewer<br/>品質確認 / 承認"]
  K --> L["Goldデータストア<br/>本番学習OKデータ"]

  L --> M["学習データ変換ジョブ"]
  M --> N1["分類学習データ<br/>ResNet50"]
  M --> N2["検知学習データ<br/>YOLOX"]
  M --> N3["Segmentation学習データ<br/>DeepLabV3+ ResNet50"]
  M --> N4["Inpaint学習データ<br/>LaMa"]

  N1 --> O["モデル学習ジョブ"]
  N2 --> O
  N3 --> O
  N4 --> O

  O --> P["モデルレジストリ<br/>model version / dataset version / metrics"]
  O --> Q["評価レポート<br/>精度 / NG例 / 採用判断"]
  Q --> R["改善ループ管理"]
  R --> B
  R --> F
  R --> I
```

## データ状態

| 状態 | 内容 | 次の遷移 |
|---|---|---|
| raw | 収集直後の画像・メタデータ | normalized |
| normalized | 重複・破損・形式を整えたデータ | pre_annotated |
| pre_annotated | LLM / VLM / SAM3 が下書きを付けた状態 | worker_reviewed |
| worker_reviewed | 作業者が確認・修正した状態 | reviewer_approved |
| reviewer_approved | reviewer が品質OKとした状態 | gold |
| gold | 本番学習に使ってよい正解データ | train_dataset |
| train_dataset | 各モデルの学習形式に変換済み | trained_model |

## 役割分担

| 役割 | 担当すること |
|---|---|
| エンジニア | データ収集、正規化、LLM / VLM 接続、SAM3接続、export変換、学習、評価 |
| 作業者 | pre-annotation の確認・修正 |
| reviewer | 本番学習OKにしてよいか品質確認 |
| 業務責任者 | ラベル定義、判断基準、迷いケースの最終判断 |
| 自動処理 | 収集、正規化、pre-annotation、変換、評価集計 |

## 重要な確認事項

| 確認事項 | 理由 |
|---|---|
| カーセンサー等から画像を取得してよいか | 規約・契約・権利面の確認が必要 |
| 取得する単位は何か | 車両単位か画像単位かでデータ設計が変わる |
| LLM / VLM に渡す情報は何か | 画像だけか、メタデータも使うかで精度とコストが変わる |
| 本番学習OKの承認基準は何か | LLM / VLM 出力をそのまま正解扱いしないため |
| Goldデータをどこに保存するか | 評価・再学習・監査の正本になるため |
| dataset version をどう管理するか | どのデータでどのモデルを学習したか追跡するため |
