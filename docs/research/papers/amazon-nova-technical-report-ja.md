# Amazon Novaモデル群の技術レポート

原文: The Amazon Nova Family of Models: Technical Report and Model Card  
PDF: `../tmp/papers/2506.12103.pdf`

## 概要

この技術レポートは、Amazon Novaのモデル群を説明している。

Nova Pro、Nova Lite、Nova Micro、Nova Canvas、Nova Reelなどがあり、テキスト、画像、動画、文書処理などのマルチモーダル用途を対象にしている。

## 手法・特徴

Nova Proは高性能なマルチモーダルモデル、Nova Liteは低コスト・高速なマルチモーダルモデル、Nova Microは低遅延のテキストモデルとして位置づけられている。

レポートでは、各種ベンチマーク、エージェント性能、長文コンテキスト、実行性能、安全性などが整理されている。

## 結果

Amazon Bedrock上で利用できる基盤モデルとして、用途に応じたコスト・速度・精度の選択肢を提供することが主眼である。

## このPJ観点での読みどころ

- AWS上でVLMを使う場合の候補として、Bedrock + Nova系を検討できる。
- アノテーション用途では、多少遅くても判断理由を出せるVLMが有効。
- 実処理モデルではなく、仮アノテーションや差分分析側で使う位置づけが現実的。
