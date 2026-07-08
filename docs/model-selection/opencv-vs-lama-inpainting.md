# OpenCV vs LaMa Inpainting

## 目的

ナンバープレート、バナー、ロゴ、看板などを隠す / 消す場合に、`OpenCV` と `LaMa` のどちらを使うべきか判断できるようにする。

## 結論

ナンバープレートを読めなくするだけなら、まず `OpenCV` の blur / fill / mosaic を検討する。OpenCV は AI model ではなく画像処理ライブラリなので、軽くて速く、業務APIに組み込みやすい。

バナー、ロゴ、看板などを消して、周辺背景に合わせて自然に埋めたい場合は `LaMa` を検討する。LaMa は mask された領域を自然に補完する inpainting model で、OpenCV の簡易 inpaint より自然な補完を期待できるが、処理は重くなりやすい。

## 比較

| 観点 | OpenCV | LaMa |
| --- | --- | --- |
| 主な役割 | 画像処理ライブラリ | インペイント model |
| できること | mask作成、blur、fill、mosaic、簡易inpaint | mask領域の自然補完 |
| 入力 | 画像 + 座標 / mask | 画像 + mask |
| 強い場面 | ナンバー隠し、小さい傷、単純な塗り | バナー、ロゴ、背景の自然補完 |
| 自然さ | 限定的 | 比較的高い |
| 速度 | 速い | OpenCVより重い |
| 実装 | 簡単 | model 実行環境が必要 |
| API化 | しやすい | 可能だが model 管理が必要 |
| 今回PJでの位置づけ | ナンバー隠しの第一候補 | バナー / ロゴ除去の本命候補 |

## 使い分け

```text
ナンバーを読めなくしたいだけ
  -> YOLO + OpenCV blur / mosaic

ナンバー部分を自然に消したい
  -> YOLO + LaMa も候補

バナーやロゴを消して背景になじませたい
  -> YOLO segment + LaMa

小さい傷や細い線を補修したい
  -> OpenCV inpaint で足りる可能性あり

大きめの不要領域を自然に埋めたい
  -> LaMa
```

## 基本フロー

どちらも、基本的には先に「どこを処理するか」を決める必要がある。

```text
画像
  -> YOLO / YOLO segment / SAM で対象領域を決める
  -> mask を作る
  -> OpenCV または LaMa で加工する
```

### OpenCVで隠す

```text
画像
  -> YOLOでナンバー位置を検出
  -> OpenCVでmask作成
  -> blur / fill / mosaic
  -> ナンバーが読めない画像
```

### LaMaで消す

```text
画像
  -> YOLO segment / SAM で不要領域のmaskを作成
  -> LaMa
  -> 不要領域を周辺背景で補完した画像
```

## 判断基準

最初の検証では、以下の順で見る。

```text
1. OpenCV blur / mosaic で業務要件を満たすか
2. OpenCV inpaint で自然さが足りるか
3. 足りない場合に LaMa を使うか
```

今回のPJでは、ナンバープレートの秘匿は `OpenCV` から、バナーやロゴの自然な除去は `LaMa` から試すのが自然である。

## 学ぶべきこと

| 項目 | 理解したいこと |
| --- | --- |
| mask | 画像のどの領域を加工対象にするか |
| OpenCV blur / mosaic | 読めなくするための軽量な画像処理 |
| OpenCV inpaint | 小さい領域を周辺画素から補修する処理 |
| LaMa | mask 領域を AI model で自然に補完する方法 |
| YOLO / segmentation との接続 | 検出・切り出し結果を mask として後段に渡す流れ |
