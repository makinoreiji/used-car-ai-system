# セグメンテーションで YOLO Segment を使う理由

## 概要

この資料は、バナーやナンバープレートなどのmask作成において、まずYOLO Segmentを採用候補にする理由を整理する。

結論として、今回PJのセグメンテーションでは、まずYOLO Segmentを試すのが自然である。

YOLO Segmentは、対象物の位置、種類、maskをまとめて出せるため、後続のインペイント、ぼかし、重なり判定、掲載可否判断につなげやすい。

## PJ 方針

まずはYOLO Segmentで、バナーやナンバープレートのmaskを作成する。

YOLO Segmentは最終判断を行うモデルではなく、後続処理に渡すための「加工対象領域を作る役割」として扱う。

標準的なYOLO Segmentで失敗ケースを確認し、その結果に応じて、SAM、DeepLabV3+ ResNet50、Mask R-CNN、人間レビュー、ルールベース判定を追加で検討する。

## 理由

YOLO Segmentを勧める理由は以下である。

- 今回必要なのは、bboxだけでなく、加工対象領域のmaskである。
- YOLO Segmentは、位置・種類・maskを同時に出せる。
- ナンバープレートのような対象は、YOLO Segmentで十分処理できる可能性が高い。
- セグメンテーションでもYOLO系は処理速度が強く、大量画像処理に向いている。
- YOLO Segmentで足りない場合も、SAMやDeepLabV3+、Mask R-CNNとの比較に展開しやすい。

## 詳細

### YOLO Segmentでできること

YOLO Segmentでは、画像を入力すると、検知対象ごとにclass、bbox、mask、scoreを返す。

```text
入力画像
↓
YOLO Segment
↓
結果1:
  class = banner
  bbox = バナーの位置
  mask = バナーの領域
  score = 0.91

結果2:
  class = license_plate
  bbox = ナンバープレートの位置
  mask = ナンバープレートの領域
  score = 0.87
```

YOLO detectionがbbox中心であるのに対して、YOLO Segmentはmaskも出せる。

そのため、後続のインペイントやぼかしに渡す加工領域を作りやすい。

### YOLO detectionとの違い

YOLO detectionは、対象物の位置をbboxで出す。

YOLO Segmentは、bboxに加えて、対象物の形に沿ったmaskを出す。

```text
YOLO detection:
バナーを四角で囲む

YOLO Segment:
バナーの形に近い領域をmaskで出す
```

ナンバープレートのように矩形に近い対象であれば、bboxでも十分な場合がある。

一方で、バナー、ロゴ、看板、車体と重なった広告要素では、bboxだけだと余計な領域まで加工する可能性がある。

そのため、加工対象が単純ならYOLO detection + OpenCV、加工対象の形や重なりを考慮するならYOLO Segmentが候補になる。

### 後続処理の条件分けに使う

セグメンテーションは、きれいなmaskを作るためだけではなく、後続処理を安全に分岐させるための構造情報として使える。

今回PJでは、以下のような条件分けに使える。

```text
banner_mask が car_mask と重なる
→ 掲載不可 / レビュー

banner_mask が背景側だけ
→ インペイント

plate_mask がある
→ ぼかし / 塗りつぶし

plate_mask が取れないが plate bbox はある
→ bboxでぼかし fallback
```

つまり、maskは最終成果物ではなく、加工可否や処理方法を決めるための中間データである。

### ナンバープレートにはYOLO Segmentが向いている可能性が高い

ナンバープレートは、比較的セグメンテーションしやすい対象である可能性が高い。

理由は以下である。

- 形が矩形に近い
- 車両上の出現位置に一定の傾向がある
- 色や質感が比較的一貫している
- bboxでも実用になるケースが多い
- ぼかし / 塗りつぶしなら、超精密maskでなくても許容されやすい

そのため、ナンバー処理だけなら以下でも十分な可能性がある。

```text
YOLO detectionでplate bbox
↓
OpenCVで矩形ぼかし
```

より自然な処理にしたい場合は、以下を検討する。

```text
YOLO Segmentでplate mask
↓
mask領域をぼかし / 塗りつぶし
```

### 難しいのはバナー・ロゴ・映り込み

ナンバープレートより難しいのは、以下である。

- バナー
- 他店舗ロゴ
- 背景看板
- 窓への映り込み
- 車体に重なる広告要素

これらは、対象の境界が曖昧だったり、車体と重なったり、加工してよいかの業務判断が必要になる。

そのため、YOLO Segment単体で完結させるのではなく、車体maskやルールベース判定と組み合わせる必要がある。

```text
YOLO Segment:
バナー / ナンバー / ロゴ候補のmaskを出す

車体mask:
車体領域を保護する

Rule:
重なり判定、加工可否、レビュー送りを決める
```

