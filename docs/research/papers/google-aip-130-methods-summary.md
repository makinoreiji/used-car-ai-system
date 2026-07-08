# Google AIP-130 Methods 要約

参照: https://google.aip.dev/130

## 概要

Google AIP-130 は、API の「メソッド」をどう設計するかを説明している。

AIP-121 が「API では何をリソースとして扱うか」を整理する話だとすると、AIP-130 は「そのリソースに対して、どのような操作を提供するか」を整理する話である。

今回の PJ では、以下の判断に使える。

- 標準的な登録・取得・更新・削除は、標準メソッドとして設計する
- 画像解析、出品票読取、広告文生成のような処理実行系は、custom method として設計する
- モデル Endpoint をそのまま API にするのではなく、リソースに紐づいた操作として API を切る

## まず押さえること

API は、1つ以上のメソッドで構成される。

メソッドとは、API 利用者のためにサービスが実行する具体的な操作である。

たとえば、車両画像というリソースがある場合、以下のような操作がメソッドになる。

```text
車両画像を登録する
車両画像を取得する
車両画像を処理する
処理結果を取得する
```

重要なのは、メソッドは単独で考えるのではなく、リソースやコレクションに紐づけて考えるという点である。

## AIP-121 との関係

AIP-121 の整理は以下だった。

```text
何を扱うか
↓
どう紐づくか
↓
どんな情報を持つか
↓
何ができるか
```

AIP-130 は、この最後の「何ができるか」を整理するためのルールである。

つまり、以下のようにつながる。

```text
リソース: vehicle_image
↓
メソッド:
- create
- get
- process
- get processing result
```

## メソッドの種類

AIP-130 では、メソッドを大きく以下の順番で考えるべきとしている。

1. Standard methods
2. Standard batch / aggregate methods
3. Custom methods
4. Streaming methods

今回の PJ で重要なのは、Standard methods と Custom methods である。

## Standard methods

Standard methods は、一般的なリソース操作である。

代表的には以下である。

| メソッド | 意味 | HTTP のイメージ |
| --- | --- | --- |
| Create | 作成する | POST |
| Get | 1件取得する | GET |
| List | 一覧取得する | GET |
| Update | 更新する | PATCH / PUT |
| Delete | 削除する | DELETE |

たとえば、車両画像を登録・取得するだけなら、標準メソッドで表現できる。

```text
POST /vehicles/{vehicle_id}/images
GET /vehicles/{vehicle_id}/images/{image_id}
GET /vehicles/{vehicle_id}/images
DELETE /vehicles/{vehicle_id}/images/{image_id}
```

これらは、リソースそのものを作成・取得・一覧取得・削除しているだけなので、標準メソッドとして扱いやすい。

## Standard collection methods

Standard collection methods は、リソースの集合に対する操作である。

たとえば、ある車両に紐づく画像一覧は collection である。

```text
GET /vehicles/{vehicle_id}/images
POST /vehicles/{vehicle_id}/images
```

この場合、`images` は車両画像の collection である。

## Standard resource methods

Standard resource methods は、特定の1件のリソースに対する操作である。

```text
GET /vehicles/{vehicle_id}/images/{image_id}
PATCH /vehicles/{vehicle_id}/images/{image_id}
DELETE /vehicles/{vehicle_id}/images/{image_id}
```

この場合、`image_id` で特定された1件の車両画像を操作している。

## Batch / aggregate methods

Batch methods は、複数のリソースをまとめて操作するためのメソッドである。

たとえば、複数画像をまとめて処理したい場合に使う可能性がある。

```text
POST /vehicle-images:batchProcess
```

ただし、今回の PJ では最初から batch を前提にしなくてもよい。

まずは1画像、1書類、1車両単位の API を整理し、必要になったら batch 処理を追加する方が自然である。

## Custom methods

Custom methods は、標準メソッドで表現しにくい操作である。

AIP-130 では、標準メソッドで表現できない場合に custom method を使うとしている。

今回の PJ では、AI を使った処理実行系が custom method に該当しやすい。

たとえば以下である。

```text
POST /vehicle-images/{image_id}:process
POST /auction-sheets/{sheet_id}:extract
POST /inspection-certificates/{certificate_id}:extract
POST /vehicles/{vehicle_id}:generateAdCopy
```

これらは、単純な作成・取得・更新・削除ではない。

既存のリソースに対して、解析、抽出、生成、加工のような処理を実行している。

## Custom fetch methods

Custom fetch methods は、標準的な Get / List では表現しにくい取得処理である。

今回の PJ では、たとえば以下が候補になる。

```text
GET /vehicles/{vehicle_id}:summarize
GET /vehicle-images/{image_id}:analysisSummary
```

ただし、結果を何度も参照するなら、サマリーや解析結果を `analysis_result` のようなリソースとして保存し、通常の Get で取得する方が扱いやすい。

## Custom mutation methods

Custom mutation methods は、標準的な Create / Update / Delete では表現しにくい変更処理である。

今回の PJ では、画像処理や文章生成はこちらに近い。

```text
POST /vehicle-images/{image_id}:process
POST /vehicles/{vehicle_id}:generateAdCopy
```

これらは、リソースに対して何らかの処理を実行し、新しい結果や状態を作る。

## Stateless methods

Stateless methods は、API 内の永続データに影響を与えない処理である。

