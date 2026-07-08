# Inpainting Methods Comparison

## 目的

ナンバープレート、バナー、ロゴ、看板などを隠す / 消す場合に、`OpenCV`、`LaMa`、`Stable Diffusion Inpainting` のどれを使うべきか判断できるようにする。

## 結論

ナンバープレートを読めなくするだけなら、まず `OpenCV` の blur / fill / mosaic を使う。

バナー、ロゴ、看板などを消して、周辺背景に合わせて自然に埋めたい場合は `LaMa` を使う。

`Stable Diffusion Inpainting` は、見栄え重視で背景を生成したい場合の比較候補。ただし、重い、出力が揺れる、車体や背景を意図せず変えるリスクがあるため、今回PJの初期候補からは外す。

## 比較表

| 手法 | 役割 | メリット | デメリット | 向いている用途 |
| --- | --- | --- | --- | --- |
| OpenCV | blur / fill / mosaic / 簡易inpaint | 軽い。速い。安い。API化しやすい。挙動が安定している。 | 自然な背景補完は弱い。大きい領域を消すと不自然になりやすい。 | ナンバー秘匿、小さい傷や線の簡易補修 |
| LaMa | mask領域の自然補完 | 周辺背景になじませて補完しやすい。プロンプト不要で挙動を固定しやすい。Stable Diffusionより業務API化しやすい。 | OpenCVより重い。複雑な背景では不自然になることがある。model実行環境が必要。 | バナー、ロゴ、看板の自然な除去 |
| Stable Diffusion Inpainting | mask領域の生成・描き直し | text prompt で補完内容を指定できる。見栄え重視の生成に強い。 | 重い。遅い。出力が揺れやすい。車体や重要情報を変えてしまうリスクがある。 | 背景を作り替えたい、生成品質を重視した画像編集 |

## 使い分け

```text
ナンバーを読めなくしたい
  -> YOLO + OpenCV blur / mosaic

ナンバー部分を自然に消したい
  -> YOLO + LaMa も候補

バナーやロゴを消して背景になじませたい
  -> YOLO segment + LaMa

小さい傷や細い線を補修したい
  -> OpenCV inpaint で足りる可能性あり

背景を生成的に作り替えたい
  -> Stable Diffusion Inpainting
```

## 基本フロー

どの手法でも、先に「どこを処理するか」を決める必要がある。

```text
画像
  -> YOLO / YOLO segment / SAM で対象領域を決める
  -> mask を作る
  -> OpenCV / LaMa / Stable Diffusion Inpainting で加工する
```

## 今回PJでの有力構成

### ナンバー秘匿

```text
画像
  -> YOLOでナンバー位置を検出
  -> OpenCVでmask作成
  -> blur / fill / mosaic
  -> ナンバーが読めない画像
```

### バナー・ロゴ除去

```text
画像
  -> YOLO segment / SAM で不要領域のmaskを作成
  -> LaMa
  -> 不要領域を周辺背景で補完した画像
```

## 判断基準

```text
1. OpenCV blur / mosaic で業務要件を満たすか
2. OpenCV inpaint で自然さが足りるか
3. 足りない場合に LaMa を使うか
4. LaMaでも不足する場合だけ Stable Diffusion Inpainting を比較するか
```

今回の B2B 業販用途では、完璧な写真美よりも、他店舗情報が見えないこと、車体が壊れないこと、処理が速いこと、コストが合うことが重要である。そのため、初期候補は `OpenCV` と `LaMa` に絞る。

## 参考

- OpenCV Inpainting: https://docs.opencv.org/4.x/df/d3d/tutorial_py_inpainting.html
- LaMa paper: https://arxiv.org/abs/2109.07161
- LaMa GitHub: https://github.com/advimman/lama
- Hugging Face Diffusers Inpainting: https://huggingface.co/docs/diffusers/using-diffusers/inpaint
