# SageMaker コスト概算シナリオ

## 概要

SageMakerを使った場合の月額費用を、仮条件を置いてざっくり試算する。

この資料は、正確な請求見積もりではなく、MLOps基盤の規模感を掴むための概算である。

## 前提

- リージョン: 東京 `ap-northeast-1`
- 為替: `1 USD = 162円`
- 対象: SageMaker中心の費用
- S3 / DB / ECS / API Gateway / Step Functions / CloudWatch は小さめに見積もるか、別途見積もり対象とする
- Reserved / Savings Plans / Spot は使わない
- 2026-06-30時点でAWS Pricing APIから取得できたオンデマンド単価を利用

## 代表単価

| 用途 | インスタンス / 方式 | 単価 |
| --- | --- | --- |
| 小規模CPU検証 | `ml.t3.medium` | `$0.065 / hour` |
| CPU学習・前処理 | `ml.m5.xlarge` | `$0.298 / hour` |
| GPU学習・推論 | `ml.g4dn.xlarge` | `$0.994 / hour` |
| GPU学習・推論 | `ml.g6.2xlarge` | `$1.772 / hour` |
| Serverless Inference | 4GB memory | `$0.00008 / sec` |

補足: `ml.t3.medium` はAWS Pricing API上で、SageMaker Studio / JupyterLab / CodeEditor用途の東京リージョン単価として確認した。Training Job / Endpointで同じインスタンスを使えるかは実装時に確認が必要である。そのため、以下は「`ml.t3.medium` 相当の小さいCPU構成で動かせた場合」の概算である。

## シナリオ別概算（ml.t3.medium相当前提）

| シナリオ | 想定 | 月額USD | 月額円 |
| --- | --- | ---: | ---: |
| 1. 最小PoC | `ml.t3.medium` 相当で週数回の学習・少量推論のみ | `$3` | 約 `500円` |
| 2. 教師データ作成PoC | `ml.t3.medium` 相当で大量画像に仮アノテーションを一括実行 | `$7` | 約 `1,100円` |
| 3. 小規模運用検証 | `ml.t3.medium` 相当の学習 + Batch + 低頻度Serverless推論 | `$17` | 約 `2,800円` |
| 4. 外部APIの小規模常時提供 | `ml.t3.medium` 相当のEndpointを1台常時起動 | `$51` | 約 `8,300円` |
| 5. 本番寄り複数モデル運用 | `ml.t3.medium` 相当のEndpoint複数台 + 重い画像処理 + 定期学習 | `$124` | 約 `20,100円` |

## シナリオ詳細

### 1. 最小PoC

小さいデータで、SageMakerの学習・評価・推論フローを小さいCPU構成で試す段階。

| 項目 | 仮条件 | 概算 |
| --- | --- | ---: |
| CPU学習 | `ml.t3.medium` 相当 20時間 | `$1.30` |
| 前処理 | `ml.t3.medium` 相当 10時間 | `$0.65` |
| Batch推論 | `ml.t3.medium` 相当 5時間 | `$0.33` |
| Serverless推論 | 4GB / 1,000回 / 5秒 | `$0.40` |
| 合計 |  | `$2.68` |

月額目安: 約 `500円`

### 2. 教師データ作成PoC

未ラベル画像に仮アノテーションを付け、人間レビューに回す前段を検証する。

| 項目 | 仮条件 | 概算 |
| --- | --- | ---: |
| 一括仮アノテーション | `ml.t3.medium` 相当 50時間 | `$3.25` |
| 小型モデル学習 | `ml.t3.medium` 相当 30時間 | `$1.95` |
| 前処理・変換 | `ml.t3.medium` 相当 20時間 | `$1.30` |
| 合計 |  | `$6.50` |

月額目安: 約 `1,100円`

### 3. 小規模運用検証

定期的に学習し、低頻度のAPI推論をServerlessで試す。

