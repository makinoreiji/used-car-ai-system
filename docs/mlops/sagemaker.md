# SageMaker仕様書

## 全体像

Amazon SageMaker AIは、機械学習モデルの開発、学習、評価、デプロイ、監視を行うためのAWSのマネージドサービスである。

今回PJでは、分類、検知、セグメンテーション、インペイントなどのモデルを継続的に改善する必要がある。そのため、SageMakerは「モデル開発・学習を標準化するための中心サービス」として候補になる。

SageMakerで担当できる範囲は、主に以下である。

```text
データ準備
  ↓
モデル学習
  ↓
モデル評価
  ↓
モデル登録
  ↓
モデルデプロイ
  ↓
モデル監視
```

## できること

### 開発環境を用意できる

SageMaker Studio / Unified Studio を使うと、Notebookや開発環境をAWS上に用意できる。

ローカルPCや個人Notebookに依存せず、チームで共通の開発・実験環境を持ちやすい。

今回PJでは、駒沢さんの手元作業を会社として管理できる開発環境へ移す候補になる。

### 前処理・評価処理をジョブ化できる

SageMaker Processing Jobs を使うと、画像の前処理、アノテーション変換、データ分割、評価レポート作成などをジョブとして実行できる。

今回PJでは、以下のような処理に使える。

- 画像リサイズ
- train / val / test の作成
- Label Studio export の学習形式変換
- YOLO形式への変換
- 評価結果の集計
- 誤分類・失敗画像の抽出

### モデルを学習できる

SageMaker Training Jobs を使うと、学習処理をAWS上の計算環境で実行できる。

PyTorchやTensorFlowなどの一般的なフレームワークは、SageMakerが用意するコンテナを使える。特殊な依存関係がある場合は、自前Dockerコンテナを使うこともできる。

今回PJでは、以下のようなモデル学習に使える。

- ResNet50
- YOLO
- DeepLab
- LaMa
- その他の画像認識モデル

### 学習フローを自動化できる

SageMaker Pipelines を使うと、データ準備、学習、評価、モデル登録、デプロイまでの流れを自動化できる。

今回PJでは、以下のような流れを標準化する候補になる。

```text
教師データを取得
  ↓
学習データ形式に変換
  ↓
モデル学習
  ↓
モデル評価
  ↓
基準を満たしたモデルを登録
```

### 学習結果を管理できる

SageMaker Experiments またはMLflow連携を使うと、学習時のパラメータ、設定、評価結果、成果物を管理できる。

今回PJでは、以下を記録する用途になる。

- どのデータで学習したか
- どのコードで学習したか
- どの設定で学習したか
- 精度がどう変わったか
- どのモデルが良かったか

### モデルを登録・承認できる

SageMaker Model Registry を使うと、学習済みモデルをバージョン管理できる。

また、評価結果やメタデータを紐づけ、モデルを本番に出してよいかを管理できる。

今回PJでは、以下のような管理に使える。

- ResNet分類モデル v1 / v2 / v3
- YOLO検知モデル v1 / v2 / v3
- DeepLabセグメンテーションモデル v1 / v2 / v3
- 本番反映してよいモデルかどうか

### モデルの説明情報を残せる

SageMaker Model Cards を使うと、モデルの用途、学習データ、評価結果、制約、リスクなどを文書化できる。

今回PJでは、以下を残す用途になる。

- このモデルは何を判定するためのものか
- どのデータで学習したか
- どの評価結果だったか
- どのケースでは使うべきでないか
- 本番利用時の注意点は何か

### モデルをAPIとしてデプロイできる

SageMaker Endpoint を使うと、学習済みモデルを推論APIとしてデプロイできる。

用途に応じて、以下を使い分ける。

