# used-car-ai-system 機能要件に対するAWSサービス整理

## 概要

`used-car-ai-system` の機能要件を満たすために、AWS上でどのサービスを使うべきかを整理する。

結論として、SageMakerだけでは足りない。

SageMakerは、AIモデルの開発・学習・評価・推論基盤としては中心にできる。一方で、車両取込、業務フロー制御、データ保存、画面/API提供、外部DB連携、設定管理などは、SageMakerではなく周辺AWSサービスで担う必要がある。

## 結論

構成の中心は以下。

| 役割 | AWSサービス |
| --- | --- |
| 画像・書類・解析結果の保存 | S3 |
| 車両・ジョブ・設定・出力履歴の管理 | RDS / Aurora または DynamoDB |
| AIモデルの開発・学習・評価・デプロイ | SageMaker AI |
| AI/業務処理のワークフロー制御 | Step Functions |
| アプリ向けAPIの提供 | API Gateway + ECS / Lambda |
| 重めの業務API・推論API | ECS / SageMaker Endpoint |
| 軽い非同期処理 | Lambda |
| 外部サービス連携の秘密情報管理 | Secrets Manager |
| ログ・監視 | CloudWatch |

## SageMakerだけで問題ないか

SageMakerだけでは問題ないとは言えない。

SageMakerで担当すべきなのは、主にAI/MLに閉じた領域である。

- 学習データの前処理
- モデル学習
- モデル評価
- モデル登録
- 推論エンドポイント
- バッチ推論
- モデル監視

一方で、以下はSageMakerの担当外として考えた方がよい。

- 画面から車両を取り込む
- アップロード画像を保存する
- 車両一覧やステータスを管理する
- 人間の確認・修正結果を保存する
- 外部DBへ出力する
- APIキーや連携先設定を管理する
- 出力履歴を管理する
- 業務フロー全体を制御する

つまり、SageMakerは「モデル基盤」であり、業務アプリ全体のバックエンドではない。

## 機能要件別のサービス整理

| 機能要件 | 主に使うAWSサービス | 理由 |
| --- | --- | --- |
| 車両取込 | API Gateway / ECS or Lambda / S3 | 画面から画像・書類を受け取り、S3に保存する必要がある |
| 在庫管理 | API Gateway / ECS / RDS or DynamoDB | 車両一覧、検索、ステータス管理はアプリDBの責務 |
| 車両情報解析 | Step Functions / SageMaker / Bedrock / 外部API連携 | 書類OCR、車両特定、カタログ照合など複数処理を順番に実行する必要がある |
| 展開図・状態管理 | ECS / RDS or DynamoDB / S3 / SageMaker | 損傷位置・種類・サイズなどの構造データと画像を管理する必要がある |
| 画像・キャプション管理 | S3 / RDS or DynamoDB / SageMaker or Bedrock | 画像本体、画像種別、並び順、キャプションを分けて管理する必要がある |
| 広告文・セールスポイント生成 | Bedrock / ECS / RDS or DynamoDB | 文章生成は生成AI/API側で行い、結果はアプリDBに保存する |
| 出力・DB連携 | Step Functions / ECS or Lambda / Secrets Manager | 複数の外部DB・広告媒体・CSV出力を安全に実行する必要がある |
| API提供 | API Gateway / ECS / RDS or DynamoDB | 正規化済み車両データをREST APIで外部提供する必要がある |
| 設定管理 | RDS or DynamoDB / Secrets Manager | 連携先設定とAPIキーなどの秘密情報を分けて管理する必要がある |
| 出力履歴 | RDS or DynamoDB / CloudWatch | 外部連携の成功・失敗・再実行状態を追跡する必要がある |

## 推奨構成

### 1. データ保存

画像・書類・展開図・生成済み画像などのファイルは `S3` に保存する。

車両情報、解析ステータス、損傷情報、画像メタデータ、広告文、出力履歴などの構造データは `RDS / Aurora` または `DynamoDB` に保存する。

