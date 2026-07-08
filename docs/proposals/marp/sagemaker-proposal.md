---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section {
    font-family: "Hiragino Sans", "Hiragino Kaku Gothic ProN", "Noto Sans JP", sans-serif;
    color: #111827;
    padding: 46px 56px;
  }
  h1 { font-size: 42px; margin-bottom: 18px; }
  h2 { font-size: 30px; margin-bottom: 18px; }
  h3 { font-size: 22px; margin: 0 0 12px; }
  p, li { font-size: 21px; line-height: 1.65; }
  ul { padding-left: 1.25em; }
  .lead { font-size: 25px; line-height: 1.7; max-width: 960px; }
  .split {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 22px;
    margin-top: 22px;
  }
  .panel {
    border: 1.5px solid #D0D7DE;
    border-radius: 6px;
    padding: 22px 24px;
    min-height: 315px;
    background: #fff;
  }
  .panel ul { margin: 0; }
  .note {
    margin-top: 22px;
    padding: 16px 18px;
    border-left: 5px solid #16A34A;
    background: #F0FDF4;
    font-size: 20px;
    line-height: 1.6;
  }
  section.overview {
    padding: 18px 28px;
  }
  section.overview h2 {
    font-size: 24px;
    margin: 0 0 6px;
  }
  .flow-img {
    display: block;
    margin: 0 auto;
    max-width: 95%;
    max-height: 640px;
  }
  .cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 14px;
    margin-top: 16px;
  }
  .card {
    border: 1.5px solid #D0D7DE;
    border-radius: 6px;
    padding: 14px 14px;
    min-height: 145px;
    background: #fff;
  }
  .num {
    color: #16A34A;
    font-size: 19px;
    font-weight: 700;
    margin-bottom: 5px;
  }
  .card h3 {
    font-size: 18px;
    margin: 0 0 8px;
  }
  .card p {
    font-size: 15px;
    line-height: 1.45;
    margin: 0;
  }
  .vertical-flow {
    display: grid;
    grid-template-columns: 1fr;
    gap: 7px;
    margin: 8px 0 16px;
    max-width: 850px;
  }
  .flow-step {
    border: 1.5px solid #D0D7DE;
    border-radius: 6px;
    background: #fff;
    padding: 8px 16px;
    font-size: 20px;
    font-weight: 700;
    line-height: 1.35;
  }
  .flow-arrow {
    color: #16A34A;
    font-size: 16px;
    font-weight: 700;
    padding-left: 24px;
    line-height: 1;
  }
  table {
    width: 100%;
    border-collapse: collapse;
    margin-top: 16px;
    font-size: 19px;
  }
  th, td {
    border: 1px solid #D0D7DE;
    padding: 12px 14px;
    vertical-align: top;
  }
  th {
    background: #F3F4F6;
    font-weight: 700;
  }
  table.small {
    font-size: 16px;
  }
  table.small th, table.small td {
    padding: 9px 10px;
  }
  .source {
    margin-top: 14px;
    font-size: 15px;
    color: #4B5563;
  }
---

# SageMaker による MLOps 基盤提案

<p class="lead">
モデル開発・学習・評価・デプロイを標準化し、AIモデルを継続改善できる状態を作る。
</p>

---

## 現状の課題

<div class="split">
  <div class="panel">
    <h3>開発・学習の課題</h3>
    <ul>
      <li>モデル学習が個人の手元作業に寄りやすい</li>
      <li>どのデータ・設定・コードで学習したか追いづらい</li>
      <li>評価、登録、デプロイの流れが標準化されていない</li>
    </ul>
  </div>
  <div class="panel">
    <h3>運用・改善の課題</h3>
    <ul>
      <li>本番反映してよいモデルか判断しづらい</li>
      <li>運用後の失敗例を次の改善へ戻す流れが必要</li>
      <li>モデル改善を継続的に回す管理基盤が必要</li>
    </ul>
  </div>
</div>

<div class="note">
これらの課題に対しては、モデルの学習・評価・デプロイ・監視を継続的に管理するMLOpsの考え方を用いるのが適している。
</div>

---

## MLOps によって目指す形

MLOpsでは、モデルを作って終わりではなく、学習・評価・デプロイ・監視・再学習までを継続的に回せる状態を目指す。

<div class="note">
今回PJでは、分類・検知・セグメンテーション・インペイントなどのモデルを、個人作業ではなくチームで管理・改善できる状態にすることが目的である。
</div>

---

## MLOps の標準フロー

