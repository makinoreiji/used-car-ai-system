# ResNet50で抽出した特徴量とDeepForestによる皮膚病変画像の疾患分類

原文: Disease Classification within Dermascopic Images Using features extracted by ResNet50 and classification through DeepForest  
著者: Suhita Ray  
所属: Indian Institute of Technology, Kharagpur  
原文PDF: `../tmp/papers/1807.05711.pdf`

## 今回やりたいこと

この論文でやりたいことは、皮膚病変画像を7クラスに分類することである。

背景として、ISIC 2018 Challengeの `Skin Lesion Analysis Towards Melanoma Detection` に向けた提出の一部として、皮膚病変画像の分類手法を提案している。

使用したデータは、`ISIC 2018: Skin Lesion Analysis Towards Melanoma Detection` のグランドチャレンジデータセットから抽出したものである。

通常、画像分類ではCNNを使って画像特徴を学習し、その後段にsoftmax層などの分類器を置いて分類する。しかし、この論文ではその構成をそのまま使わず、ResNet50で画像特徴を抽出し、その特徴量をDeepForestに渡して分類する構成を採っている。

この構成を採用した理由は、以下である。

- CNNは画像の特徴抽出に強い。
- ただし、CNNを十分に学習させるには大量のラベル付きデータと計算資源が必要になる。
- DeepForestは、小規模データでも比較的有効に動作するとされている。
- DeepForestはモデルの複雑さを自動的に調整できるため、データ不均衡にも対応しやすい。

つまり、この論文の狙いは、ResNet50の画像特徴抽出能力と、DeepForestの小規模データへの強さを組み合わせて、皮膚病変画像を分類することである。

## アプローチ

アプローチは大きく2段階である。

1. ResNet50を使って、皮膚病変画像から特徴量を抽出する。
2. 抽出した特徴量をgcForest、つまりDeepForestに入力し、7クラス分類を行う。

ResNet50は、ImageNetで事前学習済みのものを使用している。論文では、ResNet50をこのデータセット向けにファインチューニングせず、事前学習済みの重みをそのまま使っている。

分類器としては、通常のsoftmax層ではなく、gcForestを使用している。gcForestは、複数の分類器をカスケード状に積み重ねる決定木系アンサンブル手法である。

この論文では、gcForestのうち、マルチグレインスキャン部分は使わず、カスケード部分のみを使用している。

## アプローチの詳細説明

### ResNet50による特徴抽出

畳み込みニューラルネットワークは、畳み込みフィルタによって画像から特徴量を抽出し、バックプロパゲーションによってパラメータを学習する。

画像分類において、人間が画像ごとの差分となる特徴を正確に定義することは難しい。そのため、CNNは画像分類タスクで広く使われている。

この論文では、ImageNetで事前学習済みのResNet50を使う。入力画像は、ResNet50の入力要件に合わせて `224 x 224` にリサイズする。

ResNet50の最後の全結合層を取り除くことで、分類結果ではなく、画像を表す特徴量を取得する。この特徴量は `2048次元の特徴ベクトル` である。

論文では、ResNet50をファインチューニングしていない。理由は、ResNet50は多くの画像に対して有効な特徴を抽出できる能力を持っているため、ImageNetで事前学習された重みをそのまま使ったとしている。

また、特徴ベクトルは大きな計算資源を使わずに取得できたと説明されている。

### gcForestによる分類

ResNet50から得られた `2048次元の特徴ベクトル` を、gcForestに入力する。

gcForestは、Zhi-Hua Zhouらが提案したDeepForestの一種であり、決定木系の分類器を複数組み合わせるアンサンブル手法である。

元のgcForestには、マルチグレインスキャンとカスケードの2つの構成がある。しかし、この論文ではカスケード部分のみを使っている。

マルチグレインスキャンを使わなかった理由は、画像内の空間的な相関はResNet50のCNN部分で既に捉えられていると考えたためである。