まずは、業務データの関係性が多いため `RDS / Aurora` を第一候補にする。大量イベントログやジョブ状態のようにシンプルなキーアクセスが中心なら `DynamoDB` も候補になる。

### 2. AI/ML基盤

モデル開発・学習・評価・デプロイは `SageMaker AI` を中心にする。

具体的には以下を担当させる。

- 画像分類モデルの学習
- 検知モデルの学習
- セグメンテーションモデルの学習
- モデル評価
- モデルバージョン管理
- 推論エンドポイント
- バッチ推論

学習・評価の標準化が主目的であれば、SageMakerを使う価値は高い。

### 3. 業務フロー制御

車両取込後の処理は `Step Functions` で制御する。

例:

1. 画像・書類を受け取る
2. S3に保存する
3. 書類OCRを実行する
4. 車両特定を行う
5. カタログ照合を行う
6. 画像解析を行う
7. キャプション・広告文を生成する
8. 要確認 / 出力可能 / エラーに振り分ける

SageMaker PipelinesはML開発フローには向くが、車両取込後の業務フロー全体を制御する用途ではStep Functionsの方が自然である。

### 4. アプリ/API基盤

画面から呼ばれる業務APIは `API Gateway + ECS` を第一候補にする。

理由は、車両管理、検索、詳細更新、出力連携などは通常の業務APIであり、SageMakerに載せるものではないため。

軽い処理やイベント処理だけなら `Lambda` でもよい。ただし、画像処理や外部連携を含む重めの処理は `ECS` の方が扱いやすい。

### 5. 生成AI

広告文・キャプション生成、判断理由生成、レビュー補助などは `Bedrock` を候補にする。

ただし、画像分類・検知・セグメンテーション・インペイントの実処理は、速度とコストを考えると専用モデルをSageMaker/ECS上で動かす方がよい。

## SageMakerの使いどころ

| 用途 | SageMakerを使うか |
| --- | --- |
| モデル学習 | 使う |
| モデル評価 | 使う |
| モデル登録・バージョン管理 | 使う |
| バッチ推論 | 使う |
| リアルタイム推論 | 候補。要件次第でSageMaker EndpointまたはECS |
| 車両取込API | 使わない |
| 車両一覧API | 使わない |
| 外部DB出力 | 使わない |
| 設定管理 | 使わない |
| 出力履歴管理 | 使わない |

## 初期構成案

V0では、以下の構成が現実的。

```text
Frontend
  ↓
API Gateway
  ↓
ECS Backend
  ├─ S3: 画像・書類保存
  ├─ RDS/Aurora: 車両・解析結果・設定・履歴
  ├─ Step Functions: 取込後の解析フロー
  ├─ SageMaker: モデル学習・評価・推論
  ├─ Bedrock: 広告文・キャプション生成
  └─ Secrets Manager: 外部APIキー
```

## 現時点の方針

モデル開発・学習の標準化は `SageMaker` を中心に考える。

ただし、`used-car-ai-system` の機能要件全体を満たすには、SageMakerだけではなく、業務アプリ基盤として `API Gateway / ECS / S3 / RDS / Step Functions` を組み合わせる必要がある。

したがって、今後の整理は以下の2層に分ける。

1. 業務アプリ基盤
   - 取込、一覧、詳細、レビュー、出力、設定を扱う
2. AI/ML基盤
   - 学習、評価、推論、モデル管理を扱う

この切り分けを前提に、API設計とAWS構成を詰める。

## 参照

- [Amazon SageMaker](https://aws.amazon.com/sagemaker/)
- [Amazon SageMaker Pipelines](https://docs.aws.amazon.com/sagemaker/latest/dg/pipelines.html)
- [Amazon S3](https://aws.amazon.com/s3/)
- [AWS Step Functions](https://aws.amazon.com/step-functions/)
- [Amazon API Gateway](https://aws.amazon.com/api-gateway/)
- [Amazon ECS](https://aws.amazon.com/ecs/)
