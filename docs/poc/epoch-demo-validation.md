# Epoch Demo Validation

## purpose

- エポックの意味を、実際に Colab 上で画像分類モデルを学習して体感する
- 外装 / 内装の画像分類を題材に、学習データ、テストデータ、accuracy、loss の違いを確認する
- 中古車AI業務自動化 PJ の AI 学習基盤理解に向けた初回ハンズオン結果を整理する

## scope

- task: 外装画像と内装画像の二値分類
- environment: Google Colab
- model type: 小規模な CNN 画像分類モデル
- classes:
  - `exterior`
  - `interior`
- image size: `224 x 224`

## conclusion

今回の検証では、エポックとは「同じ学習データを何周見せるか」であり、周回数が増えると model の内部重みが少しずつ変わることを確認した。学習データそのものの情報量は増えていないが、model は各周回で予測、答え合わせ、重み更新を繰り返すため、accuracy や loss は変化する。

一方で、少ない学習データでは、epoch を増やすほど必ず未知画像に強くなるわけではないことも確認した。local の10枚 dataset では、学習データ上の accuracy は 100% になったが、学習に使っていない画像では誤判定が発生した。これは、model が「外装 / 内装の一般的な違い」ではなく、学習データに含まれる構図、明るさ、背景、スクショの癖などに寄ってしまう可能性を示している。

公開 dataset を使って train 39枚、test 9枚に増やした検証では、1, 2, 3, 5 epoch の test accuracy は同じだったが、test loss は変化した。つまり、正解数が同じでも、model の予測の自信度やズレ方は epoch 数によって変わる。accuracy だけを見ると違いが見えない場合でも、loss を見ることで、model がどれくらい迷わず正解方向に近い score を出しているかを確認できる。

この結果から、実務では epoch 数を増やすだけでは不十分であり、train / validation / test を分け、未知データで評価しながら、過学習し始める前の適切な epoch 数を見つける必要がある。また、学習データの量だけでなく、外装 / 内装それぞれの明るさ、角度、背景、車種、画質などのバリエーションを増やし、特定の癖に偏らない dataset を作ることが重要である。

## local dataset experiment

最初に user が local で小さい dataset を作成した。

```text
car_epoch_demo/
  train/
    exterior/
      exterior_001.png
      ...
      exterior_005.png
    interior/
      interior_001.png
      ...
      interior_005.png
```

Colab 上では zip を `/content/car_epoch_demo.zip` に upload し、展開後に以下を確認した。

```text
/content/car_epoch_demo/train
children: ['exterior', '.DS_Store', 'interior']
exterior: 5 files
interior: 5 files
```

TensorFlow / Keras で読み込んだ結果:

```text
Found 10 files belonging to 2 classes.
class_names: ['exterior', 'interior']
```

## first epoch result

最初に `epochs=1` で学習した。

```text
5/5 - accuracy: 0.2000 - loss: 1.5016
```

この `5/5` は、10枚の画像を `batch_size=2` で5回に分けて処理し、全データを1周見たことを表す。

## five epoch continuation result

同じ model に対して追加で `epochs=5` を実行した。

```text
Epoch 1/5 - accuracy: 0.6000 - loss: 0.6845
Epoch 2/5 - accuracy: 0.9000 - loss: 0.5702
Epoch 3/5 - accuracy: 1.0000 - loss: 0.4123
Epoch 4/5 - accuracy: 1.0000 - loss: 0.2630
Epoch 5/5 - accuracy: 1.0000 - loss: 0.1147
```

この時点の model は、最初の1エポックに加えて5エポック追加学習しているため、合計6エポック分の重み更新が入っている。

## first test on unseen local images

学習に使っていない画像を `/content/test/` に配置した。

```text
/content/test/test_exterior_001.png
/content/test/test_interior_001.png
```

6エポック学習済み model の予測:

```text
test_exterior_001.png
score: 0.9387407898902893
prediction: interior

test_interior_001.png
score: 0.900811493396759
prediction: interior
```

結果:

- 外装テスト画像は不正解
- 内装テスト画像は正解
- 学習データでは accuracy が 100% でも、未知画像では外れることを確認した

## fresh model epoch comparison on local images

1エポックだけの結果を見るため、model を新規作成して `epochs=1` のみ学習した。