### YOLO SegmentとDeepLabV3+ ResNet50の違い

現行実装では、DeepLabV3+ ResNet50が `background / car / plate` の3クラスをピクセル単位で分類し、車体maskとナンバーmaskを作っている。

```text
入力画像
↓
DeepLabV3+ ResNet50
↓
各ピクセルを分類
  0 = background
  1 = car
  2 = plate
↓
car_mask / plate_mask
```

ここでのResNet50は、DeepLabV3+の中の特徴抽出器である。

役割分担は以下である。

| 部品 | 役割 |
|---|---|
| ResNet50 | 画像特徴を抽出する |
| DeepLabV3+ | 特徴を使って各ピクセルを分類し、maskを作る |

一方でYOLO Segmentは、対象物ごとにclass、bbox、maskを出す。

```text
YOLO Segment
↓
banner mask
plate mask
logo mask
```

DeepLabV3+ ResNet50は、車体maskのように画像全体をピクセル単位で塗り分ける用途に向いている。

YOLO Segmentは、バナー、ナンバー、ロゴなど、対象物単位でmaskを出したい場合に向いている。

### SAMとの関係

SAMは、promptに応じてmaskを出すモデルである。

ただし、SAMはimage encoderが重く、本番で全画像に毎回使うにはコストや速度が課題になる可能性がある。

そのため、今回PJではSAMを以下のように使うのが自然である。

```text
SAM:
仮アノテーション / 疑似ラベル作成 / mask作成補助

YOLO Segment:
本番処理候補
```

つまり、SAMで教師データを作り、そのデータでYOLO SegmentやDeepLabV3+を育てる構成が考えられる。

### Mask R-CNNとの関係

Mask R-CNNは、インスタンスセグメンテーションの代表的なtwo-stageモデルである。

一方で、果樹園環境の比較論文では、YOLOv8 SegmentがMask R-CNNより精度・速度の両面で良い結果を示している。

この結果から、今回PJではまずYOLO Segmentを試し、mask品質が足りない場合にMask R-CNNを比較対象にするのが自然である。

Mask R-CNNは、初期本命というより、精密なインスタンス分離が必要になった場合の比較候補として扱う。

### モデルサイズ選定

YOLO系には、n / s / m / l / x のように複数サイズのモデルがある。

基本方針は、まず軽量モデルで試し、精度が足りなければ重いモデルや精度重視モデルに上げる。

```text
軽量モデルで試す
↓
精度・失敗ケースを見る
↓
足りなければ重いモデル / 精度重視モデルに上げる
```

最初から重いモデルを使うと、処理時間やコストが上がり、実運用に乗せにくくなる可能性がある。

軽量モデルで十分な精度が出るなら、その方が本番処理には向いている。

### 評価で見るべき指標

YOLO Segmentを評価するときは、mask品質と後続処理への影響をセットで見る。

見るべき指標は以下である。

| 指標 | 見ること |
|---|---|
| mask precision | 予測したmaskがどれだけ正しいか |
| mask recall | 本来mask化すべき領域をどれだけ拾えたか |
| mAP mask | instance segmentation全体の性能 |
| IoU / mIoU | 予測maskと正解maskの重なり |
| 処理時間 | 1枚あたり何秒かかるか |
| 後続処理OK率 | インペイント / ぼかし / レビュー分岐に使えるか |

今回PJでは、特に以下を確認する。

- ナンバーmaskがぼかしに使えるか
- バナーmaskがインペイントに使えるか
- 車体を誤って加工対象にしていないか
- バナーと車体の重なり判定に使えるか
- 1枚あたり処理時間が許容範囲か

### アノテーションツール

YOLO Segment用のmaskアノテーションでは、RoboflowやCVATが候補になる。

一方で、PJ全体では分類、検知、セグメンテーション、インペイント、人間レビュー、LLM/VLM仮アノテーションまで含める必要がある。

そのため、YOLO Segment単体の学習データ作成ではRoboflow / CVAT、標準ワークフロー全体ではLabel Studioも引き続き有力である。

### 現時点の結論

セグメンテーションでは、まずYOLO Segmentを試すのが自然である。

特にナンバープレートは、YOLO detectionまたはYOLO Segmentで十分処理できる可能性が高い。

一方で、バナー、ロゴ、窓への映り込み、車体に重なる広告要素は、YOLO Segment単体ではなく、車体maskやルールベース判定と組み合わせて扱う。

今後は、YOLO Segmentでナンバー・バナー・ロゴのmaskを作り、失敗ケースを確認したうえで、必要に応じてSAM、DeepLabV3+ ResNet50、Mask R-CNN、人間レビュー導線を組み合わせる方針が良い。
