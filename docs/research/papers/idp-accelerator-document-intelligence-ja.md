# IDP Acceleratorによる文書抽出から検証までのAgentic Document Intelligence

原文: IDP Accelerator: Agentic Document Intelligence from Extraction to Compliance Validation  
PDF: `../tmp/papers/2602.23481.pdf`

## 概要

この論文は、非構造文書から情報を抽出し、構造化し、検証まで行うエージェント型の文書処理フレームワークを提案している。

複数文書がまとまったパケット、複雑な推論、コンプライアンス検証までを対象としている。

## 手法

主な構成要素は、文書分割、マルチモーダルLLMによる抽出、MCPに対応した分析モジュール、ルール検証モジュールである。

文書を分類し、必要な項目を抽出し、抽出結果がルールに合っているかを確認する。

## 結果

ヘルスケア領域の本番導入例では、分類精度、処理遅延、運用コストの改善が示されている。

## このPJ観点での読みどころ

- 出品表読み取りの「抽出して終わり」ではなく、検証まで含めた設計の参考になる。
- MCPやAgentic workflowの考え方は、AI基盤の全体設計に近い。
- 書類読み取り側のTOBEを考える材料になる。
