# AWS Bedrock上のLLMによるレシート明細分類評価

原文: Analysis of LLM Performance on AWS Bedrock: Receipt-item Categorisation Case Study  
PDF: `../tmp/papers/2604.01615.pdf`

## 概要

この論文は、AWS Bedrock上の複数LLMを使って、レシート明細のカテゴリ分類を評価している。

精度だけでなく、応答の安定性、トークンコスト、プロンプト方式も比較対象にしている。

## 手法

Claude、Mixtral、Mistralなどのモデルを比較し、zero-shotとfew-shotのプロンプトを試している。

分類タスクに対して、どのモデルとプロンプト方式がコスト効率よく使えるかを検証している。

## 結果

Claude 3.7 Sonnetが、精度とコストのバランスで良い結果を示したとされている。

また、LLM評価では単純な精度だけでなく、費用と安定性を見る必要がある。

## このPJ観点での読みどころ

- LLM/VLMを仮アノテーションに使う場合、精度・速度・コストの比較が必要。
- プロンプト方式によって出力品質が変わるため、判断ルール改善フローと相性が良い。
- AWS基盤を選ぶ場合、Bedrock評価の参考になる。
