# YOLO Segment vs SAM

## 目的

車体・背景・バナー・ロゴなどをピクセル単位で切り分ける場合に、`YOLO segment` と `SAM` のどちらを使うべきか判断できるようにする。

## 結論

対象クラスが決まっていて、APIとして安定運用したい場合は `YOLO segment` をまず検討する。車体、ナンバー、バナーなど、検出したい対象が明確であれば、YOLO単体で `box / class / confidence / mask` まで返せるため、構成がシンプルになる。

一方、対象が固定されていない、または「このbox内の対象を切り出す」「この点の周辺を切り出す」のように柔軟な指定をしたい場合は `SAM` が向いている。SAM は汎用的なマスク生成に強く、YOLO の bounding box を prompt として渡す構成にもできる。

今回の進め方としては、最初から `YOLO detect -> SAM` の2段構成にせず、まず `YOLO segment` だけで必要な mask 品質が出るか試す。YOLO segment で車体・ナンバー・バナーなどの mask が十分に取れるなら、SAM の繋ぎ込みは不要。mask が粗い、輪郭が足りない、未知対象に弱いなどの問題が出た場合に、`YOLO detect -> SAM` を比較候補にする。

## 比較

| 観点 | YOLO segment | SAM |
| --- | --- | --- |
| 主な役割 | 決まったクラスの検出 + マスク生成 | prompt に応じた汎用マスク生成 |
| 出力 | `box`, `class`, `confidence`, `mask` | `mask` |
| 入力の指定 | 学習済みクラスを自動検出 | 点、box、粗いmaskなどの prompt |
| 強い場面 | 車体、ナンバー、バナーなど対象が決まっている場合 | 対象を柔軟に指定したい場合 |
| API化 | しやすい。1モデルで完結しやすい | prompt 設計が必要。YOLOなど前段と組み合わせると安定しやすい |
| 一貫性 | 学習したクラスに対して安定しやすい | prompt の与え方に品質が左右される |
| 汎用性 | 学習済みクラスに依存する | 汎用性が高い |
| 構成の複雑さ | 比較的シンプル | YOLO + SAM など2段構成になりやすい |
| 学習データ | 対象クラスの segmentation annotation が必要 | 基本は事前学習済みを prompt で使える |
| 今回PJでの位置づけ | 業務APIの本命候補 | 柔軟な切り出し・精密マスクの比較候補 |

## 使い分け

```text
車体、ナンバー、バナーなど決まった対象を自動で検出し、mask まで返したい
  -> YOLO segment

YOLOで取った bounding box の中から、より柔軟に対象領域を切り出したい
  -> YOLO detect + SAM

対象が固定されておらず、人間や別モデルの指示で切り出したい
  -> SAM
```

## 今回PJでの有力構成

### 構成A: YOLO segment 単体

```text
画像
  -> YOLO segment
  -> car / license_plate / banner などの class, box, mask
  -> OpenCV / LaMa でマスク・補完
```

メリット:

- 1モデルで完結しやすい
- API化しやすい
- 推論フローが単純

デメリット:

- 対象クラスごとに学習データと mask annotation が必要
- 未学習の対象には弱い

### 構成B: YOLO detect + SAM

```text
画像
  -> YOLO detect
  -> car などの bounding box
  -> SAM に box prompt として渡す
  -> car mask
  -> OpenCV / LaMa で背景・不要要素を加工
```

メリット:

- YOLO の検出結果を使って SAM の対象を安定指定できる
- SAM の汎用的なマスク生成力を使える

デメリット:

- 2モデル構成になり、APIの処理が重くなりやすい
- YOLO の box がズレると SAM の mask もズレる
- latency / cost / monitoring 対象が増える

## 判断基準

最初の検証では、以下の順で見る。

```text
1. YOLO segment だけで必要な mask 品質が出るか
2. 出ない場合、YOLO detect + SAM で改善するか
3. それでも難しい場合、対象クラスや annotation 方針を見直す
```

今回のPJでは、まず `YOLO segment` を試す。これで足りるなら、構成がシンプルで API 化もしやすい。足りない場合だけ `YOLO detect -> SAM` に進むのが自然である。
