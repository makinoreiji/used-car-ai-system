# LaMa vs Stable Diffusion Inpainting

## 目的

中古車画像からバナー、ロゴ、看板、ナンバーなどを消す場合に、`LaMa` と `Stable Diffusion Inpainting` のどちらを使うべきか判断できるようにする。

## 結論

業務APIとして安定・高速・低コストに不要要素を消したい場合は、まず `LaMa` を検討する。LaMa はインペイントに特化しており、プロンプト不要で、マスクされた領域を周辺背景に合わせて補完する用途に向いている。

一方、補完内容をテキストで制御したい、背景をより生成的に作り直したい、見栄え重視の画像生成をしたい場合は `Stable Diffusion Inpainting` が候補になる。ただし、処理が重く、出力が揺れやすく、車体や背景を意図せず変えるリスクがある。

## 比較

| 観点 | LaMa | Stable Diffusion Inpainting |
| --- | --- | --- |
| 主な役割 | マスク領域の自然補完 | マスク領域の生成・描き直し |
| 入力 | 元画像 + mask | 元画像 + mask + text prompt |
| プロンプト | 不要 | 必要または利用可能 |
| 強い場面 | バナーやロゴを消して周辺背景で埋める | 背景を新しく生成する、見栄えを作り込む |
| 安定性 | 比較的安定しやすい | prompt や seed により揺れやすい |
| 速度・コスト | 比較的軽め | 重くなりやすい |
| 制御性 | 補完内容の細かい指定は弱い | text prompt で補完内容を指定できる |
| 業務API化 | しやすい | 生成結果のばらつき管理が必要 |
| リスク | 複雑な背景では不自然になることがある | 車体や背景を意図せず変える可能性がある |
| 今回PJでの位置づけ | 本命候補 | 高品質生成が必要な場合の比較候補 |

## 使い分け

```text
他店舗バナーやロゴを消し、背景をそこそこ自然に埋めたい
  -> LaMa

ナンバーを隠したいだけ
  -> OpenCV blur / fill でも十分な可能性あり

背景を別の雰囲気に作り替えたい
  -> Stable Diffusion Inpainting

見栄え重視の画像生成をしたい
  -> Stable Diffusion Inpainting

大量画像を安く安定処理したい
  -> LaMa
```

## 今回PJでの有力構成

### 構成A: YOLO segment + LaMa

```text
画像
  -> YOLO segment
  -> banner / logo / license_plate などの mask
  -> LaMa
  -> 不要要素を周辺背景で補完
```

メリット:

- 画像処理APIとして組み込みやすい
- prompt が不要で挙動を固定しやすい
- 大量処理に向きやすい

デメリット:

- 複雑な背景では補完が不自然になる可能性がある
- 高品質な生成や背景の作り替えには向きにくい

### 構成B: YOLO / SAM + Stable Diffusion Inpainting

```text
画像
  -> YOLO / SAM
  -> mask
  -> Stable Diffusion Inpainting + prompt
  -> 指定した内容で補完・生成
```

メリット:

- 補完内容を text prompt で制御できる
- 見栄えの良い背景生成ができる可能性がある

デメリット:

- 遅い / 重い / コストが高くなりやすい
- 出力が毎回安定しない可能性がある
- 車体や重要情報を変形・生成してしまうリスクがある

## 判断基準

最初の検証では、以下の順で見る。

```text
1. OpenCV blur / fill で十分な対象か
2. LaMa で業務上許容できる自然さになるか
3. LaMa で不足する場合に Stable Diffusion Inpainting を比較するか
```

今回の B2B 業販用途では、完璧な写真美よりも、他店舗情報が見えないこと、車体が壊れないこと、処理が速いこと、コストが合うことが重要である。そのため、まず `LaMa` を本命候補として検証するのが自然である。

## 参考

- OpenCV Inpainting: https://docs.opencv.org/4.x/df/d3d/tutorial_py_inpainting.html
- LaMa paper: https://arxiv.org/abs/2109.07161
- LaMa GitHub: https://github.com/advimman/lama
- Hugging Face Diffusers Inpainting: https://huggingface.co/docs/diffusers/using-diffusers/inpaint
