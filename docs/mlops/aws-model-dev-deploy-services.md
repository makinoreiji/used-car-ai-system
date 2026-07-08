# AWSでMLOpsを実現するためのサービス洗い出し

## 概要

モデル開発・学習を標準化するために、AWS上でMLOpsを構成するサービスを洗い出す。

ここでいうMLOpsは、画像認識モデルを一度作って終わりにせず、データ収集、教師データ作成、学習、評価、モデル管理、デプロイ、監視、改善までを継続的に回す仕組みを指す。

今回PJでは、分類、検知、セグメンテーション、インペイントなど複数のモデルが登場するため、それぞれを個別に運用するのではなく、共通の開発・学習・デプロイ基盤として整理する。

## MLOpsの工程

MLOpsは、大きく以下の工程に分けて考える。

1. データを保存・管理する
2. 教師データを作る
3. 学習用データを準備する
4. モデルを学習する
5. モデルを評価する
6. モデルを登録・承認する
7. モデルをデプロイする
8. 推論結果や本番品質を監視する
9. 失敗例やレビュー結果を次の改善に戻す

## サービス一覧

### 1. データ保存・管理

| サービス | 役割 | 今回PJでの使いどころ |
| --- | --- | --- |
| Amazon S3 | 画像・教師データ・モデル成果物の保存 | 生画像、アノテーション結果、学習データ、評価結果、モデルファイルを保存する |
| SageMaker Catalog / DataZone | データカタログ・権限管理 | どのデータがどの用途で使えるかを管理する |
| AWS Glue | データ処理・メタデータ管理 | アノテーション結果や評価結果を分析しやすい形に整える |

### 2. 教師データ作成・アノテーション連携

| サービス | 役割 | 今回PJでの使いどころ |
| --- | --- | --- |
| Amazon Bedrock | LLM / VLMによる仮アノテーション | 外装 / 内装 / 広告分類、判断理由生成、レビュー補助 |
| SageMaker Ground Truth | マネージドなデータラベリング | AWS内でアノテーション作業を管理したい場合の候補 |
| Amazon S3 | アノテーション成果物の保存 | Label Studio export、仮アノテーションログ、確定ラベルを保存 |
| AWS Lambda | 軽い連携処理 | Label Studio export取得、S3保存、フォーマット変換の起動 |
| EventBridge | 定期実行・イベント起動 | 定期的なデータ取得、アノテーション結果の取り込み |

### 3. 前処理・学習データ作成

| サービス | 役割 | 今回PJでの使いどころ |
| --- | --- | --- |
| SageMaker Processing Jobs | 前処理・評価・変換ジョブ | 画像リサイズ、データ分割、YOLO形式変換、評価レポート作成 |
| AWS Batch | 大量バッチ処理 | 大量画像の前処理、疑似ラベル生成、一括変換 |
| AWS Glue | データ加工 | アノテーション結果やメタデータの集計・変換 |
| Amazon ECR | コンテナ保存 | 前処理・変換処理のDockerイメージ管理 |

### 4. モデル学習

| サービス | 役割 | 今回PJでの使いどころ |
| --- | --- | --- |
| SageMaker Training Jobs | モデル学習 | ResNet / YOLO / DeepLab / LaMa などの学習 |
| SageMaker Studio / Unified Studio | 開発・実験環境 | Notebookでの検証、学習コードの開発、評価確認 |
| SageMaker HyperPod | 大規模学習基盤 | 大規模モデルや分散学習が必要になった場合の候補 |
| Amazon EC2 GPU | 自前GPU環境 | SageMakerに載せにくい特殊実装や検証用途 |
| AWS Batch | コンテナ学習ジョブ | 既存Dockerを使った学習ジョブの実行 |

### 5. 学習・評価フローの自動化

| サービス | 役割 | 今回PJでの使いどころ |
| --- | --- | --- |
| SageMaker Pipelines | MLワークフロー自動化 | データ準備 -> 学習 -> 評価 -> 登録 -> デプロイを自動化 |
| AWS Step Functions | 汎用ワークフロー制御 | 複数モデル処理、レビュー分岐、失敗時の再実行制御 |
| EventBridge | スケジュール・イベント起動 | 定期学習、定期評価、データ追加時のパイプライン起動 |

### 6. モデル登録・承認・バージョン管理

| サービス | 役割 | 今回PJでの使いどころ |
| --- | --- | --- |
| SageMaker Model Registry | モデル登録・バージョン管理 | 学習済みモデルを登録し、本番採用可否を管理する |
| SageMaker Model Cards | モデル説明・評価結果記録 | モデルの用途、精度、制約、評価結果を残す |
| Amazon S3 | モデル成果物保存 | モデルファイル、設定、評価結果を保存 |
| Amazon ECR | 推論コンテナ管理 | 推論用Dockerイメージのバージョン管理 |

### 7. モデルデプロイ・推論

