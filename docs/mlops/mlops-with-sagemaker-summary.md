# MLOpsをSageMakerで実現できるか

## 概要

MLOpsで実現したいことを、SageMakerでどこまで担えるか整理する。

結論として、SageMakerはMLOpsの中心基盤として使える。

特に、教師データが用意された後のモデル学習、評価、登録、デプロイ、監視はSageMakerの得意領域である。

一方で、外部データ取得、作業者によるレビュー、業務API化、複数モデルを組み合わせた業務処理全体の制御は、SageMakerだけで完結させるのではなく、S3、DB、ECS、Step Functions、API Gatewayなどと組み合わせて設計する必要がある。

## MLOpsで実現したいこととSageMakerの対応

| MLOpsで実現したいこと | SageMakerでの実現可否 | 主なSageMaker機能 | 補足 |
| --- | --- | --- | --- |
| データ準備 | 一部できる | Data Wrangler / Processing Job | S3上のデータ変換、前処理、学習形式への変換に使える |
| アノテーション | 一部できる | Ground Truth | 人間作業や自動ラベリングは可能。ただし、独自UIやLabel Studio運用は別設計になる |
| 教師データ化 | 一部できる | Ground Truth / Processing Job | ラベル結果の変換、train / validation / test作成に使える |
| 学習 | できる | Training Job | ResNet、YOLO、DeepLab、LaMaなどの学習基盤にできる |
| 評価 | できる | Processing Job / Pipelines / Experiments | 評価指標の計算、誤分類抽出、実験比較に使える |
| 学習フロー自動化 | できる | SageMaker Pipelines | 前処理、学習、評価、モデル登録までをパイプライン化できる |
| 実験管理 | できる | Experiments / MLflow | 学習条件、評価結果、モデル比較を管理できる |
| モデル登録・バージョン管理 | できる | Model Registry | モデルバージョン、承認状態、メタデータ、lineageを管理できる |
| デプロイ | できる | Endpoint / Async Inference / Batch Transform / Serverless Inference | 推論方式を用途に応じて選べる |
| 入力・出力ログ保存 | できる | Data Capture | Endpoint入力と推論出力をS3に保存できる |
| モデル監視 | できる | Model Monitor | データ品質、モデル品質、バイアス、特徴寄与の変化を監視できる |
| インフラ監視・アラート | できる | CloudWatch Metrics / CloudWatch Alarm | CPU、GPU、メモリ、エラー、レイテンシなどを監視できる |
| 業務API化 | SageMakerだけでは不十分 | Endpoint | API Gateway、ECS、DB、S3、Step Functionsなどと組み合わせる必要がある |

## SageMakerで実現しやすいこと

### モデル学習・評価・デプロイの標準化

SageMakerは、モデルを学習し、評価し、デプロイする流れを標準化しやすい。

今回のPJでは、以下のようなモデル改善フローをSageMaker上で管理できる。

```text
教師データを用意する
  ↓
学習用データに整える
  ↓
モデルを学習する
  ↓
モデルを評価する
  ↓
基準を満たしたモデルを登録する
  ↓
推論できる形にデプロイする
  ↓
運用中の結果を監視する
```

SageMaker Pipelinesは、ML開発を自動化するためのワークフローオーケストレーションサービスであり、データ処理、学習、評価、デプロイ、監視などのジョブを組み込める。

### モデルのバージョン管理

SageMaker Model Registryを使うと、モデルを本番利用候補としてカタログ化し、モデルバージョン、学習メトリクス、承認状態、lineageを管理できる。

今回のPJでは、分類モデル、検知モデル、セグメンテーションモデル、インペイントモデルを、それぞれバージョン管理する用途に向いている。

### モデルの監視

SageMaker Model Monitorを使うと、本番モデルのデータ品質やモデル品質の変化を監視できる。

また、SageMaker Data Captureを有効にすると、Endpointに入った入力と推論出力をS3に保存できる。

今回のPJでは、以下の監視に使える。

- 分類結果の分布が変わっていないか
- モデル出力の傾向が変わっていないか
- 正解ラベルと突き合わせたときに精度が落ちていないか
- 再学習が必要な兆候があるか

ただし、画像そのものの画質、構図、バナー有無、内装/外装の分布変化などは、SageMakerが自動で意味理解してくれるわけではない。

これらを見たい場合は、分類・検知モデルや独自集計処理で指標化し、その結果を監視対象にする必要がある。

### インフラ監視

SageMakerのEndpointやJobのメトリクスはCloudWatchで監視できる。

監視できる代表例は以下。