| 方式 | 向いている用途 |
| --- | --- |
| Real-time Endpoint | 画面やAPIから即時に結果が欲しい |
| Asynchronous Inference | 画像処理のように少し時間がかかる推論 |
| Batch Transform | 大量画像をまとめて処理する |
| Serverless Inference | 呼び出し頻度が少ない、または読みにくい推論 |

今回PJでは、外部アプリやused-car-ai-systemから画像を渡し、分類・検知・加工結果を返すAPIの候補になる。

### Dockerコンテナで学習・推論できる

SageMakerは、学習や推論でDockerコンテナを使う。

SageMakerが用意したコンテナを使うことも、自前で作ったDockerコンテナを使うこともできる。

今回PJでは、「どこにでもデプロイできるようにしたい」という方針があるため、モデル本体、推論コード、前処理、後処理をDocker化しておくのが重要である。

```text
モデル本体
推論コード
前処理
後処理
依存ライブラリ
Dockerfile
```

これをコンテナ化しておけば、SageMakerだけでなく、ECS、EKS、AWS Batch、EC2などにも載せ替えやすい。

### モデルを監視できる

SageMaker Model Monitor を使うと、本番環境のモデルについて、入力データや推論品質の変化を監視できる。

今回PJでは、以下のような観点で使える可能性がある。

- 入力画像の傾向が変わっていないか
- 分類結果の分布が変わっていないか
- 推論品質が落ちていないか
- 再学習が必要な兆候があるか

ただし、画像そのものの品質監視は追加実装が必要になる可能性がある。

## できないこと

### データ保存の正本にはならない

SageMakerはモデル開発・学習・デプロイのサービスであり、画像や教師データの正本保存場所ではない。

データ保存は `Amazon S3` に委託する。

```text
画像データ
教師データ
評価結果
モデル成果物
  ↓
S3に保存
```

### データ管理・テーブル管理を単独では担わない

SageMaker単体で、Apache Icebergのようなデータレイク管理を完結させるものではない。

データ管理は `S3 + Apache Iceberg + AWS Glue / Athena / SageMaker Lakehouse` に委託する。

### コード管理の正本にはならない

SageMaker上で開発はできるが、コードの正本管理はGitHubに置くのが自然である。

コード管理は `GitHub` に委託する。

```text
train.py
eval.py
dataextractor.py
Dockerfile
  ↓
GitHubで管理
```

SageMaker側では、どのGit commitで学習したかをメタデータとして記録する。

### タスク別データ管理DBにはならない

SageMakerは、タスク別データセット、処理ステータス、レビュー状態、ジョブ状態などを管理する業務DBではない。

タスク管理やメタデータ管理は `RDS PostgreSQL`、`Aurora PostgreSQL`、`DynamoDB` などに委託する。

Supabaseを使う案がある場合、AWSに寄せるならRDS / Auroraが近い。

### アノテーション作業UIの本命とは限らない

SageMaker Ground Truth はデータラベリングに使えるが、今回PJで必要な作業者フローやレビューUIに最適かは別途検討が必要である。

アノテーション作業UIは、`Label Studio`、`SageMaker Ground Truth`、`Roboflow` などに委託する。

SageMakerは、確定した教師データを受け取り、学習・評価に使う役割として考える。

### 複雑な業務ワークフロー制御は単独では担わない

SageMaker Pipelines はML開発フローには向いているが、業務システム全体の分岐や複数APIの制御をすべて担うものではない。

たとえば以下のような業務フローは、`AWS Step Functions` やアプリケーション側に委託する。

```text
画像アップロード
  ↓
分類
  ↓
外装なら検知
  ↓
加工できるならインペイント
  ↓
危ない画像はレビュー送り
```

### 外部公開APIの認証・認可を単独では担わない

SageMaker Endpointは推論APIとして使えるが、外部公開APIとしての認証、認可、入力チェック、レート制限、ユーザー管理を単独で担うものではない。

外部公開APIは `API Gateway`、`ALB`、`Backend API` に委託する。

