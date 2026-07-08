# Zalando RESTful API Guidelines 要約

参照: https://opensource.zalando.com/restful-api-guidelines/

## 概要

Zalando RESTful API Guidelines は、API を一貫した品質で設計・公開・運用するための実務的なガイドである。

Google AIP が「リソース中心の設計」を整理しているのに対し、Zalando は「API をどう設計プロセスに乗せるか」「OpenAPI でどう仕様化するか」「API をプロダクトとしてどう扱うか」に重点がある。

今回の PJ では、将来的に AI 機能を API として外部提供する前提があるため、API を実装後に整理するのではなく、先に仕様として定義し、レビューしながら育てるという考え方が重要になる。

## まず押さえること

Zalando のガイドで今回重要なのは、以下である。

| 観点 | 内容 |
| --- | --- |
| API First | 実装より先に API 仕様を設計する |
| OpenAPI | API 仕様を OpenAPI として明文化する |
| API review | API を早い段階でレビューする |
| Business process | API は業務プロセスを表現する |
| Resource-oriented | URL はリソース中心に設計する |
| API as product | API を利用者向けのプロダクトとして扱う |

今回の PJ では、「とりあえずモデル Endpoint を作る」のではなく、「顧客が使う API として何を提供するのか」を先に整理する必要がある。

## API First とは何か

API First とは、実装より先に API 仕様を定義する考え方である。

Zalando のガイドでは、API を実装してから仕様を作るのではなく、まず OpenAPI で仕様を書き、レビューし、そこから実装することを求めている。

今回の PJ に置き換えると、以下の順番で進めるイメージである。

```text
機能要件を整理する
↓
API 単位を整理する
↓
OpenAPI で API 仕様を書く
↓
ファブリカ側 / CAWAL 側でレビューする
↓
実装する
```

いきなり実装から入ると、後から API の粒度や責務がぶれやすい。

## API First はウォーターフォールではない

Zalando のガイドでは、API First は「最初にすべてを完璧に決める」という意味ではないとしている。

API 仕様は、開発ライフサイクルの中で段階的に進化してよい。

ただし、重要なのは、実装後にレビューするのではなく、早い段階で API の形を共有してレビューすることである。

今回の PJ でも、最初から完全な API 仕様を作る必要はない。

まずは以下の粒度でよい。

```text
API 名
目的
入力
出力
同期 / 非同期
内部で使うモデルや処理
```

その後、OpenAPI 化して詳細化する。

## OpenAPI で仕様を作る

Zalando のガイドでは、API 仕様は OpenAPI で定義することを求めている。

OpenAPI は、API のパス、リクエスト、レスポンス、エラー、認証などを機械可読な形で記述する仕様である。

今回の PJ では、API 設計がある程度固まった段階で、以下を OpenAPI 化するのがよい。

```text
POST /vehicles/{vehicle_id}/images/{image_id}:process
POST /auction-sheets/{sheet_id}:extract
POST /inspection-certificates/{certificate_id}:extract
POST /vehicles/{vehicle_id}:generate-ad-copy
```

OpenAPI にすると、以下がやりやすくなる。

- レビューしやすい
- API の入力 / 出力が明確になる
- フロントエンドや外部連携側と認識を合わせやすい
- 将来的な外部提供時のドキュメントにしやすい
- モックや自動テストに使いやすい

## API specification と API implementation を分ける

Zalando のガイドでは、API specification と API implementation を分けて考えている。

| 用語 | 意味 |
| --- | --- |
| API specification | API の仕様書。OpenAPI で書かれる |
| API implementation | API を実際に動かす実装 |

今回の PJ では、以下のように分ける。

```text
API specification:
車両画像処理 API の入力・出力・エラー形式

API implementation:
ECS / Lambda / Step Functions / SageMaker Endpoint 呼び出しなどの実装
```

API 仕様は、内部実装が変わってもなるべく安定させる。

たとえば、内部の検知モデルが YOLO から別モデルに変わっても、外部 API の仕様は変えないのが理想である。

## API user manual を用意する

Zalando のガイドでは、OpenAPI 仕様に加えて、利用者向けの API user manual を用意することも推奨している。

API user manual には、以下を書くとよい。

- API の目的
- 使いどころ
- 具体的な利用例
- エラーケース
- 修正方法
- 注意点

今回の PJ では、API を外部提供するなら、OpenAPI だけでは不十分である。

たとえば車両画像処理 API なら、以下のような説明が必要になる。

```text
この API は、車両画像を受け取り、バナーやナンバープレートを処理した画像を返す。
広告画像や処理不能画像の場合は、処理せずにエラーまたは要確認ステータスを返す。
```

利用者はモデルの内部構造ではなく、業務上どう使えばよいかを知りたい。

## Complete business processes をモデル化する

Zalando のガイドでは、API は完全な業務プロセスを表すべきとしている。

これは今回の PJ にかなり重要である。

つまり、以下のように薄い内部処理 API だけを外に出すのは避けた方がよい。

```text
POST /classify
POST /detect
POST /segment
POST /inpaint
```

これだと、利用者側が処理順序や条件分岐を理解して組み合わせる必要がある。

