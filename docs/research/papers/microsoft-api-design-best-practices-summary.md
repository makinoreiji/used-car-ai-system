# Microsoft Web API Design Best Practices 要約

参照: https://learn.microsoft.com/en-us/azure/architecture/best-practices/api-design

## 概要

Microsoft の Web API design best practices は、RESTful Web API を実務で設計するための基本方針を整理している。

要点は、API を内部実装ではなく、利用者が扱うリソースを中心に設計すること、標準 HTTP メソッドを正しく使うこと、URI をわかりやすく保つこと、クライアントとサービスを疎結合にすることである。

今回の PJ では、モデル Endpoint をそのまま公開 API にするのではなく、車両画像、出品票、車検証、解析結果などの業務リソースを中心に API を設計するための参考になる。

## まず押さえること

RESTful API は、以下を重視する。

| 観点 | 意味 |
| --- | --- |
| Platform independence | クライアントが内部実装を知らなくても API を使える |
| Loose coupling | クライアントとサービスが独立して変更しやすい |
| Resource-based design | API をリソース中心に設計する |
| Stateless request | 各リクエストを独立して処理する |
| Standard HTTP methods | GET / POST / PUT / PATCH / DELETE を意味に合わせて使う |

今回の PJ に置き換えると、外部利用者には SageMaker Endpoint や YOLO などの内部構成を見せず、業務上の操作として API を提供するのが自然である。

## API はリソース中心に設計する

Microsoft の資料では、REST API はリソースを中心に組み立てるとされている。

リソースとは、クライアントがアクセスできる対象である。

今回の PJ では、たとえば以下がリソース候補になる。

| リソース | 説明 |
| --- | --- |
| vehicles | 車両 |
| vehicle-images | 車両画像 |
| auction-sheets | オークション出品票 |
| inspection-certificates | 車検証 |
| analysis-results | 解析結果 |
| processing-jobs | 非同期処理ジョブ |
| ad-copies | 広告文 |

API を考えるときは、先に「何を処理するか」ではなく、「何を扱うか」を決める。

## URI は名詞で設計する

Microsoft の資料では、URI は操作ではなくリソースを表す名詞にすることが推奨されている。

たとえば、以下のように考える。

| 避けたい例 | よい例 |
| --- | --- |
| `/create-order` | `/orders` |
| `/process-image` | `/vehicle-images/{image_id}:process` |
| `/extract-auction-sheet` | `/auction-sheets/{sheet_id}:extract` |

HTTP メソッド側が操作を表すため、URI に動詞を入れすぎない。

今回の PJ では、以下のように整理できる。

```text
POST /vehicles/{vehicle_id}/images
POST /vehicles/{vehicle_id}/images/{image_id}:process
GET /vehicles/{vehicle_id}/images/{image_id}/processing-result
```

画像を処理する操作は custom method になるが、それでもリソースである `vehicle-images` に紐づける。

## リソースの階層は深くしすぎない

Microsoft の資料では、リソース同士の関係を URI で表現できるが、階層を深くしすぎると保守しにくくなるとされている。

たとえば、以下のような深すぎる URI は避ける。

```text
/customers/1/orders/99/products/123/options/456
```

今回の PJ でも、以下のように深くしすぎない方がよい。

```text
/vehicles/{vehicle_id}/images/{image_id}
/vehicle-images/{image_id}/processing-result
```

必要に応じて、関連リソースへのリンクや ID をレスポンスに含める。

## DB 構造をそのまま API にしない

Microsoft の資料では、API が内部 DB 構造をそのまま反映することを避けるべきとしている。

理由は、クライアントが内部実装に依存してしまうからである。

今回の PJ では、たとえば DB に以下のテーブルがあったとしても、それをそのまま API にしない。

```text
classification_results
detection_results
segmentation_results
inpainting_results
```

外部 API としては、以下のように業務上の結果にまとめる方が自然である。

```text
GET /vehicle-images/{image_id}/processing-result
```

内部では分類、検知、セグメンテーション、インペイントの結果を持っていても、API 利用者には「画像処理結果」として見せる。

## HTTP メソッドを正しく使う

Microsoft の資料では、HTTP メソッドを意味に合わせて使うことが重要とされている。

