# Google AIP-136 Custom methods 要約

参照: https://google.aip.dev/136

## 概要

Google AIP-136 は、標準メソッドでは表現しにくい操作を `custom method` としてどう設計するかを説明している。

AIP-130 が「メソッド全体の分類」を整理する話だとすると、AIP-136 はその中の `custom method` を深掘りする話である。

今回の PJ では、以下の判断に使える。

- 画像解析、画像加工、車検証読取、出品票読取、キャプション生成、広告文生成などをどうAPI化するか
- 細かい内部処理を全部APIにするのではなく、利用者の目的に合う操作としてまとめるか
- 標準操作で表現できるものと、custom method にすべきものを分けるか

## まず押さえること

Custom method は、標準メソッドだけでは表現しにくい操作をAPIとして提供するための方法である。

標準メソッドは以下のような操作である。

```text
作成する
取得する
一覧取得する
更新する
削除する
```

一方で、今回の PJ には以下のような操作がある。

```text
画像を解析する
画像を加工する
車検証を読み取る
出品票を読み取る
キャプションを生成する
広告文を生成する
出品データを外部出力する
```

これらは単純な作成・取得・更新・削除ではない。

既存のリソースに対して、業務上意味のある処理を実行している。

このような操作を custom method として扱う。

## AIP-130 との関係

AIP-130 では、メソッドを以下の順で考える。

1. Standard methods
2. Standard batch / aggregate methods
3. Custom methods
4. Streaming methods

AIP-136 は、このうち `Custom methods` の詳細ルールである。

つまり、まず標準メソッドで表現できるかを確認する。

標準メソッドで自然に表現できない場合に、custom method を使う。

## Custom method を使うべき場面

Custom method は、標準操作で無理に表現すると意味が歪む場合に使う。

たとえば、画像を解析する処理を標準の `Update` として扱うのは不自然である。

```text
PATCH /images/{image_id}
```

これだと、画像の属性を更新しているように見える。

実際にやりたいことは、画像に対して解析処理を実行することである。

その場合は、以下のように custom method として表現する方が自然である。

```text
POST /images/{image_id}:analyze
```

## Custom method を使いすぎない

AIP-136 では、custom method は標準メソッドで表現できない場合に使うものとしている。

つまり、何でも custom method にするわけではない。

たとえば、車両データを取得するだけなら custom method にしない。

```text
GET /vehicle-data/{vehicle_data_id}
```

これで十分である。

以下のような設計は避ける。

```text
POST /vehicle-data/{vehicle_data_id}:getVehicleData
```

単なる取得を custom method にすると、APIが無駄に増え、利用者にとってわかりづらくなる。

## Resource-based custom method

Resource-based custom method は、特定のリソースに対して操作を実行する custom method である。

今回の PJ では、以下が該当しやすい。

```text
POST /images/{image_id}:analyze
POST /images/{image_id}:process
POST /image-captions/{caption_id}:adopt
POST /ad-copies/{ad_copy_id}:adopt
POST /output-jobs/{output_job_id}:run
POST /output-jobs/{output_job_id}:rerun
```

これらは、特定の1件のリソースに対して処理を実行している。

たとえば `画像を解析する` は、対象となる取込画像に対する操作である。

```text
取込画像
  └─ analyze
```

## Collection-based custom method

Collection-based custom method は、リソースの集合に対して操作を実行する custom method である。

今回の PJ では、複数画像をまとめて処理する場合に候補になる。

```text
POST /images:batchAnalyze
POST /images:batchProcess
POST /vehicle-data/{vehicle_data_id}/images:sort
```

ただし、最初から batch 前提にしなくてもよい。

まずは1画像・1書類・1車両データ単位で整理し、必要になったら collection-based custom method を追加する方が自然である。

## Stateless method

Stateless method は、API内の永続データに影響を与えない処理である。

たとえば、入力を渡して結果だけ返す処理が該当する。

今回の PJ では、広告文生成やキャプション生成を一時的な結果として返すだけなら stateless method にできる。

```text
POST /ad-copy:generate
POST /captions:generate
```

ただし、今回の設計では、生成履歴、採用状態、人間修正結果を管理したい。

そのため、キャプションや広告文は独立リソースとして扱い、そのリソースに対する custom method として生成・再生成・採用を設計する方が自然である。

```text
POST /image-captions:generate
POST /image-captions/{caption_id}:adopt
POST /ad-copies:generate
POST /ad-copies/{ad_copy_id}:adopt
```

## HTTP method の考え方

AIP-136 では、custom method の HTTP method は `GET` または `POST` を使う。

大まかには以下で考える。

| HTTP method | 使う場面 |
| --- | --- |
| GET | データや状態を取得するだけ |
| POST | データを変更する、処理を実行する、副作用がある |