| サービス | 役割 | 今回PJでの使いどころ |
| --- | --- | --- |
| SageMaker Real-time Endpoint | リアルタイム推論API | 画面や外部APIから即時に画像処理する |
| SageMaker Asynchronous Inference | 非同期推論 | 画像処理のように時間がかかる推論を非同期で行う |
| SageMaker Batch Transform | 一括推論 | 大量画像に対して分類・検知・加工をまとめて実行する |
| SageMaker Serverless Inference | サーバーレス推論 | 呼び出し頻度が読みにくい軽めの推論 |
| Amazon ECS | コンテナ推論API | 既存Docker実装をAPI化する |
| Amazon EKS | Kubernetes推論基盤 | 複数モデルを柔軟にスケールさせる |
| AWS Lambda | 軽量なAPI・ジョブ起動 | 推論ジョブ投入、S3イベント処理、軽い前処理 |
| API Gateway / ALB | API公開 | フロントエンドや外部システムからモデルを呼び出す |

### 8. 監視・品質管理

| サービス | 役割 | 今回PJでの使いどころ |
| --- | --- | --- |
| Amazon CloudWatch | ログ・メトリクス監視 | 推論エラー、処理時間、ジョブ失敗、コスト監視 |
| SageMaker Model Monitor | モデル監視 | 入力データや推論傾向の変化を検知する |
| SageMaker Clarify | 説明性・バイアス確認 | 分類モデルの判断傾向を確認する候補 |
| AWS CloudTrail | 操作ログ | モデルやデータへのアクセス履歴を追跡する |

### 9. 改善ループ

| サービス | 役割 | 今回PJでの使いどころ |
| --- | --- | --- |
| S3 | 失敗例・レビュー結果の保存 | NG画像、誤分類、再学習対象データを保存する |
| SageMaker Pipelines | 再学習フロー | 評価結果をもとに再学習を回す |
| Bedrock | 誤り分析・改善案生成 | LLM/VLMの仮判定と人間レビューのズレを分析する |
| Step Functions | 改善フロー制御 | 評価NG時の分岐、レビュー依頼、再学習起動 |

## MLOps観点での中心サービス

### 第一候補: SageMaker AI

モデル開発・学習を標準化するなら、中心は `SageMaker AI` になる。

理由は、以下の工程をまとめて扱えるためである。

- 開発環境
- 学習ジョブ
- 前処理ジョブ
- 学習パイプライン
- モデル登録
- 推論エンドポイント
- 監視

今回PJで「モデル開発・学習を標準化したい」という目的には、SageMaker中心の構成が最も自然である。

### 補助候補: ECS / Batch

既存モデルがDockerで動いている場合、`ECS` や `AWS Batch` も候補になる。

- 常時APIとして動かすなら ECS
- 大量画像の一括処理なら AWS Batch
- 推論用コンテナは ECR に保存

ただし、モデル管理・承認・学習履歴・評価履歴はSageMakerほどまとまっていないため、MLOpsとしては自前で組む部分が増える。

### 補助候補: Step Functions

分類、検知、セグメンテーション、インペイントのように複数処理を順番に回す場合は、`Step Functions` が候補になる。

たとえば以下のような流れを制御できる。

```text
画像投入
  ↓
分類
  ↓
検知
  ↓
セグメンテーション
  ↓
インペイント
  ↓
レビュー / 完了
```

モデル学習そのものはSageMakerで行い、業務フローや複数処理のつなぎ込みはStep Functionsで制御する構成が考えられる。

## 現時点の見立て

メイン目的が「モデル開発・学習の標準化」であれば、まず調査すべき中心は `SageMaker AI` である。

特に見るべきサービスは以下。

1. `SageMaker Studio / Unified Studio`
2. `SageMaker Processing Jobs`
3. `SageMaker Training Jobs`
4. `SageMaker Pipelines`
5. `SageMaker Model Registry`
6. `SageMaker Endpoint / Batch Transform`
7. `SageMaker Model Monitor`

そのうえで、既存Docker実装を活かす必要がある場合に、`ECS`、`AWS Batch`、`ECR` を比較する。

また、LLM/VLMによる仮アノテーションや誤り分析を含める場合は、`Amazon Bedrock` をMLOpsの周辺サービスとして検討する。

## 参考

- Amazon SageMaker AI: https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html
- SageMaker Pipelines: https://docs.aws.amazon.com/sagemaker/latest/dg/pipelines.html
- SageMaker Model Registry: https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html
- SageMaker Real-time inference: https://docs.aws.amazon.com/sagemaker/latest/dg/realtime-endpoints.html
- SageMaker Batch Transform: https://docs.aws.amazon.com/sagemaker/latest/dg/batch-transform.html
- Amazon Bedrock: https://aws.amazon.com/bedrock/
- Amazon ECS: https://aws.amazon.com/ecs/
- Amazon EKS: https://aws.amazon.com/eks/
- AWS Batch: https://aws.amazon.com/batch/
- AWS Lambda: https://aws.amazon.com/lambda/
- Amazon S3: https://aws.amazon.com/s3/
- Amazon ECR: https://aws.amazon.com/ecr/
- AWS Step Functions: https://aws.amazon.com/step-functions/
