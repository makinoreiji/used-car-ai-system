# Document AI / VLM Comparison

## 目的

出品表や車検証などの書類画像を読み取り、構造化する手法候補として、`Azure Document Intelligence`、`Google Document AI`、`Amazon Bedrock VLM`、`VLM` のメリット・デメリットを比較する。

## 結論

書類から文字・表・レイアウト・項目を安定して抽出したい場合は、まず `Document AI系サービス` を比較する。

出品表のように独自レイアウトがあり、読み取った内容を自社 schema の JSON / YAML に変換したい場合は、`Document AI系サービス + VLM` の組み合わせも候補になる。

`VLM` 単体は柔軟だが、出力揺れや hallucination があるため、業務データ化する場合は schema validation や人手確認を前提にする。

日本語書類を扱う前提では、`Amazon Textract` は日本語非対応のため候補から外す。AWSで検討する場合は、Textract ではなく `Amazon Bedrock` 上の VLM を候補にする。

また、`Azure AI Content Understanding` も日本語の Document / Image 用途では現時点の候補から外す。Document / Image の言語制限が英語中心であり、日本語の出品表・車検証読み取りには不向きなため。

## 比較表

| 候補 | 得意なこと | メリット | デメリット | 今回PJでの位置づけ |
| --- | --- | --- | --- | --- |
| Azure Document Intelligence | OCR、レイアウト抽出、表、key-value、カスタム文書抽出 | 既存で Azure を使っていた可能性がある。Read / Layout / prebuilt / custom model が揃っている。固定フォーマットや帳票処理に向く。 | Azure 前提の構成になる。独自出品表への適合は検証が必要。意味解釈や柔軟な JSON 変換は VLM 併用が必要になりやすい。 | 既存利用があるなら最初に確認する候補。 |
| Google Document AI | OCR、レイアウト解析、form parser、custom extractor、processor管理 | Document AI 全体の機能が広く、Vertex AI と組み合わせた管理もしやすい。custom extractor や validation / correction まで考えやすい。 | Google Cloud 前提の構成になる。Azure 既存資産がある場合は移行コストが出る。 | Google Cloud を基盤候補にするなら有力。 |
| Amazon Bedrock VLM | 書類画像の意味理解、柔軟な項目抽出、JSON / YAML 化 | AWS 基盤に寄せる場合の VLM 候補。OCR専用ではなく、画像と指示文をもとに構造化できる。 | Document AI 専用サービスではないため、OCR精度・表構造・出力安定性は実データで検証が必要。 | AWSで進める場合の候補。Textract の代替として見る。 |
| VLM | 書類画像の意味理解、柔軟な項目抽出、JSON / YAML 化 | schema を指定して柔軟に構造化しやすい。出品表のような独自フォーマットでも試しやすい。OCR結果だけでは拾いにくい意味解釈に強い。 | 出力が揺れる。hallucination のリスクがある。大量処理時のコスト・レイテンシが課題になりやすい。監査性は Document AI 系より設計が必要。 | Document AI の後段で JSON 化する候補。単体利用はPoCで精度確認。 |

## 日本語対応

| 候補 | 日本語対応 | 注意点 |
| --- | --- | --- |
| Azure Document Intelligence | 対応あり | printed text / handwritten text ともに日本語が supported language に含まれる。 |
| Azure AI Content Understanding | 非推奨 | Document / Image の言語制限が英語中心。日本語の出品表・車検証では候補から外す。 |
| Google Document AI | 対応あり | processor によって対応言語が違うため、使う processor ごとに確認する。Document OCR や Expense Parser では Japanese が listed。 |
| Amazon Textract | 非対応 | 公式ドキュメント上、text detection は English / French / German / Italian / Portuguese / Spanish。日本語の出品表・車検証では候補から外す。縦書きも非対応。AWS の場合は Bedrock VLM を検討する。 |
| Amazon Bedrock VLM | model次第 | Bedrock 上で使う VLM の日本語・画像理解性能に依存する。日本語出品表でPoCが必要。 |
| VLM | 対応ありとして検証対象 | 日本語プロンプト・日本語出力は使えるが、OCR精度や帳票の項目抽出精度は model と画像品質に依存するため、実データで評価する。 |
 
この観点だけで見ると、日本語の出品表・車検証を扱う場合、`Amazon Textract` と `Azure AI Content Understanding` は候補から外す。

## 使い分け

```text
日本語の文字・表・レイアウトを安定して取りたい
  -> Azure Document Intelligence / Google Document AI

出品表の内容を自社 schema に変換したい
  -> Document AI系サービス + VLM

既存で Azure を使っている
  -> Azure Document Intelligence を優先確認
  -> Azure AI Content Understanding は日本語 Document / Image 用途では除外

Google Cloud / Vertex AI を基盤にしたい
  -> Google Document AI を比較候補にする

AWS 基盤に寄せたい
  -> Amazon Textract ではなく Amazon Bedrock VLM を検討する

書類の意味理解や柔軟な構造化を重視したい
  -> VLM を比較候補にする
```

## 今回PJでの仮説

出品表読み取りは、まず `Document AI系サービス` で文字・表・レイアウトを取り、後段で `VLM` またはルール処理により自社 JSON / YAML に変換する構成が自然である。

ただし、Azure Document Intelligence を過去に使っていた話があるため、最初の確認対象は Azure Document Intelligence にする。そのうえで、精度・コスト・既存基盤との相性を見て、Google Document AI / Amazon Bedrock VLM / VLM と比較する。Amazon Textract と Azure AI Content Understanding は、この用途では除外する。

## VLMの使い方

VLMは、まずAPIとして呼び出す形で使うのが自然である。

```text
画像
  -> Lambda / API server / batch worker
  -> VLM API
  -> JSON結果を保存
```

この場合、自社サーバー上でVLM model自体を動かすのではなく、自社側は画像取得、prompt作成、VLM API呼び出し、結果検証、保存を担当する。

自前GPUサーバーでVLMを動かす方法もあるが、GPU、model管理、スケール、監視が必要になるため、PoC段階では後回しでよい。

## MTGで確認したいこと

| 質問 | 目的 |
| --- | --- |
| 以前 Azure Document Intelligence で何ができて、何が足りなかったか | Azure を継続候補にするか判断するため |
| 出品表の読み取り結果は、どの schema にしたいか | VLM や後処理の必要性を判断するため |
| 読み取り対象は固定フォーマットか、販売店ごとに違うか | custom model / VLM の必要性を判断するため |
| 精度評価は項目単位で見るのか、JSON全体で見るのか | 比較検証の評価指標を決めるため |
| 利用基盤は Azure / Google Cloud / AWS のどれが自然か | サービス選定とデプロイ基盤をつなげるため。AWS の場合は Textract ではなく Bedrock VLM を検討する。 |

## 参考

- Azure Document Intelligence: https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/overview
- Google Document AI: https://cloud.google.com/document-ai/docs/overview
- Amazon Textract: https://docs.aws.amazon.com/textract/latest/dg/what-is.html
- Amazon Bedrock: https://docs.aws.amazon.com/bedrock/
- Azure AI Content Understanding article: https://qiita.com/nohanaga/items/5d8009cd61ac60fb493a
- OpenAI Images and Vision: https://platform.openai.com/docs/guides/images-vision
