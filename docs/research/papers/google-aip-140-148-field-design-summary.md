# Google AIP-140 / AIP-148 Field design 要約

参照:

- https://google.aip.dev/140
- https://google.aip.dev/148

## 概要

Google AIP-140 は、API のフィールド名をどう付けるかを説明している。

Google AIP-148 は、API リソースでよく使う標準フィールドを説明している。

AIP-121〜124 がリソースや関係の設計だとすると、AIP-140 / 148 は「各リソースがどんな情報を持つか」を整理する話である。

今回の PJ では、画像、解析結果、教師データ、モデルバージョン、処理ジョブなどのレスポンス項目を設計するときに使える。

## まず押さえること

フィールド名は、利用者が見て意味がわかる名前にする。

内部実装やモデル名に引っ張られた名前ではなく、業務上の意味がわかる名前にする。

たとえば、以下のように考える。

| 避けたい名前 | 理由 | よい名前の例 |
| --- | --- | --- |
| `yolo_result` | 内部モデル名に依存している | `detected_objects` |
| `resnet_class` | 内部モデル名に依存している | `image_type` |
| `lama_url` | 内部ツール名に依存している | `processed_image_url` |
| `vlm_reason` | 手段に依存している | `annotation_reason` |

API 利用者が知りたいのは、どのモデルを使ったかではなく、どのような結果が得られたかである。

## AIP-140: フィールド名の考え方

フィールド名は、簡潔で、直感的で、一貫している必要がある。

今回の PJ では、以下のような考え方が使える。

| フィールド | 意味 |
| --- | --- |
| `image_type` | 画像種別 |
| `status` | 処理状態 |
| `error_reason` | エラー理由 |
| `processed_image_url` | 処理済み画像のURL |
| `detected_objects` | 検知された対象 |
| `mask_url` | mask画像のURL |
| `extracted_fields` | 書類から抽出した項目 |
| `annotation_label` | アノテーション結果のラベル |
| `annotation_reason` | アノテーション理由 |

## 内部モデル名をフィールドに出さない

フィールド名には、なるべくモデル名やツール名を入れない。

たとえば以下は避ける。

```json
{
  "yolo_label": "banner",
  "sam_mask": "https://...",
  "lama_image": "https://..."
}
```

理由は、将来モデルを変えたときに API の項目名まで変える必要が出るからである。

以下のように、意味で表す方がよい。

```json
{
  "detected_objects": [
    {
      "type": "banner",
      "bbox": [10, 20, 300, 80]
    }
  ],
  "mask_url": "https://...",
  "processed_image_url": "https://..."
}
```

## AIP-148: 標準フィールド

AIP-148 では、多くのリソースで共通して使うフィールドが整理されている。

今回の PJ で使いやすいものは以下である。

| フィールド | 意味 | 今回の PJ での使いどころ |
| --- | --- | --- |
| `name` | リソース名 | 画像、解析結果、教師データなどの識別子 |
| `parent` | 親リソース | 車両配下に画像を作るとき |
| `display_name` | 表示名 | 管理画面で表示する名前 |
| `create_time` | 作成日時 | 画像、ジョブ、結果の作成日時 |
| `update_time` | 更新日時 | 処理状態や結果の更新日時 |
| `delete_time` | 削除日時 | 論理削除を使う場合 |
| `expire_time` | 有効期限 | 一時画像や一時ジョブ |

## 今回の PJ への当てはめ

### 車両画像

```json
{
  "name": "vehicles/123/images/img_001",
  "image_url": "https://...",
  "image_type": "vehicle_photo",
  "create_time": "2026-07-02T00:00:00Z",
  "update_time": "2026-07-02T00:00:00Z"
}
```

### 画像処理結果

```json
{
  "name": "vehicleImages/img_001/processingResults/result_001",
  "status": "completed",
  "processed_image_url": "https://...",
  "detected_objects": [
    {
      "type": "license_plate",
      "bbox": [100, 200, 220, 250]
    }
  ],
  "error_reason": null,
  "create_time": "2026-07-02T00:00:00Z"
}
```

### 書類読取結果

```json
{
  "name": "auctionSheets/sheet_001/extractionResults/result_001",
  "status": "completed",
  "extracted_fields": {
    "model_code": "ABC123",
    "mileage": 50000,
    "grade": "R"
  },
  "error_reason": null
}
```

### 教師データ項目

```json
{
  "name": "trainingDatasets/dataset_001/items/item_001",
  "source_image": "vehicles/123/images/img_001",
  "annotation_label": "exterior",
  "annotation_reason": "車両外観が中心に写っているため",
  "review_status": "approved",
  "create_time": "2026-07-02T00:00:00Z"
}
```

## API 設計時の判断基準

フィールドを決めるときは、以下の順番で考える。

1. API 利用者がその情報を必要とするか
2. 後続処理で参照する必要があるか
3. 画面表示だけの情報か、業務ロジックに必要な情報か
4. 内部モデル名に依存していないか
5. 同じ意味のフィールド名を他リソースでも統一できるか

## 今回の PJ での使いどころ

AIP-140 / 148 は、以下を決めるときに使う。

- 各 API のレスポンス項目
- 解析結果の JSON 構造
- 教師データの保存形式
- 学習ジョブやモデルバージョンの管理項目
- エラー理由や処理状態の持ち方

特に、モデル名をそのまま API の項目名に出さないことが重要である。

モデルは将来変わる可能性があるため、API のフィールドは「手段」ではなく「意味」で設計する。

