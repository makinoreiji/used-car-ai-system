# Google AIP-122 Resource names 要約

参照: https://google.aip.dev/122

## 概要

Google AIP-122 は、API で扱うリソースにどのような名前を付けるかを説明している。

AIP-121 が「API はリソース中心で設計する」という考え方だったのに対して、AIP-122 は「そのリソースを API 上でどう一意に表すか」を整理する話である。

今回の PJ では、車両、画像、解析結果、教師データ、モデル実行結果などを API で扱うときに、パスや ID の付け方を決めるために使える。

## まず押さえること

リソースには、API 内で一意に参照できる名前を持たせる。

たとえば、車両画像を扱うなら以下のような名前になる。

```text
vehicles/{vehicle}/images/{image}
```

これは単なる URL ではなく、API の中でその画像を一意に指すための名前である。

## Resource name とは何か

Resource name は、API 利用者がリソースを参照するための正式な名前である。

たとえば以下のように考える。

| 対象 | resource name の例 |
| --- | --- |
| 車両 | `vehicles/{vehicle}` |
| 車両画像 | `vehicles/{vehicle}/images/{image}` |
| 画像解析結果 | `vehicleImages/{vehicle_image}/analysisResults/{analysis_result}` |
| 出品票 | `auctionSheets/{auction_sheet}` |
| 車検証 | `inspectionCertificates/{inspection_certificate}` |
| 教師データセット | `trainingDatasets/{training_dataset}` |
| モデルバージョン | `modelVersions/{model_version}` |

重要なのは、内部 DB の ID をそのまま見せるのではなく、API 利用者が扱いやすい名前として設計することである。

## コレクションと ID を交互に並べる

AIP-122 では、resource name は基本的に以下のように並べる。

```text
コレクション / ID / コレクション / ID
```

例:

```text
vehicles/123/images/abc
```

この場合、意味は以下である。

| 部分 | 意味 |
| --- | --- |
| `vehicles` | 車両の集合 |
| `123` | 車両 ID |
| `images` | その車両に紐づく画像の集合 |
| `abc` | 画像 ID |

この形にすると、どのリソースがどの親に属しているかがわかりやすい。

## name フィールド

リソースには `name` フィールドを持たせる。

たとえば、車両画像リソースなら以下のようなイメージである。

```json
{
  "name": "vehicles/123/images/abc",
  "image_url": "https://...",
  "image_type": "vehicle_photo",
  "created_at": "2026-07-02T00:00:00Z"
}
```

`name` は表示名ではなく、リソースを一意に参照するための識別子である。

表示用の名前が必要なら、`display_name` のような別フィールドを使う。

## parent フィールド

一覧取得や作成では、親リソースを `parent` として渡すことがある。

たとえば、ある車両に画像を追加する場合は、親は車両である。

```json
{
  "parent": "vehicles/123",
  "image": {
    "image_url": "https://..."
  }
}
```

この場合、画像は `vehicles/123` の配下に作成される。

## 他リソースを参照するフィールド

あるリソースから別のリソースを参照する場合は、ID だけではなく resource name を持つ。

たとえば、解析結果が元画像を参照する場合は以下のようにする。

```json
{
  "name": "analysisResults/001",
  "vehicle_image": "vehicles/123/images/abc",
  "status": "completed"
}
```

`image_id: "abc"` だけにすると、どの車両の画像か、どの API の画像かが曖昧になる。

resource name で持つと、参照先が明確になる。

## 今回の PJ への当てはめ

今回の PJ では、以下のような考え方が使える。

### 車両画像

```text
vehicles/{vehicle}/images/{image}
```

車両に紐づく画像として扱う場合は、この形が自然である。

### 画像解析ジョブ

```text
vehicleImages/{vehicle_image}/processingJobs/{processing_job}
```

画像処理が非同期になる場合、処理ジョブをリソースとして持つと状態管理しやすい。

### 解析結果

```text
vehicleImages/{vehicle_image}/analysisResults/{analysis_result}
```

画像に対する解析結果を後から参照したい場合、解析結果をリソースとして扱う。

### 教師データ

```text
trainingDatasets/{training_dataset}
trainingDatasets/{training_dataset}/items/{item}
```

教師データセットと、その中のデータ項目を分けて扱う。

## API 設計時の判断基準

今回の PJ で resource name を考えるときは、以下の順番で整理する。

1. その対象は API 利用者が後から参照したいものか
2. その対象はどの親に属するのか
3. その対象を一意に表す ID は何か
4. 他のリソースから参照される可能性があるか
5. `name` として保存すべきか、ただの属性として持てばよいか

## 具体例

### 画像処理結果を取得する場合

```text
GET /vehicle-images/{vehicle_image}/processing-results/{processing_result}
```

レスポンス例:

```json
{
  "name": "vehicleImages/img_001/processingResults/result_001",
  "vehicle_image": "vehicleImages/img_001",
  "status": "completed",
  "processed_image_url": "https://...",
  "error_reason": null
}
```

## 今回の PJ での使いどころ

AIP-122 は、API のパス設計とデータの参照関係を整理するときに使う。

特に、以下を決めるときに重要である。

- 画像を車両配下に置くのか、独立した画像リソースにするのか
- 解析結果を画像配下に置くのか、独立した結果リソースにするのか
- 処理ジョブをリソースとして持つのか
- 教師データセットと教師データ項目をどう表現するのか