| HTTP メソッド | 使いどころ |
| --- | --- |
| GET | リソースを取得する |
| POST | 新しいリソースを作る、または処理を実行する |
| PUT | リソース全体を置き換える |
| PATCH | リソースの一部を更新する |
| DELETE | リソースを削除する |

今回の PJ では、以下のように使い分ける。

```text
POST /vehicles/{vehicle_id}/images
GET /vehicles/{vehicle_id}/images/{image_id}
POST /vehicles/{vehicle_id}/images/{image_id}:process
PATCH /vehicles/{vehicle_id}
DELETE /vehicles/{vehicle_id}/images/{image_id}
```

AI 処理の実行は、単純な取得ではないため GET ではなく POST を使うのが自然である。

## PATCH は部分更新に使う

PATCH は、既存リソースの一部だけを更新するときに使う。

今回の PJ では、たとえば以下が該当する。

```text
PATCH /vehicles/{vehicle_id}
PATCH /analysis-results/{result_id}
```

使いどころの例:

- 車両情報の一部を修正する
- AI 解析結果に対して人間が確定ラベルを付ける
- 広告文の一部を修正する

全体を置き換える必要がない場合は PATCH が使いやすい。

## Stateless にする

Microsoft の資料では、REST API は stateless であるべきとしている。

つまり、各リクエストは独立して処理できる必要がある。

今回の PJ では、以下のような設計がよい。

```text
POST /vehicles/{vehicle_id}/images/{image_id}:process
```

このリクエストだけで、処理対象の画像が特定できる。

逆に、以下のような設計は避ける。

```text
POST /set-current-image
POST /process-current-image
```

これはサーバー側が「今どの画像を処理中か」という会話状態を持つ前提になり、扱いにくい。

## 処理が重い場合は非同期を検討する

画像処理や書類読取は、同期的にすぐ返せない可能性がある。

その場合は、処理ジョブをリソースとして扱う設計がよい。

例:

```text
POST /vehicle-images/{image_id}:process
```

レスポンス:

```json
{
  "job_id": "job_123",
  "status": "queued"
}
```

結果取得:

```text
GET /processing-jobs/{job_id}
GET /vehicle-images/{image_id}/processing-result
```

今回の PJ では、車両画像処理、出品票読取、車検証読取は非同期ジョブ化を検討する余地がある。

## バージョニングを考える

Microsoft の資料では、API 変更が既存クライアントを壊す可能性があるため、バージョニングを検討するべきとしている。

今回の PJ でも、外部提供を想定するならバージョニングは必要になる。

例:

```text
/v1/vehicle-images/{image_id}:process
/v1/auction-sheets/{sheet_id}:extract
```

ただし、初期 PoC や内部利用では、過度に複雑にしすぎなくてよい。

## 今回の PJ への当てはめ

今回の PJ では、API を以下のように考えるのが自然である。

### 車両画像処理

```text
POST /vehicles/{vehicle_id}/images
POST /vehicles/{vehicle_id}/images/{image_id}:process
GET /vehicles/{vehicle_id}/images/{image_id}/processing-result
```

内部では以下を呼ぶ。

```text
分類モデル
検知モデル
セグメンテーションモデル
インペイント処理
```

ただし、外部 API はモデル単位にしない。

### 出品票読取

```text
POST /auction-sheets
POST /auction-sheets/{sheet_id}:extract
GET /auction-sheets/{sheet_id}/extraction-result
```

内部では以下を呼ぶ。

```text
画像補正
OCR
VLM
テンプレート判定
JSON 変換
```

### 広告文生成

```text
POST /vehicles/{vehicle_id}:generate-ad-copy
```

生成結果を保存する場合:

```text
POST /vehicles/{vehicle_id}/ad-copies
GET /vehicles/{vehicle_id}/ad-copies/{ad_copy_id}
```

## まとめ

Microsoft の API 設計資料から今回の PJ に使える要点は以下である。

- API は内部実装ではなく、業務リソース中心に設計する
- URI は動詞ではなく名詞を中心にする
- HTTP メソッドで操作を表す
- DB やモデル構成をそのまま API に出さない
- 重い AI 処理は非同期ジョブ化を検討する
- 外部提供を考えるならバージョニングを用意する

今回の PJ では、モデル Endpoint は内部部品として扱い、外部 API は「車両画像を処理する」「出品票を読み取る」「車検証を読み取る」「広告文を生成する」といった業務目的単位で設計するのが自然である。