- CPU使用率
- GPU使用率
- GPUメモリ使用率
- メモリ使用率
- ディスク使用率
- リクエスト数
- 4xx / 5xx エラー
- ModelLatency
- OverheadLatency

CloudWatch Alarmを使えば、しきい値を超えたときに通知できる。

## SageMakerだけでは完結しないこと

### 外部データ取得

外部サイトや業務システムから画像・書類を取得する処理は、SageMakerの中心機能ではない。

この領域は、ECS、Lambda、Step Functions、S3、DBなどで別途設計するのが自然である。

### 人間レビューを含むアノテーション運用

SageMaker Ground Truthを使えば、人間によるラベリングや自動ラベリングは可能である。

ただし、作業者が使うUI、レビュー導線、作業割り当て、Label Studioを使うかどうかなどは、PJ側で設計する必要がある。

今回のPJでLabel Studioや独自UIを使う場合、SageMakerはアノテーション結果を受け取った後の変換、学習、評価に使う位置づけになる。

### 業務API化

SageMaker Endpointは、モデル推論を行う部品として使える。

しかし、以下のような業務API全体をSageMakerだけで作るのは適切ではない。

```text
画像を受け取る
  ↓
分類する
  ↓
必要なら検知する
  ↓
maskを作る
  ↓
インペイントする
  ↓
ナンバーを隠す
  ↓
画像を保存する
  ↓
DBを更新する
  ↓
結果を返す
```

このような処理は、API Gateway、ECS、Step Functions、S3、DBなどで司令塔を作り、その中からSageMaker Endpointを呼び出す構成が自然である。

## 今回のPJでの整理

今回のPJでは、MLOpsを以下の3つに分けて考えると整理しやすい。

### 1. データ取得から教師データ化

ここはMLOpsの一部だが、SageMakerだけで完結させる領域ではない。

主に必要になるものは以下。

- 外部データ取得処理
- 生データ保存
- 仮アノテーション
- 人間レビュー
- 教師データ化
- データセット管理

SageMakerは、Ground Truth、Processing Job、Batch Transformなどで一部を担える。

ただし、作業者のレビュー運用や外部データ取得処理は別途設計が必要である。

### 2. 教師データを用いたモデル学習・評価・デプロイ

ここがSageMakerの中心領域である。

今回のPJでSageMakerを使う主な理由はここにある。

主に使う候補は以下。

- Processing Job
- Training Job
- Pipelines
- Experiments / MLflow
- Model Registry
- Endpoint / Async Inference / Batch Transform / Serverless Inference
- Model Monitor

### 3. API化・業務利用

ここはSageMakerだけではなく、周辺サービスとの組み合わせが必要である。

主に必要になるものは以下。

- API Gateway
- ECS / Lambda
- Step Functions
- S3
- RDS / DynamoDB
- CloudWatch
- SageMaker Endpoint

SageMaker Endpointは、業務APIの中から呼び出されるモデル推論部品として扱う。

## 結論

SageMakerは、MLOpsのうち、モデル学習、評価、登録、デプロイ、監視を担う中心基盤として使える。

一方で、MLOps全体をSageMakerだけで完結させるのではなく、以下のように分担して考えるのがよい。

```text
データ取得・教師データ化
  → S3 / DB / Label Studio or Ground Truth / ECS / Step Functions

モデル学習・評価・登録・デプロイ・監視
  → SageMaker

API化・業務利用
  → API Gateway / ECS / Step Functions / DB / S3 / SageMaker Endpoint
```

つまり、今回のPJでは、SageMakerを「MLOps全体の全部入り基盤」としてではなく、**モデルを継続改善するための中核基盤**として提案するのが妥当である。

## 参照

- [Amazon SageMaker Pipelines](https://docs.aws.amazon.com/sagemaker/latest/dg/pipelines.html)
- [Amazon SageMaker Model Registry](https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html)
- [Amazon SageMaker Experiments](https://docs.aws.amazon.com/sagemaker/latest/dg/experiments.html)
- [Amazon SageMaker Model Monitor](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html)
- [Amazon SageMaker Data Capture](https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor-data-capture.html)
- [Amazon SageMaker metrics in CloudWatch](https://docs.aws.amazon.com/sagemaker/latest/dg/monitoring-cloudwatch.html)
- [Amazon SageMaker Ground Truth](https://docs.aws.amazon.com/sagemaker/latest/dg/sms.html)
- [Amazon SageMaker Ground Truth automated data labeling](https://docs.aws.amazon.com/sagemaker/latest/dg/sms-automated-labeling.html)