```text
Frontend / 外部システム
  ↓
API Gateway / Backend API
  ↓
SageMaker Endpoint
```

### すべての推論をLambdaだけで置き換えるものではない

SageMakerを使う場合、画像モデルの推論本体はSageMaker EndpointやBatch Transformに載せるのが自然である。

Lambdaは、軽い処理やジョブ起動に委託する。

たとえば以下。

- S3アップロードをきっかけに処理を起動する
- SageMaker推論ジョブを呼び出す
- 結果をDBに保存する
- 軽い前処理を行う

YOLO、DeepLab、LaMaのような重い画像モデルの本体をLambdaに載せるのは、まず本命にしない。

### W&BやHugging Faceの完全代替になるとは限らない

SageMaker Experiments、Model Registry、Model Cardsで、学習管理やモデル管理はできる。

ただし、W&BやHugging Faceの方がチームにとって使いやすい場合もある。

その場合は、以下のように役割分担する。

| やりたいこと | SageMakerでやる場合 | 外部サービスを使う場合 |
| --- | --- | --- |
| 学習管理 | SageMaker Experiments / MLflow | W&B |
| モデル管理 | SageMaker Model Registry | Hugging Face |
| モデル説明 | SageMaker Model Cards | README / model card |

### 完全にクラウド非依存にはならない

SageMakerを使うと、学習・評価・デプロイの運用はAWSに寄る。

ただし、自前Dockerコンテナでモデルを作っておけば、SageMakerだけに閉じず、ECS、EKS、AWS Batch、EC2、他クラウドへ移しやすくなる。

ポータビリティを重視するなら、SageMaker専用コードに寄せすぎず、以下を分離しておく必要がある。

- モデル本体
- 推論コード
- 前処理
- 後処理
- Dockerfile
- 学習設定

## 詳細

### SageMakerを中心にしたMLOps構成

SageMaker中心で考える場合、基本構成は以下。

```text
S3
  ↓
SageMaker Processing
  ↓
SageMaker Training
  ↓
SageMaker Evaluation
  ↓
SageMaker Model Registry
  ↓
SageMaker Endpoint / Batch Transform
  ↓
Model Monitor / CloudWatch
```

今回PJでは、この流れを分類、検知、セグメンテーション、インペイントの各モデルに適用できるかを見る。

### データ準備

データはS3に保存する。

SageMaker Processing Jobsで、S3上のデータを読み込み、学習用データセットへ変換する。

今回PJでは、以下を処理対象にする。

- 生画像
- 確定アノテーション
- LLM/VLM仮アノテーション
- train / val / test split
- manifest json
- 評価結果

### モデル学習

SageMaker Training Jobsでは、学習コードとデータを指定して学習ジョブを起動する。

学習結果のモデル成果物はS3に保存される。

今回PJでは、各モデルで以下のような学習ジョブを作ることが考えられる。

| タスク | 学習対象 |
| --- | --- |
| 分類 | ResNet50 |
| 検知 | YOLO |
| セグメンテーション | YOLO Segment / DeepLab |
| インペイント | LaMa |

### 評価

評価はSageMaker Processing JobsまたはPipelines内の評価ステップで行う。

見るべきものは、モデルごとに異なる。

| タスク | 評価観点 |
| --- | --- |
| 分類 | accuracy, precision, recall, F1-score, 誤分類例 |
| 検知 | precision, recall, mAP, bboxの位置精度 |
| セグメンテーション | IoU, mask precision, mask recall, 後続処理に使えるか |
| インペイント | 掲載可能な画像になっているか、車体が壊れていないか |

インペイントのように数値化しにくいものは、最終的な掲載可否や人間レビュー結果も評価に含める。

### モデル登録

評価基準を満たしたモデルはModel Registryに登録する。

登録時には、以下を紐づける。

- モデルファイル
- 学習コードのGit commit
- 学習設定
- 学習データ
- 評価結果
- 承認ステータス