たとえば、翻訳のように入力を渡すと結果だけ返り、サーバー側に状態を残さない処理が該当する。

今回の PJ では、広告文生成を完全に一時的な処理として扱うなら stateless method として考えることもできる。

```text
POST /ad-copy:generate
```

ただし、生成結果を後から参照したい、採用・不採用を管理したい、履歴を残したい場合は、生成結果をリソースとして保存した方がよい。

その場合は、以下のような設計になる。

```text
POST /vehicles/{vehicle_id}/ad-copies
GET /vehicles/{vehicle_id}/ad-copies/{ad_copy_id}
```

## Streaming methods

Streaming methods は、クライアント・サーバー間で継続的にデータをやり取りする処理である。

今回の PJ では、最初から考える優先度は低い。

画像処理、書類読取、広告文生成は、通常のリクエスト / レスポンスまたは非同期ジョブで表現できる可能性が高い。

## メソッド選択の優先順位

AIP-130 では、メソッドを選ぶときに以下の順番で考えるとしている。

1. Standard methods
2. Standard batch / aggregate methods
3. Custom methods
4. Streaming methods

今回の PJ に置き換えると、以下のようになる。

```text
まず標準メソッドで表せるか考える
↓
複数件まとめて処理する必要があるなら batch を考える
↓
AI 解析や生成のように標準メソッドで表しにくいなら custom method を使う
↓
リアルタイムに連続データを流す必要がある場合だけ streaming を考える
```

## 今回の PJ への当てはめ

今回の PJ では、API を以下のように考えるのが自然である。

### 車両画像

車両画像そのものの登録や取得は standard method でよい。

```text
POST /vehicles/{vehicle_id}/images
GET /vehicles/{vehicle_id}/images/{image_id}
GET /vehicles/{vehicle_id}/images
```

車両画像をAIで加工する処理は custom method にする。

```text
POST /vehicles/{vehicle_id}/images/{image_id}:process
```

### 出品票

出品票画像の登録や取得は standard method でよい。

```text
POST /auction-sheets
GET /auction-sheets/{sheet_id}
```

出品票から構造化データを抽出する処理は custom method にする。

```text
POST /auction-sheets/{sheet_id}:extract
```

### 車検証

車検証画像の登録や取得は standard method でよい。

```text
POST /inspection-certificates
GET /inspection-certificates/{certificate_id}
```

車検証から車両情報を抽出する処理は custom method にする。

```text
POST /inspection-certificates/{certificate_id}:extract
```

### 広告文生成

広告文を履歴管理するなら、広告文をリソースとして扱う。

```text
POST /vehicles/{vehicle_id}/ad-copies
GET /vehicles/{vehicle_id}/ad-copies/{ad_copy_id}
```

一時的に生成するだけなら custom method として扱う。

```text
POST /vehicles/{vehicle_id}:generateAdCopy
```

どちらにするかは、生成した広告文を後から参照・修正・採用管理したいかで決める。

## モデル Endpoint との関係

AIP-130 の考え方でも、モデル Endpoint は外部 API の単位にはなりにくい。

たとえば、以下は内部処理である。

```text
分類モデル Endpoint
検知モデル Endpoint
セグメンテーションモデル Endpoint
インペイント処理
文章生成モデル Endpoint
```

外部 API は、これらのモデルを直接見せるのではなく、リソースに対する操作として設計する。

```text
POST /vehicles/{vehicle_id}/images/{image_id}:process
```

この1つのメソッドの内部で、分類、検知、セグメンテーション、インペイントを必要に応じて呼び出す。

## API 設計時の判断基準

今回の PJ でメソッドを設計するときは、以下の順で考える。

1. その操作は、リソースの作成・取得・一覧・更新・削除か
2. そうであれば standard method にする
3. 複数リソースをまとめて扱う必要があるか
4. そうであれば batch method を検討する
5. AI 解析、抽出、生成、加工のような処理実行か
6. そうであれば custom method にする
7. 処理結果を保存する必要があるか
8. 保存するなら結果をリソース化する

## 具体例

### 車両画像処理

```text
POST /vehicles/{vehicle_id}/images
POST /vehicles/{vehicle_id}/images/{image_id}:process
GET /vehicles/{vehicle_id}/images/{image_id}/processing-result
```

この設計では、画像登録は standard method、画像処理は custom method、処理結果取得は standard method に近い。

### 出品票読取

```text
POST /auction-sheets
POST /auction-sheets/{sheet_id}:extract
GET /auction-sheets/{sheet_id}/extraction-result
```

出品票画像の登録と結果取得は standard method に近く、読取処理は custom method である。

### 広告文生成

```text
POST /vehicles/{vehicle_id}:generateAdCopy
```

生成結果を保存しないなら、custom method として扱いやすい。

生成結果を履歴管理するなら、以下の方がよい。

```text
POST /vehicles/{vehicle_id}/ad-copies
GET /vehicles/{vehicle_id}/ad-copies/{ad_copy_id}
```

## まとめ

AIP-130 の要点は、リソースに対してどのような操作を提供するかを、標準メソッドから順に考えることである。

今回の PJ では、画像や書類の登録・取得は standard method、AI による解析・抽出・加工・生成は custom method として整理するのが自然である。

この考え方を使うと、モデル Endpoint や内部処理に引っ張られず、利用者にとってわかりやすい API 設計にできる。