| 項目 | 仮条件 | 概算 |
| --- | --- | ---: |
| CPU学習 | `ml.t3.medium` 相当 40時間 | `$2.60` |
| 前処理 | `ml.t3.medium` 相当 20時間 | `$1.30` |
| Batch推論 | `ml.t3.medium` 相当 20時間 | `$1.30` |
| Serverless推論 | 4GB / 50,000回 / 3秒 | `$12.00` |
| 合計 |  | `$17.20` |

月額目安: 約 `2,800円`

### 4. 外部APIの小規模常時提供

外部API向けに、分類や検知の小さいCPU Endpointを1台常時起動する。

| 項目 | 仮条件 | 概算 |
| --- | --- | ---: |
| Real-time Endpoint | `ml.t3.medium` 相当 730時間 | `$47.45` |
| CPU学習 | `ml.t3.medium` 相当 40時間 | `$2.60` |
| 前処理 | `ml.t3.medium` 相当 20時間 | `$1.30` |
| 合計 |  | `$51.35` |

月額目安: 約 `8,300円`

### 5. 本番寄り複数モデル運用

分類・検知など複数モデルを小さいCPU Endpoint化し、インペイントなど重い処理も定期的に動かす。

| 項目 | 仮条件 | 概算 |
| --- | --- | ---: |
| Real-time Endpoint | `ml.t3.medium` 相当 2台 x 730時間 | `$94.90` |
| 重い画像処理 | `ml.t3.medium` 相当 200時間 | `$13.00` |
| CPU学習 | `ml.t3.medium` 相当 100時間 | `$6.50` |
| 前処理 | `ml.t3.medium` 相当 50時間 | `$3.25` |
| Batch推論 | `ml.t3.medium` 相当 100時間 | `$6.50` |
| 合計 |  | `$124.15` |

月額目安: 約 `20,100円`

## 見積もりから言えること

### 小さいCPU構成ならPoCはかなり安く始められる

学習ジョブやBatch Transformを小さいCPU構成で必要な時だけ動かすなら、月数百円〜数千円で検証できる。

### 小さいCPU構成でも常時Endpointは固定費になる

Real-time Endpointを24時間起動すると、呼び出しが少なくても費用が発生する。

今回の見積もりでは、`ml.t3.medium` 相当を1台常時起動すると月約 `7,700円` になる。

### GPUはCPUで不足した処理だけ検討する

V0ではGPU前提にせず、まず小さいCPU構成で学習・推論フローを作る。

CPUで精度や速度が不足する処理だけ、GPU利用を検討する。

### 低頻度APIはServerlessを検討する

PoCや低頻度の社内利用では、Real-time Endpointを常時立てるよりServerless Inferenceの方が安くなる可能性がある。

ただし、cold startを許容できるかは確認が必要。

### 大量仮アノテーションはBatchが向く

教師データ作成のために大量画像へ仮ラベルを付ける処理は、常時EndpointではなくBatch Transformで実行する方が自然。

### 本番API化は別途ECS/API Gateway/DBの費用も必要

この資料ではSageMaker中心に見ている。

外部APIとして提供する場合は、以下の費用も別途見る必要がある。

- ECS
- API Gateway
- RDS / DynamoDB
- S3
- Step Functions
- CloudWatch
- データ転送

## V0の推奨

V0では、以下の構成で始めるのが現実的。

- 学習: 小さいCPU構成で `Training Job` を実行
- 前処理: 小さいCPU構成で `Processing Job` を実行
- 大量仮アノテーション: 小さいCPU構成で `Batch Transform` を実行
- 低頻度推論: `Serverless Inference`
- 常時Endpoint: まだ立てない、または最小1台に抑える
- GPU: CPUで不足した処理だけ検討する

外部APIとして本格提供する段階で、Real-time EndpointやECS/API Gatewayの常時稼働コストを改めて見積もる。

## 参照

- [Amazon SageMaker Pricing](https://aws.amazon.com/sagemaker/pricing/)
- AWS Pricing API `AmazonSageMaker` / `Asia Pacific (Tokyo)` / 2026-06-30取得
