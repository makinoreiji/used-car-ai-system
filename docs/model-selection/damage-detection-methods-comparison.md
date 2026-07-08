# Damage Detection Methods Comparison

## 目的

中古車画像から傷の位置や種類を読み取りたい場合に、どの手法を選ぶべきか判断できるようにする。

## 結論

まずは `YOLO detection` を候補にする。

理由は、傷の位置を bounding box で出せて、`scratch / dent / paint_peel / rust` のような傷種別も class として同時に出せるため。

ただし、傷の輪郭・面積・長さまで必要な場合は `YOLO segment`、傷が重なる場合や個別の傷を厳密に分けたい場合は `Mask R-CNN / instance segmentation`、微細な傷や未知の傷まで拾いたい場合は `anomaly detection` を比較する。

## 比較表

| 手法 | できること | メリット | デメリット | 向いている場合 |
| --- | --- | --- | --- | --- |
| YOLO detection | 傷の位置を box で出し、傷種別を class として出す | 実装しやすい。アノテーションが比較的軽い。API化しやすい。まず検証しやすい。 | 傷の正確な形・面積・長さは分からない。細い傷や小さい傷は見逃しやすい。 | どこに、どの種類の傷があるかを言えればよい場合 |
| YOLO segment | 傷の領域を mask で出し、傷種別も出す | 傷の輪郭や面積を扱える。YOLO系で構成を寄せやすい。 | mask アノテーションが必要。detection より準備コストが高い。細かい傷では mask 品質が課題になりやすい。 | 傷の形、大きさ、面積まで必要な場合 |
| Mask R-CNN / instance segmentation | 傷ごとに mask と class を出す | 複数の傷を個別に扱いやすい。重なりや近接した傷を分けやすい。 | YOLOより構成・学習・運用が重くなりやすい。実装やチューニングの負荷が高い。 | 傷が重なる、近接する、個別単位で厳密に扱いたい場合 |
| Anomaly detection | 通常状態と違う箇所を異常として検出する | 未知の傷や微細な異常を拾える可能性がある。傷種別の定義が難しい場合にも使える。 | 傷の種類分類は別途必要。誤検知が出やすい。正常画像の品質に強く依存する。 | 微細な擦り傷、未知の傷、見逃しを減らしたい場合 |

## 判断基準

```text
傷の有無だけでよい
  -> 画像分類

傷の位置と種類が分かればよい
  -> YOLO detection

傷の形・面積・長さまで必要
  -> YOLO segment

傷同士の重なりや個別管理が重要
  -> Mask R-CNN / instance segmentation

未知の傷や微細な傷を拾いたい
  -> anomaly detection
```

## アノテーション観点

| 手法 | 必要なアノテーション |
| --- | --- |
| YOLO detection | 傷を囲む bounding box + 傷種別 |
| YOLO segment | 傷の mask + 傷種別 |
| Mask R-CNN / instance segmentation | 傷ごとの mask + 傷種別 |
| Anomaly detection | 正常画像、または異常領域ラベル |

## MTGで確認したいこと

| 質問 | 目的 |
| --- | --- |
| 傷は位置まで分かればよいか、面積まで必要か | detection で足りるか segmentation が必要か判断するため |
| 傷種別は何種類に分けるか | class 設計を決めるため |
| 微細な擦り傷まで対象にするか | anomaly detection が必要か判断するため |
| 見逃しと誤検知のどちらを避けたいか | 評価指標と threshold を決めるため |
| 出力は人間確認用か、査定・価格計算まで使うか | 必要な精度と説明粒度を決めるため |
