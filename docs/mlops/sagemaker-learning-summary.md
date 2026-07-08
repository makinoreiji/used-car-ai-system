# SageMaker 仕様学習まとめ

## 概要

SageMakerを、今回の中古車AI基盤でどのように使えるかを学習するための資料。

結論として、SageMakerは「モデルを育てるための中心基盤」として使うのがよい。

ただし、データ取得、教師データ化、業務API化、外部連携までSageMakerだけで担うのではなく、S3、DB、ECS、Step Functions、API Gatewayなどと組み合わせる前提で考える。

## まず押さえること

SageMakerは、機械学習モデルの開発、学習、評価、デプロイ、監視を行うためのAWSマネージドサービスである。

今回のPJでは、以下のようなモデルを継続改善する基盤として候補になる。

- 画像分類モデル
- 物体検知モデル
- セグメンテーションモデル
- インペイントモデル

つまり、SageMakerは「モデルそのものを管理・改善する場所」として考える。

## 全体の理解

SageMakerで中心的に扱う流れは以下。

```text
教師データを用意する
  ↓
学習用データに整える
  ↓
モデルを学習する
  ↓
モデルを評価する
  ↓
良いモデルを登録する
  ↓
推論できる形にデプロイする
  ↓
運用中のモデルを監視する
```

このうち、SageMakerが特に得意なのは、教師データが用意された後の「学習・評価・デプロイ」である。

## SageMakerでできること

### 1. 開発環境を用意できる

SageMaker Studio / Unified Studio を使うと、AWS上にNotebookや開発環境を用意できる。

これにより、個人PCや個人Notebookに依存せず、会社として管理できる開発環境を作りやすい。

### 2. 学習前の処理をジョブ化できる

SageMaker Processing Job を使うと、学習前の処理をジョブとして実行できる。

今回のPJでは、以下に使える。

- 画像リサイズ
- train / validation / test の作成
- Label Studio export の変換
- YOLO形式などへの変換
- 評価結果の集計
- 誤分類画像の抽出

### 3. モデルを学習できる

SageMaker Training Job を使うと、AWS上の計算環境でモデルを学習できる。

今回のPJでは、以下のようなモデル学習に使える。

- ResNet50
- YOLO
- DeepLab
- LaMa

PyTorchやTensorFlowなどの標準的な環境はSageMakerが用意したコンテナを使える。

特殊な依存関係がある場合は、自前Dockerコンテナを使う。

### 4. 学習フローを自動化できる

SageMaker Pipelines を使うと、前処理、学習、評価、モデル登録までの流れを自動化できる。

今回のPJでは、以下のような流れを標準化できる。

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

### 5. 学習結果を管理できる

SageMaker Experiments / MLflow を使うと、学習時の設定や評価結果を管理できる。

管理したい情報は以下。

- どのデータで学習したか
- どのコードで学習したか
- どの設定で学習したか
- 精度がどう変化したか
- どのモデルが一番良かったか

### 6. モデルを登録・管理できる

SageMaker Model Registry を使うと、学習済みモデルをバージョン管理できる。

今回のPJでは、以下のような管理に使う。

- 分類モデル v1 / v2 / v3
- 検知モデル v1 / v2 / v3
- セグメンテーションモデル v1 / v2 / v3
- 本番反映してよいモデルかどうか

### 7. モデルを推論APIとしてデプロイできる

SageMaker Endpoint を使うと、学習済みモデルを推論できる状態にできる。

代表的な方式は以下。

| 方式 | 向いている用途 |
| --- | --- |
| Real-time Endpoint | 画面やAPIから即時に結果を返したい |
| Asynchronous Inference | 画像処理など少し時間がかかる推論 |
| Batch Transform | 大量画像をまとめて推論する |
| Serverless Inference | 呼び出し頻度が少ない推論 |

### 8. モデルを監視できる

SageMaker Model Monitor を使うと、本番モデルの入力や推論結果の変化を監視できる。

今回のPJでは、以下を見る候補になる。

- 入力画像の傾向が変わっていないか
- 分類結果の分布が変わっていないか
- 推論品質が落ちていないか
- 再学習が必要な兆候があるか

## SageMakerだけでは担わないこと

SageMakerはモデル基盤であり、業務アプリ全体の基盤ではない。

そのため、以下は別サービスと組み合わせる。

| やりたいこと | 候補サービス |
| --- | --- |
| 画像・書類・教師データを保存する | S3 |
| データセット履歴を管理する | SageMaker Lakehouse / Apache Iceberg / Glue |
| 車両・ジョブ・レビュー状態を管理する | RDS / DynamoDB |
| アノテーション作業UIを作る | Label Studio / SageMaker Ground Truth / Roboflow |
| 外部APIの入口を作る | API Gateway |
| 業務ロジックを実行する | ECS / Lambda |
| 長い処理や分岐を制御する | Step Functions |
| APIキーなどを管理する | Secrets Manager |

## 3つのフローでの位置づけ

### 1. データ取得〜教師データ化

ここはSageMakerだけでは完結しない。

外部サイトや業務データから画像・書類を取得し、仮アノテーション、人間レビュー、教師データ化までを行う。

SageMakerは、一括仮アノテーションや前処理では使えるが、レビューUIや作業管理は別途必要になる。

### 2. 教師データを用いたモデル学習・評価・デプロイ

ここがSageMakerの中心領域。

教師データを使ってモデルを学習し、評価し、良いモデルを登録し、推論できる状態にする。

今回のPJでSageMakerを提案する主な理由はここにある。

### 3. API化・業務利用

ここもSageMakerだけでは完結しない。

外部APIや業務APIとして提供するには、API Gateway、ECS、DB、S3、Step Functionsなどが必要になる。

SageMaker Endpointは、ECSなどから呼び出される「モデル推論部品」として使うのが自然。

## デプロイ方式の使い分け

| 方式 | 使う場面 |
| --- | --- |
| Real-time Endpoint | 即時レスポンスが必要で、呼び出し頻度もある程度ある |
| Asynchronous Inference | インペイントなど、少し重い画像処理 |
| Batch Transform | 大量画像への仮アノテーション、過去データの再解析 |
| Serverless Inference | PoCや低頻度の推論API |

選び方は、利用頻度、処理時間、レスポンス要件で決める。

## コストで見るべきポイント

SageMakerは従量課金である。

特に注意するのは以下。

- GPU学習は高くなりやすい
- Real-time Endpointは常時起動するとコストが出やすい
- 大量処理はBatch Transformに寄せるとよい場合がある
- 低頻度APIはServerless Inferenceが候補になる
- インペイントのような重い処理は非同期化を検討する

## 現時点の理解

今回のPJでは、SageMakerを以下のように位置づける。

```text
SageMaker
= モデルを育てる基盤

ECS / API Gateway / Step Functions
= モデルを呼び出して業務APIとして使う基盤

S3 / DB
= データと状態を管理する基盤
```

一言で言うと、SageMakerは「AIモデルを作る・育てる・管理する場所」であり、業務アプリ全体を作る場所ではない。

## 次に学ぶこと

次は、SageMakerの各機能をもう少し具体的に見る。

優先順は以下。

1. Processing Job
2. Training Job
3. Pipelines
4. Experiments / MLflow
5. Model Registry
6. Endpoint / Batch Transform / Serverless Inference
7. Model Monitor