今回の PJ の custom method は、ほとんどが `POST` になる。

理由は、解析結果、読取結果、加工画像、キャプション、広告文、出力履歴などを作るためである。

## URI の考え方

Custom method は、URIの末尾に `:verb` を付ける。

例:

```text
POST /images/{image_id}:analyze
POST /images/{image_id}:process
POST /output-jobs/{output_job_id}:run
```

標準操作とは分けて表現する。

```text
GET /images/{image_id}
POST /images/{image_id}:analyze
```

この形にすると、画像そのものを取得する操作と、画像に対して解析を実行する操作が明確に分かれる。

## 操作名の考え方

Custom method の名前は、利用者がやりたいことを表す動詞にする。

今回の PJ では、モデル名や内部処理名を操作名に出さない。

| 避ける名前 | 理由 | 使う名前 |
| --- | --- | --- |
| `:runYOLO` | モデル名に依存している | `:detectObjects` または `:analyze` |
| `:runLama` | ツール名に依存している | `:process` |
| `:callVLM` | 実装手段に依存している | `:extract` |
| `:runResNet` | モデル名に依存している | `:classify` |

API利用者が知りたいのは、どのモデルを使うかではなく、何ができるかである。

## メソッドを細かくしすぎない

AIP-136 では、細かすぎる custom method が増えることを避ける考え方が示されている。

今回の PJ でも、内部処理をそのまま API にしない。

たとえば、車両画像加工の内部には以下がある。

```text
画像種別判定
検知
セグメンテーション
インペイント
ナンバー処理
```

これらをすべて外部APIとして切ると、利用者は内部処理順序を理解して呼び分ける必要が出る。

そのため、外から見せる操作は以下のようにまとめる。

```text
POST /images/{image_id}:process
```

内部では必要に応じて、分類、検知、セグメンテーション、インペイントを呼び分ける。

## 今回の PJ への当てはめ

今回の PJ では、custom method は以下のように整理できる。

| 操作 | 対象リソース | custom method の例 |
| --- | --- | --- |
| 画像種別を判定する | 取込画像 | `POST /images/{image_id}:classify` |
| 画像を解析する | 取込画像 | `POST /images/{image_id}:analyze` |
| 画像を加工する | 取込画像 | `POST /images/{image_id}:process` |
| 車検証を読み取る | 取込画像 | `POST /images/{image_id}:extractInspectionCertificate` |
| 出品票を読み取る | 取込画像 | `POST /images/{image_id}:extractAuctionSheet` |
| キャプションを生成する | 画像キャプション | `POST /image-captions:generate` |
| キャプションを採用する | 画像キャプション | `POST /image-captions/{caption_id}:adopt` |
| 広告文を生成する | 広告文 | `POST /ad-copies:generate` |
| 広告文を採用する | 広告文 | `POST /ad-copies/{ad_copy_id}:adopt` |
| 出力を実行する | 出力ジョブ | `POST /output-jobs/{output_job_id}:run` |
| 出力を再実行する | 出力ジョブ | `POST /output-jobs/{output_job_id}:rerun` |
| 接続確認する | 連携設定 | `POST /integration-settings/{setting_id}:test` |

## 統合判断に使う観点

今回の API 候補を統合する際は、以下で判断する。

### 利用者の目的が同じならまとめる

たとえば、画像加工の内部処理が複数あっても、利用者の目的が「出品に使える画像にしたい」であれば、1つの custom method にまとめる。

```text
POST /images/{image_id}:process
```

### 結果として管理したいリソースが違うなら分ける

画像解析結果、車検証読取結果、出品票読取結果、画像キャプション、広告文は、それぞれ結果として管理したい内容が違う。

そのため、custom method も分ける。

### 同じ対象でも操作の意味が違えば分ける

同じ取込画像に対しても、以下は意味が違う。

```text
画像種別を判定する
画像を解析する
画像を加工する
車検証を読み取る
出品票を読み取る
```

ただし、外部に見せる API としては、これらを `画像自動処理` のようにまとめる余地がある。

### 内部処理順序を利用者に背負わせない

利用者が知るべきなのは、処理結果である。

分類、検知、セグメンテーション、インペイントの順番は内部実装である。

外部APIでは、業務目的単位にまとめる。

## 現時点の方針

現時点では、以下の方針で進める。

- 標準的な作成・取得・更新・削除は standard method として扱う
- AI解析、読取、生成、加工、出力は custom method として扱う
- custom method はモデル名ではなく業務目的で命名する
- 内部処理を細かくAPI化せず、利用者の目的単位でまとめる
- ただし、結果として管理するリソースが違うものは分ける