また、2048次元の特徴ベクトルを時系列データのように扱い、1次元のスライディングウィンドウを適用することも検討余地として述べている。ただし、計算資源が限られていたため、この方法は実施していない。著者は、この方法を使えば性能が大きく向上する可能性があると考えている。

### gcForestの層構造

各画像から、まずResNet50によって `2048次元の特徴ベクトル` を生成する。

この特徴ベクトルを使って、以下の4つの分類器を学習する。

- XGBClassifier
- Random Forest Classifier
- Extra Trees Classifier
- Logistic Regression Classifier

各層では、4つの分類器それぞれが、7クラスに対応する `7次元の確率分布ベクトル` を出力する。

そのため、4つの分類器の出力を合わせると、`7 x 4 = 28次元` のベクトルになる。

この28次元ベクトルを、元の2048次元特徴ベクトルと連結する。その結果、`2076次元の特徴ベクトル` が作られる。

この2076次元の特徴ベクトルが、次のカスケード層への入力になる。

モデルの性能は各層で評価される。性能に有意な改善が見られない場合、モデルはそれ以上層を増やさず、最も高い精度を示した最後の層を返す。

論文中の図では、このgcForestの構造が示されている。図中でForestとして表現されている4つの分類器は、Logistic Regression、XGBClassifier、Random Forest Classifier、Extra Trees Classifierである。

## アプローチの検証方法・検証結果

検証では、データセットを学習セットとテストセットに分割している。

分割比率は `0.1` とされている。論文上の表現では、学習セットとテストセットに分割し、そのsplit ratioを0.1としたと説明されている。

この分割データセットで得られた結果は以下である。

- 学習精度: `97.15%`
- テスト精度: `80.04%`

学習精度とテスト精度には差がある。論文では、この結果の主な理由として、`5-fold cross validation` のみを使用したことを挙げている。

著者は、`10-fold cross validation` を使用していれば、過学習はより少なくなった可能性があると述べている。

ただし、計算資源が限られていたため、この研究では `5-fold cross validation` しか使用できなかった。

## 論文の中の考察

論文では、gcForestは他の事例で使われた場合と比べて、それほど良い結果を示さなかったと考察している。

主な原因として挙げられているのは、ResNet50で抽出した特徴量が、皮膚病変画像を適切に表現できていなかった可能性である。

この問題への対処として、ResNet50のファインチューニングが提案されている。具体的には、事前学習済みResNet50の最後の数層を、低い学習率で追加学習する方法である。

ただし、時間が不足していたため、この改善案は実施されていない。著者は、この点を今後の改善余地として残している。

この論文から読み取れる重要な点は、事前学習済みResNet50を特徴抽出器として使うだけでも分類は可能だが、対象ドメインに対して特徴量が十分に合っていない場合、分類性能には限界が出るということである。

また、学習精度が高くテスト精度が低い場合、モデルが学習データに寄りすぎている可能性がある。そのため、cross validationの方法、データ量、データ不均衡、ファインチューニングの有無を含めて検証する必要がある。

## 参考文献

1. Noel C. F. Codella, David Gutman, M. Emre Celebi, Brian Helba, Michael A. Marchetti, Stephen W. Dusza, Aadi Kalloo, Konstantinos Liopyris, Nabin Mishra, Harald Kittler, Allan Halpern: “Skin Lesion Analysis Toward Melanoma Detection: A Challenge at the 2017 International Symposium on Biomedical Imaging (ISBI), Hosted by the International Skin Imaging Collaboration (ISIC)”, 2017; arXiv:1710.05006.
2. Philipp Tschandl, Cliff Rosendahl, Harald Kittler: “The HAM10000 Dataset: A Large Collection of Multi-Source Dermatoscopic Images of Common Pigmented Skin Lesions”, 2018; arXiv:1803.10417.
3. K. He, X. Zhang, S. Ren, and J. Sun: “Deep residual learning for image recognition”. In CVPR, 2016.
4. Zhi-Hua Zhou, Ji Feng: “Deep Forest”, 2018; arXiv:1702.08835.
