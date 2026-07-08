# SageMaker コスト整理

## 概要

SageMakerのコストは、固定料金ではなく、使ったリソースに応じて発生する。

特に今回のPJでは、以下の費用を分けて考える必要がある。

- 学習にかかる費用
- 推論Endpointにかかる費用
- 大量データ処理にかかる費用
- データ保存にかかる費用
- MLOps管理にかかる費用

## コストの基本

SageMaker AIは従量課金で、前払い料金や最低料金はない。

ただし、SageMaker単体の料金だけでなく、周辺で使うS3、EBS、CloudWatch、Glue、Athenaなどの料金も別途発生する。

AWS公式でも、SageMaker AIの主な課金軸として、インスタンス利用、ストレージ、データ処理ジョブ、モデルデプロイ、MLOpsが挙げられている。

## 主な費用項目

| 費用項目 | 何に対する費用か | 今回のPJでの例 |
| --- | --- | --- |
| Training Job | モデル学習に使う計算資源 | ResNet、YOLO、Segmentationモデルの学習 |
| Processing Job | 学習前の前処理に使う計算資源 | 画像リサイズ、manifest作成、train/val/test分割 |
| Real-time Endpoint | 常時起動する推論Endpoint | 外部APIから即時に分類・検知したい場合 |
| Asynchronous Inference | 少し時間がかかる推論 | インペイント、高解像度画像処理 |
| Batch Transform | 大量データの一括推論 | 大量画像への仮アノテーション、過去画像の再解析 |
| Serverless Inference | 低頻度・不定期の推論 | PoC、小規模利用、たまに呼ぶ分類API |
| Storage | S3やEBSなどの保存費用 | 画像、教師データ、モデルファイル、Notebook保存領域 |
| MLOps管理 | Pipeline、Model Monitorなど | 学習・評価フロー、モデル監視 |

## AWS公式のコスト例

具体的な金額感を掴むため、AWS公式のSageMaker AI pricingに掲載されているPricing examplesを整理する。

| 利用シナリオ | コスト例 | 内容 |
| --- | ---: | --- |
| 前処理・検証 | `$0.3112` | 100GBデータを2台の`ml.m5.4xlarge`で10分処理 |
| モデル学習 | `$2.38` | 4回の学習実行とデバッグ |
| バッチによる推論処理 | `$2.88` | 4回のBatch Transformを各15分実行 |
| Serverless推論 | `$40.16/月` | 月1,000万リクエスト、各100ms、10GB処理 |
| 常時起動のAPI | `$305.881/月` | 2台の`ml.c5.xlarge`で常時稼働 + 日次監視 |
| モデル評価 | `$1.48` | Llama2 7Bの自動評価を45分実行 |

上記はAWS公式が公開している例であり、今回PJの見積もりそのものではない。

## 特に注意すべきコスト

### 1. Real-time Endpoint

Real-time Endpointは、即時レスポンスが必要な推論に向いている。

ただし、Endpointを立てている間は、呼び出しが少なくてもコストが発生しやすい。

そのため、利用頻度が低いモデルをReal-time Endpointで常時起動すると、無駄なコストになりやすい。

### 2. GPUを使う学習

画像モデルの学習ではGPUインスタンスを使う可能性がある。

GPUはCPUより高くなりやすいため、PoCでは以下を意識する。

- 小さいデータで先に検証する
- 軽量モデルから試す
- 学習時間を短くする
- 必要なときだけTraining Jobを起動する

### 3. インペイント系推論

インペイントは分類や検知より処理が重くなりやすい。

即時APIとして常時起動するより、Asynchronous InferenceやECS上の非同期処理として扱う方がコストを制御しやすい可能性がある。

### 4. Batch Transform

Batch Transformは、大量データをまとめて処理する場合に向いている。

常時Endpointを立てる必要がないため、教師データ作成や過去データ再解析ではコストを抑えやすい。

### 5. Serverless Inference

Serverless Inferenceは、呼び出し頻度が少ない推論に向いている。

使っていない時間のコストを抑えやすい一方、cold startによって最初の応答が遅くなる可能性がある。

## 今回のPJでの考え方

### データ取得〜教師データ化

大量画像への仮アノテーションは、まずBatch Transformを候補にする。

理由は、一括処理であり、常時Endpointを立てる必要がないため。

### モデル学習

Training Jobを必要なときだけ起動する。

PoCでは軽量モデル・小さいデータセットから始め、まず小さいCPU構成で回す。

CPUで精度や速度が不足する処理だけ、GPU利用を検討する。

### API化・業務利用

外部APIとして即時レスポンスが必要な分類・検知は、Real-time EndpointまたはServerless Inferenceを比較する。

利用頻度が読めない初期段階では、Serverless Inferenceを候補にする。

利用頻度が増え、安定した低遅延が必要になったらReal-time Endpointを検討する。

### 重い画像処理

インペイントなどの重い処理は、Asynchronous Inferenceを候補にする。

API利用者には即時完了を返すのではなく、ジョブIDを返して後で結果取得する形も検討する。

## コストを抑える方針

- PoCでは常時Endpointを増やさない
- V0ではGPU前提にせず、まず小さいCPU構成で試す
- 低頻度モデルはServerless Inferenceを検討する
- 大量処理はBatch Transformを使う
- 重い処理は非同期化する
- GPU学習はCPUで不足した場合だけ検討する
- 学習・評価ログを残し、無駄な再学習を避ける
- S3の保存データはraw / processed / trainingで整理し、不要データを増やしすぎない

## 現時点の方針

V0では、以下の方針が現実的。

| 用途 | 第一候補 |
| --- | --- |
| モデル学習 | SageMaker Training Jobを小さいCPU構成で実行 |
| 学習前処理 | SageMaker Processing Jobを小さいCPU構成で実行 |
| 大量仮アノテーション | Batch Transformを小さいCPU構成で実行 |
| 低頻度の推論API | Serverless Inference |
| 高頻度・低遅延の推論API | Real-time Endpoint |
| 重い画像処理 | Asynchronous Inference |

最初から全モデルをReal-time Endpointで常時起動するのは避ける。

まずは処理の重さと利用頻度を見ながら、推論方式を分ける。

## 参照

- [Amazon SageMaker pricing](https://aws.amazon.com/sagemaker/pricing/)
- [Real-time inference](https://docs.aws.amazon.com/sagemaker/latest/dg/realtime-endpoints.html)
- [Asynchronous inference](https://docs.aws.amazon.com/sagemaker/latest/dg/async-inference.html)
- [Batch Transform](https://docs.aws.amazon.com/sagemaker/latest/dg/batch-transform.html)
- [Serverless Inference](https://docs.aws.amazon.com/sagemaker/latest/dg/serverless-endpoints.html)