これにより、どのモデルを本番に出したか、後から追跡しやすくなる。

### デプロイ

SageMakerでは、用途に応じてデプロイ方式を選ぶ。

| 方式 | 向いている用途 |
| --- | --- |
| Real-time Endpoint | 画面やAPIから即時に推論する |
| Asynchronous Inference | 画像処理など少し時間がかかる推論 |
| Batch Transform | 大量画像をまとめて推論する |
| Serverless Inference | 呼び出し頻度が少ない推論 |

今回PJでは、リアルタイムAPIにするのか、バッチ処理にするのかを機能単位で分けて考える必要がある。

### 監視

SageMaker Model Monitorは、本番推論の入力・出力を監視し、学習時と比べて傾向が変わっていないかを見る。

ただし、画像入力そのものの詳細な品質監視は自動で何でもできるわけではない。

たとえば、以下は追加設計が必要になる。

- 画像が暗い
- 画像が粗い
- 車体が小さすぎる
- バナーが車体に重なっている
- インペイント後に車体が壊れている

このあたりは、評価ジョブや人間レビュー結果と組み合わせて見る。

### Docker化とポータビリティ

SageMakerはDockerコンテナを使って学習・推論を行う。

そのため、最初からDocker化しておくと、SageMaker以外にも載せ替えやすい。

```text
Docker image
  ↓
SageMaker
ECS
EKS
AWS Batch
EC2
```

今回PJでは、「SageMakerでしか動かないモデル」にするのではなく、Docker化しておき、SageMakerは実行先の1つとして扱うのがよい。

### 今回PJでの使い方の仮説

現時点では、以下のように使うのが自然。

```text
S3:
  生画像・教師データ・評価結果・モデル成果物を保存

GitHub:
  学習コード・評価コード・Dockerfileを管理

SageMaker Processing:
  データ変換・評価・レポート作成

SageMaker Training:
  モデル学習

SageMaker Pipelines:
  学習・評価・登録フローの自動化

SageMaker Model Registry:
  モデルのバージョン管理・承認

SageMaker Endpoint / Batch Transform:
  推論

CloudWatch / Model Monitor:
  ログ・品質監視
```

ただし、以下はSageMaker外に置く。

```text
コード正本:
  GitHub

画像・教師データ正本:
  S3

業務DB:
  RDS / Aurora / DynamoDB

外部API:
  API Gateway / Backend API

複雑な業務フロー:
  Step Functions / アプリケーション側
```

## 参考

- Amazon SageMaker AI: https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html
- Amazon SageMaker Studio: https://docs.aws.amazon.com/sagemaker/latest/dg/studio-updated.html
- SageMaker Docker containers: https://docs.aws.amazon.com/sagemaker/latest/dg/docker-containers.html
- SageMaker Training custom containers: https://docs.aws.amazon.com/sagemaker/latest/dg/your-algorithms-training-algo.html
- SageMaker custom inference code: https://docs.aws.amazon.com/sagemaker/latest/dg/your-algorithms-inference-code.html
- SageMaker Pipelines: https://docs.aws.amazon.com/sagemaker/latest/dg/pipelines.html
- SageMaker Model Registry: https://docs.aws.amazon.com/sagemaker/latest/dg/model-registry.html
- SageMaker Model Cards: https://docs.aws.amazon.com/sagemaker/latest/dg/model-cards.html
- SageMaker Model Monitor: https://docs.aws.amazon.com/sagemaker/latest/dg/model-monitor.html
- SageMaker Ground Truth: https://docs.aws.amazon.com/sagemaker/latest/dg/sms.html
- SageMaker Real-time inference: https://docs.aws.amazon.com/sagemaker/latest/dg/realtime-endpoints.html
- SageMaker Batch Transform: https://docs.aws.amazon.com/sagemaker/latest/dg/batch-transform.html
- MLOps overview paper: https://arxiv.org/abs/2205.02302