<div class="vertical-flow">
  <div class="flow-step">教師データを用意する</div>
  <div class="flow-arrow">↓</div>
  <div class="flow-step">モデルが学習できる形式に整える</div>
  <div class="flow-arrow">↓</div>
  <div class="flow-step">モデルを学習する</div>
  <div class="flow-arrow">↓</div>
  <div class="flow-step">モデルを評価する</div>
  <div class="flow-arrow">↓</div>
  <div class="flow-step">基準を満たしたモデルを登録する</div>
  <div class="flow-arrow">↓</div>
  <div class="flow-step">業務から呼び出せる形にデプロイする</div>
  <div class="flow-arrow">↓</div>
  <div class="flow-step">運用結果を監視し、次の改善へ戻す</div>
</div>

<div class="note">
この標準フローをAWS上で実現するための中心基盤として、AWS SageMakerを提案する。
</div>

---

## SageMaker について

SageMakerは、機械学習モデルの開発、学習、評価、登録、デプロイ、監視を行うためのAWSのマネージドサービスである。

| できること | 内容 |
| --- | --- |
| 学習 | Training Jobでモデル学習を実行する |
| 評価 | Processing JobやPipelinesで評価処理を実行する |
| 登録 | Model Registryでモデルをバージョン管理する |
| デプロイ | Endpointなどで推論できる状態にする |
| 監視 | Model MonitorやData Captureで運用状況を確認する |

---

<!-- _class: overview -->

## SageMaker を用いた MLOps の実現方式

<img class="flow-img" src="./sagemaker-model-training-flow.png" alt="SageMakerを使ったモデル学習・継続改善の標準フロー" />

---

## 各項目の説明

<div class="cards">
  <div class="card">
    <div class="num">01</div>
    <h3>データ準備</h3>
    <p>教師データをモデルが学習できる形式に整える。</p>
  </div>
  <div class="card">
    <div class="num">02</div>
    <h3>学習</h3>
    <p>分類・検知・セグメンテーションなどのモデルを学習する。</p>
  </div>
  <div class="card">
    <div class="num">03</div>
    <h3>評価</h3>
    <p>精度、速度、失敗傾向を確認し、業務利用に耐えるか見る。</p>
  </div>
  <div class="card">
    <div class="num">04</div>
    <h3>基準判定</h3>
    <p>評価結果をもとに、本番候補にしてよいか判断する。</p>
  </div>
  <div class="card">
    <div class="num">05</div>
    <h3>登録</h3>
    <p>承認済み候補としてモデルをバージョン管理する。</p>
  </div>
  <div class="card">
    <div class="num">06</div>
    <h3>デプロイ</h3>
    <p>業務システムから呼び出せる推論エンドポイントとして公開する。</p>
  </div>
  <div class="card">
    <div class="num">07</div>
    <h3>監視</h3>
    <p>本番利用中の入力傾向、推論結果、失敗例を確認する。</p>
  </div>
</div>

---

## コストについて

| 課金対象 | 何に対して課金されるか |
| --- | --- |
| 学習・前処理 | 使ったインスタンス種別と実行時間 |
| 常時起動のAPI | モデルをAPIとして起動している時間、処理量 |
| バッチによる推論処理 | 大量データをまとめて処理するために使った計算資源と処理時間 |
| ストレージ | 保存したデータ量 |
| MLOps管理 | Pipeline、監視、ログなどの利用量 |

<div class="note">
SageMakerは固定月額ではなく、使った分だけ料金が発生する。
</div>

---

## AWS公式のコスト例

<table class="small">
  <thead>
    <tr>
      <th>利用シナリオ</th>
      <th>コスト例</th>
      <th>内容</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>前処理・検証</td>
      <td>$0.3112</td>
      <td>100GBデータを2台のml.m5.4xlargeで10分処理</td>
    </tr>
    <tr>
      <td>モデル学習</td>
      <td>$2.38</td>
      <td>4回の学習実行とデバッグ</td>
    </tr>
    <tr>
      <td>バッチによる推論処理</td>
      <td>$2.88</td>
      <td>4回のBatch Transformを各15分実行</td>
    </tr>
    <tr>
      <td>Serverless推論</td>
      <td>$40.16/月</td>
      <td>月1,000万リクエスト、各100ms、10GB処理</td>
    </tr>
    <tr>
      <td>常時起動のAPI</td>
      <td>$305.881/月</td>
      <td>2台のml.c5.xlargeで常時稼働 + 日次監視</td>
    </tr>
    <tr>
      <td>モデル評価</td>
      <td>$1.48</td>
      <td>Llama2 7Bの自動評価を45分実行</td>
    </tr>
  </tbody>
</table>

<div class="source">出典: AWS公式 Amazon SageMaker AI pricing / Pricing examples</div>