```text
test_exterior_001.png
score: 0.4045284390449524
prediction: exterior

test_interior_001.png
score: 0.4085603952407837
prediction: exterior
```

2エポック model:

```text
test_exterior_001.png
score: 0.41378793120384216
prediction: exterior

test_interior_001.png
score: 0.4694959819316864
prediction: exterior
```

3エポック model:

```text
test_exterior_001.png
score: 0.5882319211959839
prediction: interior

test_interior_001.png
score: 0.5794752836227417
prediction: interior
```

観察:

- 1エポック / 2エポックでは両方 exterior 寄り
- 3エポック以降では両方 interior 寄り
- 画像10枚だけでは、epoch 数を変えるだけで判断が大きく揺れた
- 少量データでは、学習が進むほど賢くなるとは限らず、学習データの癖に偏る

## public dataset experiment

追加検証として Hugging Face の dataset を Colab で取得した。

試行:

- `Dinusharg/Car_interior_exterior_v1`: `DatasetNotFoundError`
- `Dinusharg/Car_interior_exterior_v2`: gated dataset のため認証が必要
- `DamianBoborzi/car_images`: 読み込み成功

`DamianBoborzi/car_images` の構造:

```text
DatasetDict({
    train: Dataset({
        features: ['image', 'text', 'original_filename', 'source', 'aesthetic_score'],
        num_rows: 62027
    })
    test: Dataset({
        features: ['image', 'text', 'original_filename', 'source', 'aesthetic_score'],
        num_rows: 1625
    })
})
```

この dataset は外装 / 内装のラベル付き dataset ではないため、`text` 列に含まれる語から分類を推定して保存した。

保存先:

```text
/content/car_epoch_demo_hf/
  train/
    exterior/
    interior/
  test/
    exterior/
    interior/
```

途中で `interior` に外装画像が混じっていたため、user が目視で削除した。補充は行わなかった。

最終読み込み結果:

```text
Found 39 files belonging to 2 classes.
Found 9 files belonging to 2 classes.
class_names: ['exterior', 'interior']
```

## public dataset epoch comparison

同じ train / test split で、各 epoch 数ごとに新しい model を作成して評価した。

```text
epochs=1 test_accuracy=0.889 test_loss=0.624
epochs=2 test_accuracy=0.889 test_loss=0.315
epochs=3 test_accuracy=0.889 test_loss=0.288
epochs=5 test_accuracy=0.889 test_loss=0.291
```

解釈:

- test は9枚なので、`test_accuracy=0.889` はおおよそ9枚中8枚正解
- 1, 2, 3, 5エポックで正解数は変わらなかった
- `test_loss` は 1 -> 2 -> 3 epoch で下がり、5 epoch でわずかに上がった
- 正解数が同じでも、予測の自信度やズレ方は epoch 数によって変わる

## terms clarified

- `model`: AI の判断エンジン。画像を分類したり、物体を検出したり、文章を生成したりする能力を持つ部品。
- `epoch`: 学習データ全体を何周見せたかを表す単位。
- `train`: モデルに学習させる教材データ。
- `test`: 学習には使わず、未知データに対する実力を測る評価データ。
- `test_accuracy`: test画像のうち何枚を正しく分類できたか。
- `test_loss`: 予測のズレや迷いの大きさ。正解数が同じでも loss は変わる。

## learnings

- `model.fit(train_ds, epochs=N)` は `train_ds` だけを使って学習する。
- `model.evaluate(test_ds)` は評価だけで、model の重みは更新しない。
- 同じ model に追加で `fit()` すると、過去の学習結果にさらに学習が積み上がる。
- epoch 数ごとの比較では、毎回新しい model を作る必要がある。
- 少量データでは、学習データの accuracy が高くても未知画像に弱いことがある。
- test accuracy だけでなく test loss も見ると、予測の迷い方の変化が分かる。
- 説明文から自動分類した dataset はラベルノイズが混ざりやすく、目視確認が必要。

## next actions

- test で間違えた画像を特定し、どのような画像が苦手か確認する。
- 外装 / 内装の画像をもう少し増やし、ラベルノイズを減らす。
- `train`, `val`, `test` の3分割を導入し、学習中の validation accuracy / loss も見る。
- 次の段階では、分類ではなく YOLO などを使った車体 / バナー / ロゴの物体検出を体験する。
