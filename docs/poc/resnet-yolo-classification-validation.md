# ResNet / YOLO Classification Validation

## 目的

外装 / 内装の画像分類について、ResNet と YOLO classify を同じ dataset で比較し、分類精度と epoch 数による変化を確認する。

## 結論

今回の小規模 dataset では、10 epochs の ResNet が最も高い test accuracy になった。ラベルは目視確認済みだが、test が9枚しかなく、どの画像を `train` / `val` / `test` に入れたかで結果が大きく変わりやすい。そのため、今回の結果だけで採用 model を決めるのではなく、ResNet と YOLO classify を同じデータ条件で学習・評価できることを確認した検証として扱う。

## 検証内容

Hugging Face の `DamianBoborzi/car_images` から説明文ベースで外装 / 内装画像を抽出し、Colab 上で比較用 dataset を作成した。

```text
train: exterior 16 / interior 15
val:   exterior 4  / interior 3
test:  exterior 5  / interior 4
```

比較対象は `ResNet18` と `YOLO classify`。それぞれ 3 epochs と 10 epochs で学習し、同じ test dataset で評価した。

## 検証結果

```text
ResNet 3 epochs:  5 / 9 = 0.556
YOLO 3 epochs:    6 / 9 = 0.667
ResNet 10 epochs: 9 / 9 = 1.000
YOLO 10 epochs:   7 / 9 = 0.778
```

YOLO 10 epochs では外装5枚はすべて正解し、内装4枚中2枚を exterior と誤判定した。次は test 枚数を増やし、ラベルを目視整理したうえで再比較する。