代わりに、業務プロセスとして以下のように提供する方が自然である。

```text
POST /vehicles/{vehicle_id}/images/{image_id}:process
```

この API の内部で、分類、検知、セグメンテーション、インペイントを必要に応じて実行する。

## Thin wrapper around database を避ける

Zalando のガイドでは、API を DB の薄いラッパーにしないことが重要とされている。

今回の PJ では、DB テーブルやモデル出力をそのまま API にしない方がよい。

避けたい例:

```text
GET /classification-results/{id}
GET /detection-results/{id}
GET /segmentation-results/{id}
GET /inpainting-results/{id}
```

よい例:

```text
GET /vehicle-images/{image_id}/processing-result
```

内部では複数のモデル出力があっても、利用者には業務上意味のある結果として見せる。

## リソースとサブリソースをパスで表現する

Zalando のガイドでは、リソースとサブリソースを URL パスで表現することを推奨している。

例:

```text
/resources/{resource_id}/sub-resources/{sub_resource_id}
```

今回の PJ では以下のように使える。

```text
/vehicles/{vehicle_id}/images/{image_id}
/vehicles/{vehicle_id}/ad-copies/{ad_copy_id}
/auction-sheets/{sheet_id}/extraction-result
```

ただし、階層を深くしすぎると扱いにくくなるため、必要以上にネストしない。

## API audience を意識する

Zalando のガイドでは、API の利用者を意識することが重要である。

今回の PJ では、API には少なくとも以下の利用者があり得る。

| 利用者 | API の見せ方 |
| --- | --- |
| 自社 Web アプリ | 内部 API として使う |
| ファブリカ社内システム | 業務 API として使う |
| 販売店など外部顧客 | 外部公開 API として使う |
| バッチ処理 / ジョブ | 内部処理 API として使う |

最初は内部 API として作ってもよいが、将来的に外部公開する可能性がある API は、最初から外部提供を意識した入力・出力にしておくとよい。

## 命名とデータ構造の一貫性

Zalando のガイドでは、フィールド名やデータ構造の一貫性も重視している。

今回の PJ では、以下のような命名を揃えるとよい。

| 項目 | 例 |
| --- | --- |
| ID | `vehicle_id`, `image_id`, `job_id` |
| URL | `image_url`, `processed_image_url` |
| 状態 | `status` |
| エラー理由 | `error_reason` |
| 作成日時 | `created_at` |
| 更新日時 | `updated_at` |

モデルごとにバラバラな JSON を返すのではなく、API として統一したレスポンス形式に寄せる。

## 今回の PJ への当てはめ

Zalando の考え方を今回の PJ に当てはめると、以下になる。

### API 設計プロセス

```text
機能要件を整理する
↓
API 単位をリソース / 業務プロセス単位で整理する
↓
API 仕様を OpenAPI で書く
↓
ファブリカ側とレビューする
↓
実装する
↓
利用状況や課題に応じて API を改善する
```

### API 単位

外部に見せる API は、モデル単位ではなく業務プロセス単位にする。

```text
車両画像処理 API
出品票読取 API
車検証読取 API
展開図読取 API
広告文生成 API
```

内部では、必要に応じて以下を呼ぶ。

```text
分類モデル
検知モデル
セグメンテーションモデル
インペイント処理
OCR
VLM
文章生成
```

## 今回の API 設計で使う判断基準

今回の PJ では、以下の順番で API を整理するのがよい。

1. 誰が使う API かを決める
2. 何の業務プロセスを完結させる API かを決める
3. その API が扱うリソースを決める
4. 入力と出力を決める
5. 同期処理か非同期処理かを決める
6. OpenAPI で仕様を書く
7. 利用者にレビューしてもらう
8. 実装する

## 具体例

### 車両画像処理 API

目的:

```text
車両画像を受け取り、必要な加工を行い、処理済み画像と処理結果を返す。
```

API:

```text
POST /vehicles/{vehicle_id}/images/{image_id}:process
```

内部処理:

```text
画像種別分類
バナー検知
ナンバー検知
セグメンテーション
インペイント
ぼかし / 塗りつぶし
```

利用者に見せるもの:

```text
処理済み画像URL
処理ステータス
処理内容
エラー理由
```

### 出品票読取 API

目的:

```text
出品票画像を受け取り、出品に必要な構造化データを返す。
```

API:

```text
POST /auction-sheets/{sheet_id}:extract
```

内部処理:

```text
画像補正
テンプレート判定
OCR
VLM
JSON 変換
マスタデータ照合
```

利用者に見せるもの:

```text
車両情報
評価点
傷情報
展開図情報
構造化 JSON
```

## まとめ

Zalando のガイドから今回の PJ に使える要点は以下である。

- API は実装より先に仕様を設計する
- API 仕様は OpenAPI で管理する
- API はモデル単位ではなく、業務プロセス単位で設計する
- API を DB やモデル出力の薄いラッパーにしない
- 利用者が理解しやすいリソース、入力、出力にする
- 外部提供を見据える API は、最初からプロダクトとして設計する

今回の PJ では、まず API 単位を業務プロセス別に整理し、その後 OpenAPI として仕様化するのが自然である。
