# Google AIP-123 Resource types 要約

参照: https://google.aip.dev/123

## 概要

Google AIP-123 は、API で扱うリソースの「型」をどう定義するかを説明している。

AIP-122 が resource name の付け方を扱うのに対し、AIP-123 は「そのリソースは何者なのか」「どのようなパターンの名前を持つのか」を定義する話である。

今回の PJ では、車両画像、出品票、車検証、解析結果、教師データなどを API 上のリソースとして整理するときに使える。

## まず押さえること

リソース型は、API 内で扱う対象の種類である。

たとえば以下である。

| リソース型 | 説明 |
| --- | --- |
| Vehicle | 車両 |
| VehicleImage | 車両画像 |
| AuctionSheet | オークション出品票 |
| InspectionCertificate | 車検証 |
| AnalysisResult | AI解析結果 |
| TrainingDataset | 教師データセット |
| ModelVersion | モデルバージョン |

API 設計では、まずこの「何をリソース型として扱うか」を決める必要がある。

## リソース型と resource name の関係

リソース型には、resource name のパターンが紐づく。

たとえば `VehicleImage` というリソース型を作るなら、以下のようなパターンを持つ。

```text
vehicles/{vehicle}/images/{image}
```

これにより、`VehicleImage` は「ある車両に紐づく画像である」と表現できる。

## リソース型を決める理由

リソース型を決めると、API の整理がしやすくなる。

たとえば、単に「画像」とだけ考えると、以下が混ざる。

- 車両画像
- 車検証画像
- オークション出品票画像
- 展開図画像
- 広告画像

これらは同じ画像ファイルではあるが、やりたい処理が違う。

そのため、API 上では必要に応じて別リソース型として扱う。

## 今回の PJ への当てはめ

今回の PJ では、以下のようなリソース型が候補になる。

| リソース型 | resource name の例 | 説明 |
| --- | --- | --- |
| VehicleImage | `vehicles/{vehicle}/images/{image}` | 車両に紐づく画像 |
| DocumentImage | `documentImages/{document_image}` | 書類画像全般 |
| AuctionSheet | `auctionSheets/{auction_sheet}` | オークション出品票 |
| InspectionCertificate | `inspectionCertificates/{inspection_certificate}` | 車検証 |
| DamageDiagram | `damageDiagrams/{damage_diagram}` | 展開図 |
| ImageProcessingJob | `imageProcessingJobs/{job}` | 画像処理ジョブ |
| AnalysisResult | `analysisResults/{analysis_result}` | AI解析結果 |
| TrainingDataset | `trainingDatasets/{training_dataset}` | 教師データセット |

ただし、最初から細かく分けすぎる必要はない。

利用者が扱う単位、処理内容、保存したい結果を見ながら切る。

## リソース型を分ける判断基準

リソース型を分けるかどうかは、以下で判断する。

1. 利用者から見て別物として扱いたいか
2. 持つべき情報が大きく違うか
3. 実行できる操作が違うか
4. ライフサイクルが違うか
5. 権限や公開範囲が違うか

たとえば、車両画像と車検証画像はどちらも画像だが、やりたい処理が違う。

車両画像はバナー・ナンバー処理をしたい。車検証画像は車両情報を読み取りたい。

この場合、API 上では別のリソース型として扱った方が整理しやすい。

## リソース型を分けすぎない判断基準

一方で、細かく分けすぎると API が複雑になる。

たとえば、外装画像、内装画像、広告画像をすべて別リソース型にすると、利用者は最初に画像種別を理解する必要が出る。

今回の PJ では、外装・内装・広告はモデルが判定する分類結果であり、最初から API のリソース型として分ける必要はない可能性が高い。

```text
VehicleImage
  - image_type: exterior / interior / advertisement / unknown
```

このように、リソース型は `VehicleImage` のままにして、分類結果を属性として持つ方が自然である。

## 具体例

### 車両画像リソース

```json
{
  "name": "vehicles/123/images/img_001",
  "image_url": "https://...",
  "image_type": "exterior",
  "processing_status": "completed"
}
```

### 出品票リソース

```json
{
  "name": "auctionSheets/sheet_001",
  "image_url": "https://...",
  "extracted_json": {
    "model_code": "ABC123",
    "mileage": 50000
  }
}
```

## 今回の PJ での使いどころ

AIP-123 は、API の大枠を作るときに使う。

特に、以下を決めるときに重要である。

- 画像をどのリソース型として扱うか
- 車両画像と書類画像を分けるか
- 解析結果を独立したリソースにするか
- 教師データやモデルバージョンを API 上で扱うか
- 分類結果をリソース型にするか、属性にするか

